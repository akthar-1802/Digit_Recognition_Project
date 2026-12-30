# Handwritten Digit Recognition

## Objective
Recognize handwritten digits from small grayscale images using a machine learning classifier.

## Dataset
This project uses scikit-learn’s built-in digits dataset. It contains 1,797 labeled images. Each image is 8 × 8 pixels, with pixel values from 0 to 16. The dataset is based on UCI handwritten digit data.

Dataset documentation: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html

## Method
1. Loaded the labeled digit images.
2. Split the data into training and test sets, keeping the digit classes represented in both.
3. Standardized the pixel features.
4. Trained an RBF Support Vector Machine classifier.
5. Evaluated predictions using accuracy, macro F1, and a classification report.
6. Visualized the confusion matrix and sample predictions.

## Results
- Test accuracy: 0.98 (98%)
- Macro F1 score: 0.9799

## Project files
- `digit_recognition.ipynb` — training and evaluation notebook
- `digit_svm_model.joblib` — saved trained model
- `digit_confusion_matrix.png` — confusion matrix chart
- `digit_sample_predictions.png` — examples of actual and predicted digits

## Run
Install the packages:

```powershell
python -m pip install numpy scikit-learn matplotlib seaborn joblib jupyter
```

Open `digit_recognition.ipynb` in VS Code and run the notebook cells from top to bottom.