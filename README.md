Titanic Data Analysis
Exploratory Data Analysis (EDA) to understand passenger demographics, survival patterns, and variable relationships.

Dataset Columns: PassengerId, Survived, Pclass, Name, Sex, Age, Parch, Ticket, Fare, Cabin, Embarked.

Visualizations:

Histograms: Examined distributions of numeric variables (Age, Fare, Parch) and identified skewness and outliers.

Boxplots: Detected outliers and observed the spread of numeric features.

Scatterplots: Explored relationships between numeric variables (e.g., Age vs Fare).

Countplots / Bar Charts: Visualized categorical variables (Survived, Pclass, Sex, Embarked) and class distributions.

Heatmap: Highlighted correlations among numeric variables to understand relationships and feature importance.

Key Insights:

Age and Fare are skewed with extreme values.

Categorical variables like Survived, Pclass, and Sex are straightforward to analyze.

Outliers in Age and Fare may affect statistics and modeling, so robust measures or transformations may be necessary.

How to Run:

Install dependencies: pip install pandas matplotlib seaborn

Place titanic.csv in the project folder.

Run the Jupyter Notebook (Titanic_EDA.ipynb) to reproduce analysis.