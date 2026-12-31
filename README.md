# CIFAR-10 Regularization Techniques for Neural Networks

Study of regularization strategies for a neural network trained on **CIFAR-10**, focused on overfitting and generalization.

## Overview

The project compares:

- A baseline model without regularization
- L2 regularization
- Dropout + Early Stopping
- A combined model using L2 + Dropout + Early Stopping

The combined model was added to complete the experimental design described in the original academic assignment. Because the original notebook did not contain a completed run for that model, no unsupported result is reported for it.

## Dataset

The project uses the [CIFAR-10 dataset](https://www.cs.toronto.edu/~kriz/cifar.html): 50,000 training images and 10,000 test images across 10 classes.

The dataset is downloaded automatically by TensorFlow/Keras.

## Regularization techniques

### Baseline

A fully connected network is intentionally trained without regularization to make overfitting visible.

### L2 regularization

L2 penalties are applied to the kernels of the hidden layers with a coefficient of `0.001`.

### Dropout + Early Stopping

Dropout rates of 0.5, 0.4 and 0.3 are applied after the hidden layers. Early Stopping monitors validation loss with a patience of 5 epochs and restores the best weights.

### Combined model

The combined model applies L2 regularization, Dropout and Early Stopping together.

## Recorded results

The original notebook execution recorded:

| Model | Final training accuracy | Final validation accuracy |
| --- | ---: | ---: |
| No regularization | **67.53%** | **50.45%** |
| L2 | **52.52%** | **50.09%** |
| Dropout + Early Stopping* | **27.00%** | **28.55%** |

*The Dropout + Early Stopping experiment stopped after 16 epochs. Its best recorded validation accuracy was approximately **30.79%**. These values are preserved from the original run.

The combined model is included in the notebook but does not have a recorded benchmark from the original source.

## Key observations

- The baseline displays a large gap between training and validation accuracy, consistent with overfitting.
- L2 reduces model capacity and can narrow the generalization gap.
- Dropout and Early Stopping can control overfitting, but excessive regularization may also reduce predictive performance.
- Regularization should be tuned according to validation behavior instead of being assumed to improve accuracy automatically.

## Running the notebook

Install dependencies:

```bash
pip install -r requirements.txt
```

Then open:

`notebook/cifar10_regularization_techniques.ipynb`

## Repository structure

```text
cifar10-regularization-techniques/
├── README.md
├── requirements.txt
├── .gitignore
└── notebook/
    └── cifar10_regularization_techniques.ipynb
```

## Technologies

`Python` · `TensorFlow` · `Keras` · `CIFAR-10` · `L2 Regularization` · `Dropout` · `Early Stopping` · `Adam` · `Matplotlib` · `NumPy`

## Possible improvements

- Tune regularization hyperparameters.
- Add data augmentation.
- Compare with a CNN-based architecture.
- Keep a separate validation set and preserve the test set for final evaluation.
- Add precision, recall, F1-score and confusion matrices.
- Repeat experiments to measure variance.
