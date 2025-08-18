Project: Titanic Survival Prediction
1. Project Summary
The objective of this project is to analyze the data of the Titanic passengers to build a machine learning model capable of predicting whether a passenger would have survived the shipwreck or not. Through a detailed exploratory analysis and feature engineering, the goal is to identify the key factors that determined survival.

2. Exploratory Data Analysis (EDA)
The analysis process followed a sequential exploration to understand the relationships between the different variables and the survival rate.

2.1. Loading and Initial Inspection
The first step was to load the dataset (train.csv) and perform an initial inspection with .head() and .info() to verify the correct data loading, the types of variables, and the presence of null values.

2.2. Analysis of Key Demographic Variables
A deeper look into the main characteristics of the passengers was taken to find initial patterns:

Social Class (Pclass): The distribution of passengers by social class was analyzed. The majority of passengers traveled in third class, which suggests a strong socioeconomic segmentation on board.

Sex: The analysis showed a higher number of male passengers than female passengers. This variable turned out to be a fundamental predictor, as was confirmed later.

Sex-Class Relationship: The information on sex and class was cross-referenced, observing the distribution of men and women in each of the three classes.

2.3. Survival Analysis
The analysis focused on the target variable (Survived) to understand the most determining factors:

Overall Survival Rate: The total number of survivors and deceased was calculated to establish a baseline.

Survival by Sex and Class: Using pivot tables (pivot_table) and cross-tabulations (crosstab), the "women and children first" hypothesis was confirmed. Women in first and second class had the highest survival rates, while men in third class had the lowest.

2.4. Detailed Feature Analysis (Feature Drills)
A deep investigation of specific variables was carried out to extract more information:

Age: The age distribution of the passengers was analyzed. Null values were handled, and it was studied how age, especially being a child, influenced survival.

Cabin and Deck: Despite the large number of null values, the deck letter was extracted from the cabin. This new feature helped correlate the physical location on the ship with survival.

Port of Embarkation (Embarked): The distribution of passengers according to their port of origin was analyzed.

Traveling Alone (Alone): A new boolean variable was created to identify passengers traveling alone, combining the siblings/spouses (SibSp) and parents/children (Parch) columns.

3. Feature Engineering and Modeling
Based on the conclusions from the EDA, the dataset was prepared for modeling:

Handling Nulls: The remaining null values in columns like Age and Embarked were imputed.

Categorical Transformation: Variables such as Sex, Embarked, and Deck were converted to a numerical format using One-Hot Encoding.

Selected Model: (Here you explain the model you chose, for example: "A RandomForestClassifier was chosen for its robustness...")

4. Results and Conclusions
The final model achieved an accuracy of 80% on the test dataset.

Key Survival Factors: The analysis and the model confirm that sex, social class, and age were the most determining factors for surviving the shipwreck.

Conclusions: This project demonstrates how, through a structured process of data analysis and feature engineering, it is possible to build a functional predictive model and draw historically relevant conclusions.

5. How to Run the Project
Clone this repository: git clone [URL_OF_YOUR_REPOSITORY]

Install the dependencies: pip install -r requirements.txt

Run the Jupyter Notebook: Titanic_Poject_EDA.ipynb