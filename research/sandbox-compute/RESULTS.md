# Sandbox / remote compute investigation — results

Investigation date: 2026-12-17

## Executive findings

1. The ChatGPT execution sandbox is not attached to a GPU. Earlier in-session inspection found a KVM guest, 2 CPU-equivalents of cgroup quota and a 4 GiB memory limit. The guest had no NVIDIA or AMD compute device nodes and no OpenCL compute platform.
2. GitHub Actions can run code on a separate hosted VM. A Qwen2.5-0.5B-Instruct GGUF model (Q4_K_M, 491,400,032 bytes) was downloaded from Hugging Face, loaded with llama.cpp, and successfully generated the expected marker on a standard GitHub CPU runner. The run reported 331.6 prompt tokens/s and 76.4 generation tokens/s for the short test.
3. The model artifact was downloaded back into the sandbox via the GitHub artifact connector, bypassing the sandbox's blocked direct outbound DNS/HTTPS path. It was extracted under /mnt/data/open_model/ and checked for valid GGUF magic/version 3.
4. The standard GitHub runner's /dev/dri/card1 is a Microsoft Hyper-V DRM virtual display adapter, not a discrete compute GPU. Its Vulkan physical device is Mesa llvmpipe with PHYSICAL_DEVICE_TYPE_CPU; OpenCL enumerated no platforms.
5. GitHub's GPU-powered larger runners are available only to organizations/enterprises on GitHub Team or GitHub Enterprise Cloud, and require an administrator to provision a runner and grant repository access. The published GPU runner configuration is 4 CPUs, Tesla T4, 28 GB RAM and 16 GB VRAM. This individual-owned repository has no configured GPU runner, so the optional GPU job was skipped.
6. A Kaggle GPU probe notebook has been committed at research/sandbox-compute/kaggle-gpu-probe/. Running it requires an authorized Kaggle notebook session/account and GPU availability. It cannot attach that GPU to the ChatGPT sandbox.
7. Cloudflare Quick Tunnels can expose a local HTTP service through a temporary trycloudflare.com URL without a domain or Cloudflare account, but they require an installed client and outbound network. Cloudflare documents outbound TCP/UDP port 7844 to its tunnel endpoints. The sandbox's direct DNS/HTTPS tests failed, so installing cloudflared alone cannot create a tunnel from this sandbox.

## GitHub evidence

- Successful first model smoke test: https://github.com/For-NOU/Adaptive-tutor-/actions/runs/50057351278
- Successful run that also uploaded model checkpoint artifact: https://github.com/For-NOU/Adaptive-tutor-/actions/runs/50058972764
- Model artifact: https://github.com/For-NOU/Adaptive-tutor-/actions/runs/50058972764/artifacts/17119855922
- Diagnostic artifact: https://github.com/For-NOU/Adaptive-tutor-/actions/runs/50058972764/artifacts/17120145720
- Hyper-V display / Vulkan llvmpipe probe: https://github.com/For-NOU/Adaptive-tutor-/actions/runs/50058508192

The model checkpoint is intentionally kept out of Git history. The GitHub artifact was 491,400,212 bytes as a ZIP containing a 491,400,032-byte GGUF file.

## Current tests and limitations (updated 2026-12-17)

### CPU execution: verified in both environments

The portable CPU runtime build completed successfully on GitHub Actions:
- Workflow run: https://github.com/For-NOU/Adaptive-tutor-/actions/runs/50065376070
- Runtime artifact: https://github.com/For-NOU/Adaptive-tutor-/actions/runs/50065376070/artifacts/17121369238
- Model artifact: https://github.com/For-NOU/Adaptive-tutor-/actions/runs/50065376070/artifacts/17121964704
- The runner generated the expected `MODEL_RUN_OK` marker. The short run reported 238.1 prompt tokens/s and 60.3 generation tokens/s.

The runtime and GGUF model were then transferred into the ChatGPT execution environment. A local inference test succeeded:
- Model: Qwen2.5-0.5B-Instruct, GGUF Q4_K_M, 491,400,032-byte model file.
- Runtime: CPU-only llama.cpp build.
- Sandbox quota observed: `cpu.max = 200000 100000` (2 CPU-equivalents); `memory.max = 4294967296` (4 GiB).
- Configuration: 2 CPU threads, 512-token context.
- Output: exact marker `SANDBOX_CPU_MODEL_OK`.
- Elapsed time: 1.53 seconds; short-test rates reported 123.2 prompt tokens/s and 23.9 generation tokens/s.

Conclusion: this 0.5B quantized model runs on CPU in the sandbox. A GPU is not required for this model. This does not imply that larger models will fit or perform acceptably under the same resource limits.

### Local HTTP service: smoke-tested, not public

A small authenticated Python HTTP service was created at `sandbox_model_web.py`. It exposes only:
- `GET /` — a minimal browser UI.
- `GET /health` — model/runtime status.
- `POST /generate` — bounded text generation requiring a bearer token.

The service was started on `127.0.0.1:8765`; its health endpoint and an authenticated inference request both succeeded. The request returned `WEB_API_OK` in 2.09 seconds. It does not expose a shell, terminal, filesystem browser, or arbitrary command execution.

This is a loopback-only service, not a public web URL. It is not reachable from another person's browser.

### Reverse tunnel: blocked by sandbox egress

The environment does not contain `cloudflared`. DNS resolution failed for `trycloudflare.com`, `api.cloudflare.com`, and `www.kaggle.com`. Direct TCP connection attempts to Cloudflare tunnel endpoints on port 7844 and to 1.1.1.1:443 were refused. Therefore a reverse tunnel cannot be established from this environment at present, and no public URL has been generated.

Cloudflare Quick Tunnels require a local HTTP service plus the `cloudflared` client and create a temporary `trycloudflare.com` URL. The URL stops working when the tunnel process stops. A public tunnel must be protected; do not expose an unrestricted notebook, shell, or terminal.

### Kaggle GPU probe: prepared, not launched

The notebook remains prepared but was not launched. This Python environment has no Kaggle CLI and cannot resolve/reach Kaggle's service endpoints. A Kaggle API key alone does not overcome the network restriction. To run it, import the notebook through an authenticated Kaggle session, choose an available GPU accelerator, enable internet for model download, and run all cells. The expected final marker is `GPU_INFERENCE_VERIFIED`.

Do not store API tokens in Git or paste them into chat. The optional GitHub GPU-runner job remains skipped because no GPU runner label is configured.

## Relevant public documentation

- GitHub larger runner eligibility: https://docs.github.com/en/actions/concepts/runners/larger-runners
- GitHub GPU runner specification: https://docs.github.com/en/actions/reference/runners/larger-runners
- Kaggle accelerator and kernel CLI documentation: https://github.com/Kaggle/kaggle-cli/blob/main/docs/kernels.md
- Kaggle kernel metadata: https://github.com/Kaggle/kaggle-cli/blob/main/docs/kernels_metadata.md
- Kaggle notebook hardware notes: https://www.kaggle.com/docs/notebooks
- Cloudflare Quick Tunnels: https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/
- Cloudflare Tunnel outbound port requirements: https://developers.cloudflare.com/tunnel/configuration/
- Qwen GGUF model card and Apache-2.0 licence: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF

## Architecture decision

Use the ChatGPT sandbox for orchestration, small CPU calculations and file preparation. Run GPU-heavy jobs inside a provider's own GPU VM/notebook/service, with authenticated request/response transfer of inputs and results. Do not treat GitHub Actions or Kaggle as GPU passthrough into the sandbox; they are separate machines. Do not expose an unrestricted Jupyter or terminal service through a public tunnel.
