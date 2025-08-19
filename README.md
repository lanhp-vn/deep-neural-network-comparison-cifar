# Deep Neural Network Comparison on CIFAR-10

This project implements and compares two deep neural network architectures on the CIFAR-10 dataset for image classification.

## Dataset
- **CIFAR-10**: 60,000 32x32 color images in 10 classes
- **Training set**: 45,000 images
- **Validation set**: 5,000 images  
- **Test set**: 10,000 images
- **Classes**: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

## Model Architectures

### First Network (Basic CNN)
- **Architecture**: 3 Conv2D layers + 2 MaxPooling2D layers + 2 Dense layers
- **Parameters**: 71,702
- **Training epochs**: 50
- **Batch size**: 1024
- **Learning rate**: 1e-2

### Second Network (Advanced CNN)
- **Architecture**: Multiple Conv2D layers with BatchNormalization + MaxPooling2D + Dense layers with Dropout
- **Parameters**: ~3.8M (under 4M limit)
- **Training epochs**: 50
- **Batch size**: 1024
- **Learning rate**: 1e-2

## Performance Results

| Model | Test Accuracy | Test Loss | Parameters |
|-------|---------------|-----------|------------|
| First Network | 60.76% | 1.458 | 71,702 |
| Second Network | 76.23% | 1.144 | ~3.8M |

## Key Findings
- The second network achieves **15.47% higher accuracy** than the first network
- The second network shows better generalization with lower test loss
- Both models demonstrate overfitting tendencies during training
- Random sample testing shows the second network achieves approximately **30% pass rate** on individual predictions

## Technologies Used
- TensorFlow/Keras
- NumPy
- Matplotlib
- PIL
- Scikit-learn

## Training Details
- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Data Normalization**: Pixel values scaled to [0,1] range
- **Validation Split**: 10% of training data used for validation
