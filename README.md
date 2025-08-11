Haberman Survival Dataset - Exploratory Data Analysis (EDA)
📌 Project Overview
This project performs an Exploratory Data Analysis on the Haberman Survival Dataset, which contains data about breast cancer patients who underwent surgery.
The primary goal is to understand the data, explore relationships between variables, and visualize survival patterns of patients.

📂 Dataset Information
Source: UCI Machine Learning Repository - Haberman's Survival Dataset

Columns:

age — Age of the patient at the time of operation (in years)

operation_year — Year of the operation (year - 1900)

axillary_lymph_node — Number of positive axillary lymph nodes detected

survival_status — Patient survival status:

1 → survived 5 years or longer

2 → died within 5 years

🛠️ Technologies Used
Python 3

Pandas → Data manipulation

NumPy → Numerical computations

Matplotlib & Seaborn → Data visualization

📊 Analysis Performed
Data Cleaning & Preprocessing

Renaming columns for clarity

Checking for missing values

Understanding dataset shape & distribution

Univariate Analysis

Histograms to check distributions of each feature

Box plots to identify outliers

Bivariate Analysis

Pair plots to visualize relationships between variables

Survival status comparison plots

Multivariate Analysis

Relationship between all variables with survival status as hue

📈 Key Insights
Most patients in the dataset survived 5 years or longer after surgery.

Number of axillary lymph nodes is a strong indicator of survival chances — higher counts are linked with lower survival rates.

Age has a less direct but noticeable effect on survival.

▶️ How to Run
Clone the repository:

bash
Copy
Edit
git clone https://github.com/your-username/haberman-eda.git
cd haberman-eda
Install dependencies:

bash
Copy
Edit
pip install pandas numpy matplotlib seaborn
Run the Jupyter Notebook:

bash
Copy
Edit
jupyter notebook habermanEDA_project.ipynb
📌 References
UCI ML Repository

Python, Pandas, Matplotlib, Seaborn documentation












