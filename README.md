# CIFAR-10 Image Classifier using PyTorch

This project trains a Convolutional Neural Network (CNN) on the CIFAR-10 dataset using PyTorch.

---

## 📦 1. Install Miniconda (Linux)

Download Miniconda:

```bash
curl -LO https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

Run the installer:

```bash
bash Miniconda3-latest-Linux-x86_64.sh
```

Restart your terminal after installation.

---

## 🐍 2. Create and Activate Environment

Create environment:

```bash
conda create -n classifier_env python=3.10 -y
```

Activate environment:

```bash
conda activate classifier_env
```

---

## 📚 3. Install Required Packages

```bash
conda install -y numpy pandas scikit-learn matplotlib
```

Install PyTorch and Torchvision (CPU version):

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

---

## ✅ 4. Verify Installation

Start Python:

```bash
python
```

Inside Python:

```python
import torch
print(torch.__version__)
print("CUDA Available:", torch.cuda.is_available())

import torchvision
import torchvision.transforms as transforms
print(dir(torchvision.datasets))
```

Exit Python:

```bash
exit()
```

---

## 🚀 5. Run the Project

Clone the repository:

```bash
git clone <repository-url>
cd cifar10_project
```

Run the training script:

```bash
python train_cifar10.py
```

The CIFAR-10 dataset will download automatically the first time.

---

## 📊 Model Performance

Example Accuracy (Truck class): **57.6%**

---

## 📁 Project Structure

```
cifar10_project/
│── train_cifar10.py
│── README.md
│── .gitignore
```

---
Or by using yml

git clone <repo>
cd cifar_project
conda env create -f environment.yml
conda activate classifier_env
python train_cifar10.py
---

## 👨‍💻 Author

William Frank Mahunda
