# 🚗 Traffic Accident Analysis – Power BI Dashboard

## 🌟 Project Overview
This project presents a **data-driven analysis** of road traffic accidents. The core objective is to transform raw accident data into actionable **insights** visualized through an interactive **Power BI dashboard**.

The analysis focuses on uncovering relationships between:
* **Environmental Factors:** Road surface conditions, weather impact, light conditions.
* **Accident Attributes:** Severity (Fatal, Serious, Slight), time-based patterns (hour, month, year).
* **Vehicle & Road Types:** Classification of vehicles involved and the types of roads where accidents occur.

### 🎯 Key Questions Addressed
* What are the **high-risk times** of day/month for accidents?
* How do **weather conditions** and **road surface** impact accident severity?
* What are the overall **trends** in accident frequency and severity over the years?

---

## 📝 Dataset
* **Source:** [Kaggle – Road Traffic Accidents] (https://www.kaggle.com/datasets/saurabhshahane/road-traffic-accidents)
* **Scope:** Contains over **12000+ records** of road accidents.
* **Key Fields:** Accident Severity, Date/Time, Road Surface, Weather Conditions, Vehicle Type, Location data.

---

## 🛠 Tools & Technologies
| Tool | Purpose |
| :--- | :--- |
| **Power BI Desktop** | Dashboard Creation, Data Modeling (DAX), and Visualization. |
| **Python / Excel** | Initial Data Cleaning, Transformation, and Preprocessing. |
| **Kaggle** | Dataset Source. |

---

## ⚙️ Methodology

### 🧹 Data Cleaning & Preprocessing
The dataset was prepared meticulously to ensure the accuracy and reliability of the final dashboard.
* **Handling Missing Data:** Identification and removal/imputation of missing or inconsistent values.
* **Standardization:** Correcting and standardizing column names and categorical values (e.g., merging similar labels).
* **Data Type Correction:** Ensuring all fields (especially Dates, Times, and Categorical features) were in the correct format.
* **Feature Engineering (Calculated Columns):**
    * Extracting **Month Name** and **Hour of Day** for time-series analysis.
    * Mapping numerical **Severity Codes** to descriptive labels (**Fatal, Serious, Slight**).

### 🔎 Exploratory Data Analysis (EDA)
EDA was crucial for understanding the data distribution and informing the dashboard design. Key findings included:
* Identifying the most frequent **road conditions** associated with accidents.
* Analyzing the correlation between **weather conditions** and **accident severity**.
* Pinpointing **high-frequency periods** (e.g., evening rush hour) for visualization focus.

---

## 📊 Power BI Dashboard: Visual Insights
The interactive dashboard is designed for fast and intuitive exploration of the accident data, following a modern, clean UI/UX design.

### Key Visuals:
* **Stacked Bar Chart:** Accidents by **Road Surface** vs. **Severity** (e.g., to show that while dry roads have the highest volume, specific conditions might increase fatality risk).
* **Line/Area Charts:** Displaying **Monthly** and **Yearly trends** to identify seasonality and long-term changes.
* **Donut Chart:** Clear distribution of **Accident Severity** (Fatal, Serious, Slight).
* **Card Visuals:** Key Performance Indicators (KPIs) like Total Accidents and Average Severity Score.
* **Interactive Slicers:** Allow users to filter the entire report by **Year, Road Type, Location,** and **Weather Condition**.

### 📸 Dashboard Preview

*<img width="1125" height="634" alt="page 1" src="https://github.com/user-attachments/assets/8c625942-a006-4efe-b840-cadfa1e88d13" />
<img width="1115" height="623" alt="page2" src="https://github.com/user-attachments/assets/d2da5023-7b9e-45ba-9cf2-68c1a26a34dc" />
<img width="1098" height="626" alt="page3" src="https://github.com/user-attachments/assets/1e26c392-5610-4b8a-bef4-add29a3b4851" />

*

---

## 💡 Key Insights Uncovered

1.  **Road Conditions:** The vast majority of accidents occur on **Dry** or **Wet** roads.
2.  **Severity & Environment:** While most accidents are **Slight Injuries**, **Serious/Fatal** accidents show a higher concentration during periods of **poor visibility, fog, or harsh weather**.
3.  **Time-Based Patterns:** The highest frequency of accidents occurs during **evening peak hours** (typically 4 PM to 6 PM).
4.  **Seasonality:** **Winter months** (e.g., November, December) tend to have a higher proportion of severity-based accidents compared to the summer.

---

## 🤝 Contributions
All suggestions, feature requests, and pull requests are warmly welcome! If you find a bug or have an idea for improvement, please open an issue.
