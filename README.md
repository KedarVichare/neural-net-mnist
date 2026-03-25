# Neural Net MNIST

Binary classification on MNIST dataset using Artificial Neural Networks.

## Setup

```bash
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook neural_net_mnist.ipynb
```

## Model

- **Architecture**: 2 hidden layers, ReLU activation, Sigmoid output
- **Optimizer**: Adam
- **Loss**: Binary crossentropy
- **Early Stopping**: Enabled

## Dataset

MNIST digits filtered to binary classification (digits 7 vs 9).

## Evaluation

- Confusion matrix
- Learning curves (training/validation loss)
- Accuracy on test data
- Sample predictions
