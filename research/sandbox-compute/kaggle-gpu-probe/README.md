# Kaggle GPU probe

This notebook is prepared to verify that an actual CUDA GPU can run an open-weight model.

## Launch through Kaggle

1. Download `qwen_gpu_probe.ipynb` from this folder.
2. Open Kaggle Notebooks and create/import a notebook from the downloaded file.
3. In Notebook Settings choose **Accelerator → GPU**. Availability and quota depend on the account and current capacity.
4. Enable Internet for the first run so Transformers can download the public Qwen model.
5. Run all cells. The successful final marker is `GPU_INFERENCE_VERIFIED`.

The included `kernel-metadata.json` is a Kaggle CLI template. Replace `YOUR_KAGGLE_USERNAME` in its `id` before using `kaggle kernels push`. The Kaggle CLI supports the `NvidiaTeslaT4` accelerator selector; available accelerators and eligibility vary. Do not commit Kaggle API tokens or secrets.

## Important architecture boundary

This gives the notebook process a GPU. It does not attach the GPU to the ChatGPT sandbox. A remote GPU service would need to be operated within the GPU provider's own account and protected by authentication.

## Sources

- Kaggle kernel metadata and accelerator configuration: https://github.com/Kaggle/kaggle-cli/blob/main/docs/kernels_metadata.md
- Kaggle CLI accelerator options: https://github.com/Kaggle/kaggle-cli/blob/main/docs/kernels.md
- Kaggle notebook GPU guidance and hardware notes: https://www.kaggle.com/docs/notebooks
- Qwen model card: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
