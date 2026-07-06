# Iris Flower Classification

## Project Overview

This project was developed as part of my Artificial Intelligence and Machine Learning Virtual Internship.

The objective of the project is to build a machine learning classification model that can classify Iris flowers into three different species:

- Setosa
- Versicolor
- Virginica

The classification is performed using four flower measurements:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

## Dataset

The project uses the Iris dataset available in the Scikit-learn library.

The dataset contains 150 flower samples belonging to three different species.

Each flower sample contains four numerical features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The target variable represents the Iris flower species.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## Project Workflow

The following steps were performed in this project:

1. Imported the required Python libraries.
2. Loaded the Iris dataset using Scikit-learn.
3. Converted the dataset into a Pandas DataFrame.
4. Explored the dataset and checked for missing values.
5. Analyzed the statistical properties of the dataset.
6. Visualized the features using histograms and scatter plots.
7. Divided the dataset into training and testing sets.
8. Trained a Logistic Regression classification model.
9. Used the trained model to make predictions.
10. Evaluated the model using accuracy, precision, recall, F1-score, and confusion matrix.
11. Tested the trained model using new flower measurements.

## Machine Learning Model

The Logistic Regression algorithm was used for classification.

The dataset was divided into:

- 80% Training Data
- 20% Testing Data

The model was trained using the training dataset and evaluated using the testing dataset.

## Model Performance

The trained Logistic Regression model achieved an accuracy of:

**96.67%**

Out of 30 test samples:

- 29 samples were classified correctly.
- 1 Versicolor sample was incorrectly classified as Virginica.

The model performance was also evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

## Project Structure

    iris_dataset_classification/
    │
    ├── iris.ipynb
    ├── README.md
    └── requirements.txt

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.

       pip install -r requirements.txt

3. Open the Jupyter Notebook.

       jupyter notebook iris.ipynb

4. Run all the cells in the notebook.

## Requirements

The following Python libraries are required:

- pandas
- matplotlib
- scikit-learn
- jupyter

## Conclusion

The Iris Flower Classification project demonstrates a complete basic machine learning workflow.

The project includes data loading, data exploration, data visualization, train-test splitting, model training, prediction, and model evaluation.

The Logistic Regression model achieved an accuracy of 96.67% and successfully classified Iris flowers into Setosa, Versicolor, and Virginica species based on their sepal and petal measurements.

## Author

Akshiv Varsha