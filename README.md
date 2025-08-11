<!-- README.md for Haberman EDA -->
<h1 align="center">🩺 Haberman Survival Dataset — Exploratory Data Analysis (EDA)</h1>

<p align="center">
  <strong>Understand survival patterns of breast cancer patients after surgery — visualized & explained.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-%E2%89%A512.0-lightgrey?style=flat-square" alt="Pandas">
  <img src="https://img.shields.io/badge/Seaborn-Plotting-orange?style=flat-square" alt="Seaborn">
  <img src="https://img.shields.io/badge/Notebook-Jupyter-yellow?style=flat-square" alt="Jupyter">
</p>

---

## 📌 Project Overview
This repository contains an <strong>Exploratory Data Analysis (EDA)</strong> of the <strong>Haberman Survival Dataset</strong>.  
The dataset tracks survival information for breast cancer patients who underwent surgery.  

**Primary Goals:**  
- 📊 Explore the dataset structure and cleanliness  
- 📈 Visualize feature distributions and relationships  
- 🔍 Highlight features linked to 5-year survival outcomes  

---

## 📂 Dataset Information (Quick View)
**Source:** UCI Machine Learning Repository — <em>Haberman's Survival Dataset</em>

<table>
  <thead>
    <tr>
      <th align="left">Column</th>
      <th align="left">Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>age</code></td>
      <td>Age of patient at time of operation (years)</td>
    </tr>
    <tr>
      <td><code>operation_year</code></td>
      <td>Year of operation (year - 1900)</td>
    </tr>
    <tr>
      <td><code>axillary_lymph_node</code></td>
      <td>Number of positive axillary lymph nodes detected</td>
    </tr>
    <tr>
      <td><code>survival_status</code></td>
      <td>
        1 → survived 5 years or longer<br>
        2 → died within 5 years
      </td>
    </tr>
  </tbody>
</table>

---

## 🛠️ Technologies Used
- 🐍 **Python 3**  
- 📦 **Pandas** — data loading & manipulation  
- ➗ **NumPy** — numeric operations  
- 🎨 **Matplotlib & Seaborn** — visualization  
- 📓 **Jupyter Notebook** — interactive exploration  

---

## 📊 Analysis Performed
<details>
<summary>Click to expand — Analysis Steps</summary>

### 1️⃣ Data Cleaning & Preprocessing
- Renamed columns for clarity  
- Checked for missing/invalid values  
- Inspected dataset shape & basic statistics  

### 2️⃣ Univariate Analysis
- Histograms for feature distributions (`age`, `operation_year`, `axillary_lymph_node`)  
- Box plots for outlier detection  

### 3️⃣ Bivariate Analysis
- Pair plots & scatter plots to compare variables  
- Color coding by `survival_status` for better separation  

### 4️⃣ Multivariate Analysis
- Combined feature relationships using pairplots & jointplots with survival status as hue  

</details>

---

## 📸 Sample Visuals
> Images are stored in `haberman_plots/` — ensure these files are present in the repo.

**📍 Histogram — Age Distribution**  
<img src="haberman_plots/plot_1.png" width="500">

**📍 Box Plot — Axillary Lymph Nodes**  
<img src="haberman_plots/plot_2.png" width="500">

**📍 Pair Plot — All Features**  
<img src="haberman_plots/plot_3.png" width="500">

---


## 📈 Key Insights
- ✅ Most patients survived **5 years or longer** after surgery.  
- ⚠️ Higher **axillary lymph node counts** strongly correlate with lower survival rates.  
- 🕰️ **Age** has a moderate effect but is less predictive than lymph node count.  

---
##💡 Tip:
If you want to regenerate all visualizations from scratch, make sure haberman.csv is in the same folder as the notebook.
Then in Jupyter, go to Kernel → Restart & Run All.

🧾 Files in this Repo
File/Folder	Description
habermanEDA_project.ipynb	Main notebook containing the EDA & visualizations
haberman.csv	Dataset file (if included)
haberman_plots/	Exported .png plot images used in the README
README.md	This documentation file

📌 References & Data Source
📄 Dataset: UCI Machine Learning Repository — Haberman's Survival Dataset

📚 Documentation:

Pandas Docs

NumPy Docs

Matplotlib Docs

Seaborn Docs

🌟 Acknowledgements
Special thanks to:

UCI Machine Learning Repository for providing the dataset

Open-source contributors maintaining the Python data stack

Data science practitioners worldwide for visual inspiration

📬 Connect
If you found this project helpful:
⭐ Star this repo on GitHub


## ▶️ How to Run Locally
To run this project on your machine:

```bash
# 1️⃣ Clone the Repository
git clone https://github.com/your-username/haberman-eda.git
cd haberman-eda

# 2️⃣ Install Required Dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3️⃣ Launch the Jupyter Notebook
jupyter notebook habermanEDA_project.ipynb

