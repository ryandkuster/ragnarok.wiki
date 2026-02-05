# Configuring GPU for Helixer

By default, your GPU architecture may not be compatible with Helixer. Please see [Helixer documentation](https://github.com/usadellab/Helixer?tab=readme-ov-file#GPU-requirements) on the GPU requirements.

To run RAGNAROK using the slurm profile, modify `conf/slurm_custom.conf` and be sure the cluster options for your system are configured to request the proper GPU resources available. For example, you may need to include `--gres=gpu:v100s:1` or `--gres=gpu:h100:1'`

```{bash}

```