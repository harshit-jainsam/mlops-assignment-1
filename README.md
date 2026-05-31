# MLOps Assignment 1 - Boston Housing Price Prediction

GitHub Repository Link: ADD_YOUR_GITHUB_REPO_LINK_HERE

## Objective

This project implements and automates a machine learning workflow to predict house prices using the Boston Housing dataset.

## Models

1. DecisionTreeRegressor
2. KernelRidge

## Setup

```bash
conda create -n mlops python=3.10 -y
conda activate mlops
pip install -r requirements.txt
```

## Run Decision Tree

```bash
python train.py
```

## Run Kernel Ridge

```bash
python train2.py
```

## Branches Required

- main
- dtree
- kernelridge

## GitHub Actions

The workflow runs automatically on push to the `kernelridge` branch.
