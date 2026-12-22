# Quantum Image Classification using QAE+QCNN Joint Fine-Tuning Pipeline

## Overview

This repository contains the numerical implementation and supporting computational materials for the manuscript:

**Quantum Image Classification using QAE+QCNN Joint Fine-Tuning Pipeline**

Ritu Dhaulakhandi, Bikash K. Behera, and Felix J. Seo.

The project investigates a quantum machine learning framework combining quantum autoencoders (QAEs) and quantum convolutional neural networks (QCNNs) for binary and multiclass image classification.

The framework incorporates quantum state compression, parameterized non-unitary quantum channels implemented through Stinespring dilation, fidelity-based optimization, and end-to-end joint fine-tuning.

## Research objectives

- Investigate quantum autoencoder-based compression for image classification.
- Evaluate the effectiveness of joint QAE–QCNN optimization.
- Investigate learnable dissipative quantum channels.
- Compare pretrained and non-pretrained quantum autoencoders.
- Compare direct and hierarchical multiclass quantum classification.
- Benchmark quantum classifiers against classical machine learning models.

## Datasets

The numerical experiments use the following publicly available datasets:

- CIFAR-10: https://www.cs.toronto.edu/~kriz/cifar.html
- MNIST: https://yann.lecun.com/exdb/mnist/

The experiments employ classical feature extraction, supervised feature initialization, and quantum angle encoding.

## Numerical implementation

The quantum circuits are implemented using Qiskit and Python. The implementation includes:

- Quantum state preparation.
- Parameterized quantum encoders.
- Quantum state reconstruction.
- Quantum convolution and pooling operations.
- Learnable completely positive trace-preserving maps.
- Fidelity-based loss functions.
- Analytical parameter-shift gradients.
- Joint optimization of quantum circuit parameters.
- Hierarchical multiclass classification.
- Classical benchmarking.

The numerical experiments use exact simulated quantum probabilities without hardware noise.

## Installation

Clone this repository:

```bash
git clone YOUR-REPOSITORY-URL
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

## Reproducing the results

The Jupyter notebooks contain the implementations of the binary and multiclass classification experiments, architectural ablation studies, and classical benchmarks discussed in the manuscript.

Run the cells sequentially using the specified experimental configurations and random seeds.

The computational runtime may vary depending on the available hardware and software environment.

## Citation

If you use this repository or build upon this work, please cite the associated manuscript.

Full publication details and the DOI will be added when available.

## License

The original software in this repository is distributed under the MIT License. See the LICENSE file for further details.

Third-party datasets and software remain subject to their respective licenses.
