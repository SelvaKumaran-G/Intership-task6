# Task 6 - K-Nearest Neighbors (KNN) Classification

## Objective

The objective of this project is to implement the K-Nearest Neighbors (KNN) Classification algorithm using the Iris dataset and evaluate its performance.

---

## Dataset

- Dataset: Iris Dataset
- Records: 150
- Features:
  - SepalLengthCm
  - SepalWidthCm
  - PetalLengthCm
  - PetalWidthCm
- Target:
  - Species

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Steps Performed

1. Loaded the Iris dataset.
2. Removed the ID column.
3. Separated features and target.
4. Normalized the feature values using StandardScaler.
5. Split the dataset into training and testing sets.
6. Trained KNN models using different K values (1–20).
7. Selected the best K based on accuracy.
8. Evaluated the model using:
   - Accuracy Score
   - Classification Report
   - Confusion Matrix
9. Visualized:
   - Accuracy vs K
   - Decision Boundary

---

## Machine Learning Algorithm

K-Nearest Neighbors (KNN)

---

## Evaluation Metrics

- Accuracy Score
- Confusion Matrix
- Classification Report

---

## Results

The model achieved high classification accuracy on the Iris dataset. Different K values were tested, and the best K value was selected based on maximum accuracy.

---

## Conclusion

The KNN classifier successfully classified Iris flower species after feature normalization. The experiment demonstrated the importance of selecting an appropriate K value and showed how normalization improves KNN performance.