# MNIST CNN in PyTorch

A convolutional neural network built from scratch in PyTorch for handwritten digit classification on the MNIST dataset.

## Results
- **Test Accuracy**: 99.30% (after 10 epochs)
- Architecture: 2 conv layers → ReLU → max pooling → dropout → fully connected
- Optimizer: Adam (lr=0.001)

### Training Loss
![Training Loss](training_loss.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

## Notebook
Full code, outputs, and visualizations: [mnist_cnn.ipynb](mnist_cnn.ipynb)

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook
