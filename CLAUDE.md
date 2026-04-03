# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A deep learning educational project with Jupyter notebooks demonstrating TensorFlow and PyTorch through linear regression examples using a salary dataset.

## Environment

- Python 3.11.14
- Uses uv for package management
- Virtual environment: `.venv/`

## Common Commands

```bash
# Activate the virtual environment
source .venv/Scripts/activate  # Windows
# or: source .venv/bin/activate  # Unix

# Run the main script
python main.py

# Open Jupyter notebook for a specific notebook
jupyter notebook notebooks/TensorFlow_Code.ipynb

# Run a specific notebook cell (when using Claude Code IDE integration)
# Use the mcp__ide__executeCode tool in the notebook context
```

## Dependencies

- tensorflow >= 2.21.0
- torch >= 2.11.0
- ipykernel >= 7.2.0
- matplotlib >= 3.10.8
- pandas >= 3.0.2

## Project Structure

- `main.py` - Entry point script (prints greeting)
- `notebooks/` - Learning notebooks
  - `TensorFlow_Code.ipynb` - Basic TensorFlow/Keras linear regression (simple y=2x-1 example)
  - `Pytorch_Code.ipynb` - PyTorch linear regression using salary data
  - `data/salary_dataset.csv` - Dataset with YearsExperience and Salary columns
- `Labs/` - Lab exercises
  - `Lab03.ipynb` - TensorFlow linear regression with data normalization

## Architecture

Notebook-first approach for deep learning experiments:
- **TensorFlow notebooks**: Use `tf.keras.Sequential` with Dense layers, SGD optimizer, MSE loss
- **PyTorch notebooks**: Use `torch.nn.Sequential`, `torch.nn.Linear`, manual training loops
- Both demonstrate: data preparation, model building, training, prediction