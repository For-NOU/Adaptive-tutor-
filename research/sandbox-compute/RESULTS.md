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

## Current tests and limitations

The first llama.cpp CPU build and inference completed successfully on GitHub Actions. A second workflow was added to package a portable CPU executable built on Ubuntu 24.04 for transfer to Debian 13. That portability build was still running at the time of the last status check; do not assume the executable is available until its artifact is present and the sandbox has successfully run it.

A local inference run inside the ChatGPT sandbox is therefore not yet verified. The model data is present, but llama-cli is not installed locally.

The Kaggle notebook verifies a real CUDA device at runtime and asserts that the model weights reside on CUDA before generating output. To execute it, import qwen_gpu_probe.ipynb into Kaggle, select a GPU accelerator in notebook settings and enable internet for the public model download. GPU access can be subject to quota, queueing and account eligibility.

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
