# Evaluating Quantum Encoding Strategies for Image Classification

## Overview

This project compares two quantum data-encoding strategies in the same four-qubit variational quantum classifier (VQC):

- **Angle Encoding**
- **Custom Hamiltonian Encoding**

Experiments are performed on two binary image-classification tasks:

- **MNIST:** handwritten digits 6 (class 0) and 7 (class 1).
- **Fashion-MNIST:** T-shirt/top (class 0) and ankle boot (class 1).

The aim is to investigate how the encoding choice affects model performance and training cost under the selected experimental setup. The results do **not** establish quantum advantage over classical machine learning.

## Repository contents

```text
.
├── README.md
├── requirements.txt
├── solution_final.ipynb
├── report.pdf
├── mnist_weights.npz
└── fashion_weights.npz
```

## Methodology

### Data preprocessing

- Original images are 28 × 28 pixels.
- Images are resized to 4 × 4 pixels and flattened into 16 features.
- Pixel values are normalized to [0, 1].
- A stratified 70% / 15% / 15% train-validation-local-test split is used.
- A stratified training subset of 1,000 samples is used for model training.

### Quantum model

Both encoding strategies are evaluated using the same VQC architecture:

| Component | Configuration |
|---|---|
| Qubits | 4 |
| Input features | 16 |
| Data re-uploading rounds | 4 |
| Variational layers | 4 |
| Trainable parameters | 32 |
| Trainable rotations | RY and RZ |
| Entanglement | CNOT ring |
| Measurement | Expectation value of Pauli-Z on qubit 0 |
| Optimizer | Adam |
| Learning rate | 0.01 |
| Epochs | 10 |
| Batch size | 10 |
| Random seed | 42 |

### Encoding strategies

**1. Angle Encoding**

Each four-feature block is encoded using single-qubit Y rotations:

\[
R_Y(\pi x_j)
\]

Four blocks encode the 16-dimensional input.

**2. Custom Hamiltonian Encoding**

The custom Hamiltonian is:

\[
H(x)=\sum_{j=0}^{3}x_jZ_j+
\sum_{0\leq j<k\leq3}x_jx_kZ_jZ_k
\]

The corresponding unitary is:

\[
U_H(x,t)=e^{-itH(x)},\qquad t=1
\]

It is implemented using RZ and IsingZZ operations. This is a custom Hamiltonian-inspired feature map, not an exact implementation of a named library feature map.

Within each dataset, both encoding models start from identical copies of the same initial parameter array. The initialization distribution differs across datasets: normal initialization with standard deviation 0.01 for MNIST, and uniform initialization in [-0.1, 0.1] for Fashion-MNIST.

## Results

### MNIST

Validation accuracy:

| Encoding | Validation accuracy |
|---|---:|
| Angle Encoding | 96.80% |
| Custom Hamiltonian Encoding | 97.32% |

### Fashion-MNIST

| Encoding | Validation accuracy | Local test accuracy |
|---|---:|---:|
| Angle Encoding | 98.00% | 97.57% |
| Custom Hamiltonian Encoding | 98.57% | 98.10% |

Fashion-MNIST training time on the recorded environment:

| Encoding | Training time |
|---|---:|
| Angle Encoding | 575.29 seconds |
| Custom Hamiltonian Encoding | 624.70 seconds |

These timing values are environment-dependent and should not be interpreted as quantum-hardware execution times.

## Software and execution

The circuits are implemented with **PennyLane** and simulated using `default.qubit`, a classical state-vector simulator.

The notebook was developed for a Google Colab-style workflow. It downloads MNIST and Fashion-MNIST through TensorFlow/Keras and saves the trained parameter arrays as `.npz` files.

### Run in Google Colab

1. Upload `solution_final.ipynb` to Google Colab.
2. Install dependencies if they are not already available:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebook cells in order.
4. The notebook trains the models and saves `mnist_weights.npz` and `fashion_weights.npz` in the working directory.

The included `.npz` files contain the saved parameter arrays from the reported runs; rerunning the notebook will train the models again and overwrite these files.

## Notes and scope

- This is a binary classification study, not a full 10-class MNIST or Fashion-MNIST experiment.
- Resizing images to 4 × 4 pixels substantially reduces image information.
- The circuits are simulated on a classical computer; no quantum hardware was used.
- Results are specific to the datasets, preprocessing, model architecture, and training settings used here.
- A higher score in these experiments alone is not evidence of quantum advantage.

## Citation

If you use this project, please cite or link to this repository and the accompanying `report.pdf`.

## Author

Add your name and GitHub profile here.
