# 🎓 Student Performance Analysis (Portuguese Secondary School)

## 🔍 Project Overview  
This project analyzes the **Student Performance dataset** from UCI to uncover insights about students' academic outcomes. The goal is to explore relationships among demographic, social, and academic factors affecting students' **final grades (G3)**, and to build a regression model to predict G3 based on correlated features.

# 📁 Dataset  
Source: [UCI Machine Learning Repository – Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)  
Description: Includes student achievement data in two Portuguese courses (Math and Portuguese) with attributes such as study time, family background, alcohol consumption, absences, and past grades (G1, G2).

# 📁 Files in the Repository  
📓 `student_performance.ipynb` – Jupyter Notebook with full data cleaning, visualization, and machine learning  
📄 `student-mat.csv` – Dataset containing student performance in Math  
📄 `student-por.csv` – Dataset containing student performance in Portuguese (not used in this notebook)

# 🛠️ Tools & Libraries Used  
- Python 3.x  
- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  
- Jupyter Notebook

# 🧪 Features & Analysis Performed  
- Loaded and inspected dataset  
- Checked for missing/null values  
- Visualized correlation heatmap to identify features highly related to `G3`  
- Selected top features (`G1`, `G2`, `studytime`, `failures`) for prediction  
- Built and evaluated a Linear Regression model to predict final grade `G3`  
- Assessed model performance using:
  - R² Score: `0.78`  
  - RMSE: `2.11`  
  - MSE: `4.47`

# 📊 Sample Visualizations  
- 📌 Correlation Heatmap (G3 with all variables)  
- 📌 Bar Chart – Actual vs Predicted Final Grades for test students  
- 📌 Histograms and distribution plots of selected features

# 🧠 Machine Learning Model  
- **Model**: Linear Regression  
- **Target Variable**: `G3` (Final Grade)  
- **Top Features Used**: `G1`, `G2`, `studytime`, `failures`  
- **Performance**: Model explained **78%** variance in G3 with low average error

# 🏁 How to Run  
1. Clone the repository or download the `.ipynb` and dataset  
2. Open the notebook in **Jupyter** or **Google Colab**  
3. Make sure the required libraries are installed  
4. Run the notebook cells in sequence to view the analysis

# 👩‍💻 Author  
**Hani Bint E Rauf** – Master’s in Data Science  
📧 Email: hanibinterauf@gmail.com  

🔗 Find me on freelancing platforms:  
- [Fiverr Profile](https://www.fiverr.com/s/zW1g4W3)  
- [Upwork Profile](https://www.upwork.com/freelancers/~019d4357ab0eabf7fc?mp_source=share)  
