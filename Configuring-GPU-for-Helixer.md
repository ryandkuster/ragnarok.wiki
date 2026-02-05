# Configuring GPU for Helixer

By default, your GPU architecture may not be compatible with Helixer. Please see [Helixer documentation](https://github.com/usadellab/Helixer?tab=readme-ov-file#GPU-requirements) on the GPU requirements.

To run RAGNAROK using the slurm profile, modify `conf/slurm_custom.conf` and be sure the cluster options for your system are configured to request the proper GPU resources available. For example, you may need to include `--gres=gpu:v100s:1` or `--gres=gpu:h100:1'`.

Before committing to a full RAGNAROK run, you may consider the following sanity-check for your system:

```{bash}
#!/usr/bin/env bash

<you sbatch header info with specified gres goes here if using slurm>



echo -e "\n=================================="
echo      "===          Host GPU          ==="
echo      "=================================="
nvidia-smi

echo -e "\n=================================="
echo      "===       Container CUDA       ==="
echo      "=================================="
singularity exec --nv docker://gglyptodon/helixer-docker:helixer_v0.3.4_cuda_12.2.2-cudnn8 nvcc --version 2>/dev/null || echo "nvcc not found in container"

echo -e "\n=================================="
echo      "=== Container TF GPU Detection ==="
echo      "=================================="
singularity exec --nv docker://gglyptodon/helixer-docker:helixer_v0.3.4_cuda_12.2.2-cudnn8 python3 -c "import tensorflow as tf; print('TF version:', tf.__version__); print('GPUs detected:', tf.config.list_physical_devices('GPU'))"

echo -e "\n=================================="
echo      "=== Check for helixer_post_bin ==="
echo      "=================================="
singularity exec --nv docker://gglyptodon/helixer-docker:helixer_v0.3.4_cuda_12.2.2-cudnn8 which helixer_post_bin || echo "helixer_post_bin not found in PATH"
```