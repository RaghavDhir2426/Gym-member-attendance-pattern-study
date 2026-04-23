# Gym Member Attendance Pattern Study

## 📌 Project Overview
This project is a data science study aimed at understanding and predicting gym attendance patterns. By analyzing historical check-in data, we identify peak hours, demographic trends, and the impact of weather on gym occupancy.

## 📁 Dataset
The data used in this study is sourced from **Kaggle**.
* **File Name:** `data.csv`
* **Focus:** Time-series analysis of gym crowdedness and member behavior.
* **Key Variables:** Timestamp, Number of People, Day of the Week, Temperature, and Is_Weekend.

## 🛠️ Tools & Libraries
* **Environment:** Google Colab / Python
* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Machine Learning:** `scikit-learn` (Linear and Multiple Regression)

## 📊 Key Operations Performed
1. **Data Cleaning:** Handling missing values and converting date strings into datetime objects.
2. **Exploratory Data Analysis (EDA):**
   * **Pie Chart:** Distribution of visits between Weekdays and Weekends.
   * **Bar Graph:** Average attendance per day of the week.
   * **Histogram:** Frequency distribution of gym occupancy levels.
   * **Scatter Plot:** Correlation between outdoor temperature and attendance.
3. **Regression Analysis:** * Developed a **Linear Regression** model to predict crowd size.
   * Analyzed the **Correlation Matrix (Heatmap)** to find the strongest predictors of attendance.

## 🚀 How to Use
1. **Upload Files:** Upload `data.csv` and the `.ipynb` notebook to your Google Colab environment.
2. **Run Cells:** Execute the code cells sequentially to generate visualizations.
3. **Predict:** Use the Regression section to input specific parameters (like temperature or time) to get a predicted crowd count.

## 📝 Findings & Conclusion
* **Peak Hours:** The highest attendance was consistently observed during [Insert Time, e.g., 5 PM - 8 PM].
* **Weather Impact:** There is a [Positive/Negative] correlation between temperature and the number of members present.
* **Model Accuracy:** The regression model achieved an R-squared score of [Insert your R2 Score, e.g., 0.72], indicating a strong predictive capability.

