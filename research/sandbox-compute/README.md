# Sandbox hardware / remote-compute test

This branch is an isolated experiment. It does not modify `main`.

## Scope

- Use GitHub Actions as a separate network-enabled VM.
- Build llama.cpp from its upstream Git repository.
- Download an Apache-2.0 open-weight GGUF model from Hugging Face.
- Run a short inference test on the hosted runner's CPU.
- Save text diagnostics as a short-lived workflow artifact.
- Keep an optional GPU check disabled unless an administrator has actually provisioned a GPU runner and supplied its runner label.

## Important boundary

A GitHub Actions job runs on a separate temporary VM. It does not transfer its CPU/GPU to the ChatGPT sandbox. GitHub larger GPU runners are only available to organizations and enterprises on GitHub Team or GitHub Enterprise Cloud; they must be provisioned and granted to the repository by an administrator.

Model weights are downloaded at job runtime, not committed to Git. Only logs are uploaded as an artifact.

## References

- GitHub larger runners: https://docs.github.com/en/actions/concepts/runners/larger-runners
- GitHub GPU runner specifications: https://docs.github.com/en/actions/reference/runners/larger-runners
- Model card: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF
- llama.cpp build guide: https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md
