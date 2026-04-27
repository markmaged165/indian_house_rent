# 🏠 Indian House Rent Prediction

This project analyzes the rental housing market in India and builds a machine learning model to predict rent prices based on various features.

## 📂 Project Structure
* `Indian_House_Rent_Dataset.csv`: Original raw dataset.
* `cleaned_indian_housing.csv`: Data after cleaning and preprocessing.
* `indian_housing_model.ipynb`: Jupyter notebook containing the model training.
* `housing-template.ipynb`: Exploration and visualization template.

## 📊 Dataset Features
The model uses features such as:
* **BHK**: Number of Bedrooms, Hall, Kitchen.
* **Rent**: Target variable for prediction.
* **Size**: Area of the house in sqft.
* **City**: Location of the property.
* **Area Type**: Super Area vs Carpet Area.

## 🛠️ Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
