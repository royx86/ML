# Python Environment Setup Guide

This guide explains how to set up a Python environment for machine learning projects, specifically for the simple linear regression notebook.

## Prerequisites

Before starting, ensure you have the following:
- Ubuntu/Debian-based Linux system
- Administrative privileges (sudo access)
- Internet connection for package downloads

## Step-by-Step Setup Instructions

### 1. Install System Dependencies

First, update your package list and install the necessary system packages:

```bash
sudo apt update
sudo apt install python3.13-venv python3-full python3-pip -y
```

**What this does:**
- `python3.13-venv`: Enables creation of virtual environments
- `python3-full`: Complete Python installation with all modules
- `python3-pip`: Python package installer

### 2. Create Virtual Environment

Navigate to your project directory and create a dedicated virtual environment:

```bash
cd /path/to/your/ML/project
python3 -m venv ml_env
```

**Why use virtual environments?**
- Isolates project dependencies
- Prevents conflicts between different projects
- Makes your project reproducible
- Keeps your system Python clean

### 3. Activate Virtual Environment

Activate the virtual environment:

```bash
source ml_env/bin/activate
```

**You'll know it's activated when:**
- Your terminal prompt shows `(ml_env)` at the beginning
- The `which python` command points to your virtual environment

### 4. Install Required Python Packages

Install all necessary packages for machine learning:

```bash
pip install ipykernel numpy pandas matplotlib scikit-learn
```

**Package descriptions:**
- **ipykernel**: Jupyter notebook kernel support - enables running Python in notebooks
- **numpy**: Numerical computing library - efficient arrays and mathematical functions
- **pandas**: Data manipulation and analysis - DataFrames and data processing
- **matplotlib**: Plotting and visualization - creating graphs and charts
- **scikit-learn**: Machine learning algorithms - regression, classification, clustering

### 5. Register Jupyter Kernel

Register your virtual environment as a Jupyter kernel:

```bash
python -m ipykernel install --user --name=ml_env --display-name="Python (ML Environment)"
```

**This enables:**
- Using your virtual environment in Jupyter notebooks
- Keeping dependencies isolated even in notebook environments
- Easy switching between different Python environments

### 6. Configure VS Code

#### Select the Correct Kernel:
1. Open your notebook (`.ipynb` file) in VS Code
2. Click on the kernel selector in the top-right corner of the notebook
3. Choose "Python (ML Environment)" from the dropdown list
4. Wait for the kernel to connect (you'll see a green dot when ready)

#### Verify Installation:
Run this code in a notebook cell to verify everything is working:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn import linear_model

print("All packages imported successfully!")
print(f"NumPy version: {np.__version__}")
print(f"Pandas version: {pd.__version__}")
print(f"Matplotlib version: {matplotlib.__version__}")
print(f"Scikit-learn version: {sklearn.__version__}")
```

## Troubleshooting

### Common Issues and Solutions

#### Issue: "externally-managed-environment" error
**Solution:** Always use virtual environments instead of installing packages system-wide.

#### Issue: Kernel not appearing in VS Code
**Solutions:**
1. Restart VS Code
2. Reload the window (Ctrl+Shift+P → "Developer: Reload Window")
3. Re-run the kernel installation command

#### Issue: Import errors even after installation
**Solutions:**
1. Verify you're using the correct kernel in VS Code
2. Check that the virtual environment is activated
3. Reinstall packages: `pip install --upgrade --force-reinstall <package_name>`

#### Issue: Permission denied during installation
**Solution:** Use virtual environments instead of `sudo pip install`

## Alternative: Using Conda

If you prefer using Conda instead of pip:

```bash
# Install Miniconda or Anaconda first, then:
conda create -n ml_env python=3.13
conda activate ml_env
conda install numpy pandas matplotlib scikit-learn ipykernel
python -m ipykernel install --user --name=ml_env --display-name="Python (ML Environment)"
```

## Deactivating and Cleaning Up

### Deactivate Virtual Environment:
```bash
deactivate
```

### Remove Virtual Environment (if needed):
```bash
rm -rf ml_env
```

### Remove Jupyter Kernel:
```bash
jupyter kernelspec remove ml_env
```

## Best Practices

1. **Always use virtual environments** for Python projects
2. **Document your dependencies** in a `requirements.txt` file:
   ```bash
   pip freeze > requirements.txt
   ```
3. **Version control** your setup instructions
4. **Test your environment** on a fresh system before sharing
5. **Keep environments lightweight** - only install what you need

## Next Steps

After completing this setup:
1. Open your Jupyter notebook in VS Code
2. Select the "Python (ML Environment)" kernel
3. Run the import statements to verify everything works
4. Begin your machine learning project!

## Support

If you encounter issues not covered in this guide:
1. Check the official documentation for each package
2. Search for error messages on Stack Overflow
3. Ensure your system meets all prerequisites
4. Try creating a fresh virtual environment

---

**Happy coding!** 🐍📊