
# Brevitas Template

A small template project for building and experimenting with quantized models using Brevitas (PyTorch).

This repository contains two Conda environment files that let you quickly create environments for CPU and CUDA workflows.

## Quick steps

1. Choose the environment you need: CPU or CUDA (GPU).
2. Create the conda environment from the YAML file.
3. Activate the environment and run your training or inference script that uses Brevitas.

## Files

- `brevitas-cpu.yaml` — Conda environment for CPU-only development (PyTorch from `pytorch` channel).
- `brevitas-cuda.yaml` — Conda environment for CUDA-enabled development (includes `pytorch-cuda` package).

## Create and activate the environments

Use these commands in PowerShell/Shell:

Create the CPU environment:

```powershell
conda env create -f brevitas-cpu.yaml
conda activate brevitas-cpu
```

Create the CUDA environment (if you have a compatible NVIDIA GPU and CUDA support):

```powershell
conda env create -f brevitas-cuda.yaml
conda activate brevitas-cuda
```

Note: Each YAML already contains a `name:` field so `conda env create -f <file>` will create the environment with the included name.

## Verify installation (Optional, But recommended)

After activation, quick checks:

```powershell
python -c "import brevitas; import torch; print('brevitas ok') ; print('torch', torch.__version__)"
python -c "import torch; print('cuda available:', torch.cuda.is_available())"
```

If `torch.cuda.is_available()` returns `True` when using the CUDA environment, your GPU should be usable by PyTorch.

## Using this template

- Add your training/inference scripts to this repo (for example `train.py`).
- Import and use Brevitas layers/quantizers in your PyTorch models to experiment with quantization-aware training and exportable quantized networks.
- Example (conceptual):

```python
from brevitas.nn import QuantConv2d, QuantLinear
from brevitas.quant import Int8ActPerTensorFixedPoint

# ...build model with QuantConv2d/QuantLinear and appropriate quantizers
```


## License

This template contains example environment files and minimal guidance — adapt freely for your projects.
