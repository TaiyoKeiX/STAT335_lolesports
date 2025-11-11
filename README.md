# STAT335 LoL Esports Analysis

This repository contains Jupyter notebooks for analyzing League of Legends esports match data.

## Files

- `data_LOLEsports.ipynb` - CPU-based analysis using traditional machine learning models
- `gpu_accelerated.ipynb` - GPU-accelerated analysis using PyTorch and XGBoost CUDA backend
- `2024_LoL_esports_match_data_from_OraclesElixir.xlsx` - Source data from Oracle's Elixir

## Setup

### Prerequisites

- Python 3.8 or higher
- (Optional) CUDA-capable GPU for running `gpu_accelerated.ipynb`

### Installation

1. Create a virtual environment:
```bash
python -m venv .venv
```

2. Activate the virtual environment:
   - **Windows:** `.venv\Scripts\activate`
   - **Linux/Mac:** `source .venv/bin/activate`

3. Install dependencies:
```bash
pip install -r requirements.txt
```

### For GPU Acceleration (Optional)

If you have a CUDA-capable GPU and want to run `gpu_accelerated.ipynb`:

1. Install CUDA Toolkit from [NVIDIA's website](https://developer.nvidia.com/cuda-downloads)

2. Install CuPy (choose version matching your CUDA version):
```bash
# For CUDA 12.x
pip install cupy-cuda12x

# For CUDA 11.x
pip install cupy-cuda11x
```

3. Verify GPU is detected:
```python
import torch
print(torch.cuda.is_available())  # Should print True
```

## Usage

1. **Ensure your virtual environment is activated**

2. **Start Jupyter:**
```bash
jupyter notebook
```

3. **Open the desired notebook and run cells in order:**
   - For CPU-only analysis: Open `data_LOLEsports.ipynb`
   - For GPU-accelerated analysis: Open `gpu_accelerated.ipynb`

**Important:** Always run cells from top to bottom in sequence. Each cell depends on variables and functions defined in previous cells.

## Common Issues

### "train_gpu_logistic is not defined"

This error occurs when Cell 5 in `gpu_accelerated.ipynb` hasn't been executed yet. Make sure to:
1. Run all cells from the top (Cell 0, 1, 2, 3, 4, 5) before running Cell 6
2. If you restart the kernel, re-run all cells from the beginning

### Import Errors

If you see errors like `ModuleNotFoundError`, ensure you:
1. Have activated your virtual environment
2. Have installed all dependencies with `pip install -r requirements.txt`

### GPU Not Available

If GPU is not detected but you have CUDA installed:
1. Verify CUDA installation: `nvidia-smi`
2. Check PyTorch CUDA version matches your CUDA toolkit
3. The notebook will automatically fall back to CPU if GPU is unavailable

## License

This project is for educational purposes as part of STAT335.
