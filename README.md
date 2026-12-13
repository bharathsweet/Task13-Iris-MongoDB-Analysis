# Task 13 – Iris Dataset Analysis Using MongoDB and Python

## Project Overview

This project focuses on analyzing the Iris Flower Dataset using Python and exploring MongoDB connectivity using PyMongo.

The Iris dataset is loaded from the UCI Machine Learning Repository. Pandas is used to explore the dataset, check missing values, understand its structure, and count different flower species.

MongoDB connectivity is also tested using Python.

## Dataset Information

- **Dataset:** Iris Flower Dataset
- **Source:** UCI Machine Learning Repository
- **Total Records:** 150
- **Total Columns:** 5

**Dataset Link:** https://archive.ics.uci.edu/ml/machine-learning-databases/iris/iris.data

### Dataset Features

1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width
5. Species

## Technologies Used

- Python
- Google Colab
- Pandas
- MongoDB
- PyMongo
- Certifi

## Project Implementation

### 1. Dataset Loading

Loaded the Iris dataset directly from the UCI Machine Learning Repository using Pandas.

### 2. Dataset Exploration

Displayed the first five rows and checked the dataset dimensions.

### 3. Dataset Information

Used `df.info()` to understand column names, data types, and non-null values.

### 4. Missing Value Analysis

Used `df.isnull().sum()` to identify missing values in the dataset.

### 5. Species Count

Used `value_counts()` to calculate the number of records for each flower species.

### 6. MongoDB Connection

Installed and imported PyMongo to establish a connection with MongoDB using MongoClient.

Used a connection test with the MongoDB ping command to verify the connection.

## Results

| Analysis | Result |
|---|---|
| Total Records | 150 |
| Total Columns | 5 |
| Missing Values | 0 |
| Iris-setosa | 50 |
| Iris-versicolor | 50 |
| Iris-virginica | 50 |
| MongoDB | Connection test included |

## What I Learned

- Learned how to load datasets using Pandas.
- Understood dataset structure and information.
- Practiced checking missing values.
- Learned to count and analyze different categories.
- Understood MongoDB connectivity using PyMongo.
- Gained practical experience working with Python and databases.

## How to Run

1. Download the notebook from this repository.
2. Open Google Colab.
3. Upload the `.ipynb` file.
4. Configure your MongoDB connection string securely using Colab Secrets.
5. Run all cells in sequence.

## Conclusion

This project improved my understanding of Python data analysis and MongoDB connectivity. It provided practical experience in exploring datasets and connecting Python applications with a NoSQL database.

**Task 13 – Successfully Completed!**
