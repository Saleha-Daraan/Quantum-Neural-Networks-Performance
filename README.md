
# Hybrid Quantum Neural Networks

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PennyLane](https://img.shields.io/badge/PennyLane-563C88?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![Quantum Machine Learning](https://img.shields.io/badge/Quantum_Machine_Learning-6929C4?style=flat-square)

**Developed:** 2026

## Project Overview

An experimental and educational project exploring the integration of quantum computing and classical deep learning through hybrid quantum-classical neural networks.

The project compares classical neural networks with hybrid quantum neural networks for binary image classification using the MNIST dataset. The experiments investigate the impact of replacing a classical neural network layer with a Variational Quantum Circuit (VQC) on classification performance and computational efficiency.

## Objectives

- Implement classical and hybrid quantum neural networks.
- Integrate variational quantum circuits with PyTorch.
- Explore the impact of different qubit configurations.
- Compare classification performance and computational efficiency.
- Investigate the behavior of hybrid quantum-classical learning.

## Dataset

The experiments use the MNIST dataset, focusing on binary classification of handwritten digits 0 and 1.

| Dataset Split | Samples |
|---|---:|
| Training | 1,000 |
| Validation | 200 |
| Testing | 500 |
| Total | 1,700 |

### Data Preprocessing

- Binary class filtering
- Stratified data sampling
- Pixel normalization
- Image flattening
- Fixed dataset splits for reproducibility

## Model Architectures

Both models use the same classical feature extraction architecture and differ in their intermediate processing layers.

### Classical Neural Network

```text
Input Image (28 × 28)
        ↓
Flatten (784)
        ↓
Linear (784 → 32)
        ↓
ReLU
        ↓
Linear (32 → n)
        ↓
π × Tanh
        ↓
Classical Linear Layer (n → n)
        ↓
Tanh
        ↓
Output Layer (n → 2)
```

### Hybrid Quantum Neural Network

```text
Input Image (28 × 28)
        ↓
Flatten (784)
        ↓
Linear (784 → 32)
        ↓
ReLU
        ↓
Linear (32 → n)
        ↓
π × Tanh
        ↓
Variational Quantum Circuit
        ↓
Pauli-Z Measurements
        ↓
Output Layer (n → 2)
```

Where `n` represents the feature width and, for the hybrid model, the number of qubits (4 or 8).

## Quantum Circuit

The quantum layer is implemented using PennyLane and integrated with PyTorch for end-to-end training.

| Component | Configuration |
|---|---|
| Quantum Simulator | default.qubit |
| Qubits | 4 and 8 |
| Data Encoding | RY Angle Encoding |
| Variational Gates | Rot |
| Entanglement | CNOT Ring |
| Circuit Depth | 2 Variational Layers |
| Measurement | Pauli-Z Expectation |
| Differentiation | Backpropagation |
| Execution | Analytic Statevector Simulation |

![Quantum Circuits](figures/quantum_circuits.png)

## Experimental Setup

| Parameter | Configuration |
|---|---|
| Task | Binary Classification |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Batch Size | 32 |
| Maximum Epochs | 10 |
| Early Stopping Patience | 3 |
| Loss Function | Cross-Entropy Loss |
| Random Seeds | 42, 43, 44 |
| Total Experiments | 12 |
| Execution Environment | CPU |

### Experimental Controls

- Identical dataset splits across all experiments.
- Shared initial encoder and output layer weights within each model pair.
- Identical training sample order within each pair.
- Independent end-to-end model training.
- Model selection based on validation loss.
- Quantum gradient and parameter update verification.
- Repeated experiments using three random seeds.

## Evaluation Metrics

- Classification Accuracy
- Macro F1-Score
- Test Loss
- Training Time
- Inference Time
- Trainable Parameters
- Confusion Matrix

## Experimental Results

Results are reported as means across three random seeds. Accuracy and Macro F1-Score include sample standard deviations.

| Model | Width | Accuracy (%) | Macro F1 |
|---|---:|---:|---:|
| Classical | 4 | 99.800 ± 0.000 | 0.99799 ± 0.00000 |
| Hybrid Quantum | 4 | 99.800 ± 0.000 | 0.99799 ± 0.00000 |
| Classical | 8 | 99.800 ± 0.000 | 0.99799 ± 0.00000 |
| Hybrid Quantum | 8 | 99.933 ± 0.115 | 0.99933 ± 0.00116 |


### Computational Performance

| Model | Width | Test Loss | Training Time (s) | Inference (ms/image) | Parameters |
|---|---:|---:|---:|---:|---:|
| Classical | 4 | 0.04509 | 1.824 | 0.01014 | 25,282 |
| Hybrid Quantum | 4 | 0.10792 | 18.204 | 0.61190 | 25,286 |
| Classical | 8 | 0.01711 | 1.875 | 0.00618 | 25,474 |
| Hybrid Quantum | 8 | 0.03334 | 26.840 | 1.24757 | 25,450 |


## Results Visualization

### Performance Comparison

![Performance Comparison](figures/performance_comparison.png)

### Training and Validation Curves

![Learning Curves](figures/learning_curves.png)

### Confusion Matrices

![Confusion Matrices](figures/confusion_matrices.png)

### Computational Resource Comparison

![Resource Comparison](figures/resource_comparison.png)

## Key Findings

- Both classical and hybrid quantum models achieved high classification accuracy.
- The 8-qubit hybrid model achieved slightly higher mean accuracy and Macro F1-Score.
- Classical models achieved lower test loss and faster training and inference times.
- Increasing the number of qubits increased quantum simulation costs.
- Variational quantum circuits were successfully integrated into an end-to-end differentiable learning pipeline.

## Limitations

- The binary MNIST classification task is relatively simple.
- Experiments use three random seeds on a single fixed dataset split.
- Models are matched by feature width rather than exact parameter count.
- Quantum experiments use statevector simulation rather than physical quantum hardware.
- The results do not establish quantum advantage.

## Repository Structure

```text
Hybrid-Quantum-Neural-Networks/
│
├── Quantum_vs_Classical.ipynb
├── README.md
│
├── results/
│   ├── metrics.csv
│   ├── summary.csv
│   ├── paired_differences.csv
│   ├── history.csv
│   ├── indices.csv
│   ├── config.json
│   └── environment.json
│
└── figures/
    ├── quantum_circuits.png
    ├── performance_comparison.png
    ├── learning_curves.png
    ├── confusion_matrices.png
    └── resource_comparison.png
```


## References

- [MNIST Dataset](http://yann.lecun.com/exdb/mnist/)
- [PyTorch Documentation](https://docs.pytorch.org/)
- [PennyLane Documentation](https://docs.pennylane.ai/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
