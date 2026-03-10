# Student Performance Prediction (Machine Learning)

This project uses machine learning to **predict student academic
performance** based on factors such as study time, family background,
school support, and other socio‑academic variables.

The model is trained on the **Student Performance Dataset** and uses
**Linear Regression** to predict the final grade (`G3`).

## Project Goal

Predict student performance (final grade or pass/fail outcome) using
machine learning techniques.

## Dataset

Dataset: Student Performance Dataset\
Source: UCI Machine Learning Repository

Features include: - Study time - Number of past class failures -
Parental education level - School support - Internet access - Absences -
Previous grades (G1, G2)

Target variable: - `G3` → Final grade

## Technologies Used

-   Python
-   Pandas
-   Scikit-learn
-   Matplotlib
-   Seaborn
-   Jupyter Notebook

## Installation

Clone the repository:

    git clone https://github.com/yourusername/student-performance-ml.git
    cd student-performance-ml

Install required libraries:

    pip install -r requirements.txt

## Usage

1.  Place the dataset inside the `data/` folder.
2.  Run the notebook or Python script to:
    -   Load the dataset
    -   Preprocess the data
    -   Train the machine learning model
    -   Evaluate model performance
    -   Visualize predictions

## Machine Learning Workflow

1.  Load dataset
2.  Data preprocessing
3.  Feature encoding
4.  Train-test split
5.  Model training (Linear Regression)
6.  Model evaluation (MSE and R² score)
7.  Visualization of predicted vs actual grades

## Project Structure

student_performance_ml/ │ ├── data/ │ └── student-mat.csv │ ├──
notebooks/ │ └── student_performance_analysis.ipynb │ ├── README.md └──
requirements.txt

## Author

Takunda Stephen Jeremiah Nyangani\
BCom Honours Degree in Data Science and Informatics\
Midlands State University
