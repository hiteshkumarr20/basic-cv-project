# MNIST Handwritten Digit Classification using CNN

## Project Overview
This project demonstrates basic **computer vision** and **deep learning** skills using the MNIST dataset.  
A Convolutional Neural Network (CNN) is trained to classify handwritten digits (0–9).

---

## Dataset
- **MNIST Handwritten Digits Dataset** (available via Keras)
- 60,000 training images, 10,000 test images
- Images are 28x28 grayscale

> Dataset is loaded automatically in the notebook. No need to download manually.

---

## Methodology
1. Load and normalize dataset
2. One-hot encode labels
3. Build CNN:
   - Conv2D → MaxPooling → Conv2D → MaxPooling → Flatten → Dense → Dropout → Output
4. Train for 5 epochs
5. Evaluate model on test set
6. Visualize results:
   - Confusion matrix
   - Sample predictions

---

## Visualizations
All plots are saved in the `images/` folder:

- **Confusion Matrix**  
![Confusion Matrix](images/confusion_matrix.png)

- **Sample Predictions**  
![Sample Predictions](images/sample_predictions.png)

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/hiteshkumarr20/basic-cv-project.git

Install packages:

pip install tensorflow numpy matplotlib seaborn scikit-learn


Open notebook:

jupyter notebook notebooks/mnist_cnn.ipynb


Run all cells sequentially

Libraries Used

TensorFlow / Keras

NumPy

Matplotlib

Seaborn

Scikit-learn

Author

Hitesh Kumar