# Handwritten Digit Classification

## Project Overview

This project develops a handwritten digit classification system using Python and Scikit-learn. The objective is to recognize handwritten digits using supervised machine learning algorithms.

## Dataset

The project uses the Scikit-learn Digits dataset.

- Total images: 1,797
- Image size: 8 × 8 pixels
- Features: 64 pixel values
- Classes: Digits from 0 to 9
- Training samples: 1,437
- Testing samples: 360

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Model Performance

| Model | Test Accuracy |
|---|---:|
| KNN (K = 1) | 97.78% |
| KNN (K = 3) | 98.33% |
| KNN (K = 5) | 98.61% |
| KNN (K = 9) | 98.06% |
| Logistic Regression | 97.50% |

## Best Model

- Algorithm: K-Nearest Neighbours (KNN)
- Best K value: 5
- Test accuracy: 98.61%
- Correct predictions: 355 out of 360

## Conclusion

KNN with K = 5 achieved the highest test accuracy among the evaluated models. Logistic Regression achieved 97.50% accuracy. This project demonstrates the fundamental workflow of supervised machine learning, including data preparation, model training, testing, evaluation and visualization.

## How to Run

1. Open the notebook in Google Colab.
2. Run all cells.
3. View the model accuracy and prediction visualizations.

## Project Notebook

https://colab.research.google.com/drive/1FKQvTcZe2cju1Ej6Gaquiwf7H2rbQpa_?usp=sharing
