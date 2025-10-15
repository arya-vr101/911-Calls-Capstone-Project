# 911 Calls Data Capstone Project

## Project Overview
This project analyzes **911 emergency call data** to uncover patterns and insights in call volume based on **time, day, and reason for the call**.  
By using **Python**, **Pandas**, **Matplotlib**, and **Seaborn**, the notebook explores how different factors affect emergency call trends and visualizes them through **heatmaps** and **cluster maps**.

---

## Objectives
- Perform **data cleaning** and **feature engineering** on the 911 dataset.  
- Extract useful time-based features like **Hour**, **Month**, and **Day of Week**.  
- Analyze **common emergency types** (Traffic, Fire, EMS).  
- Visualize trends to understand **when and why** most emergencies occur.  
- Create **heatmaps** and **cluster maps** to identify temporal patterns.

---

## Key Steps
### 1️⃣ Data Preparation
- Converted timestamps to datetime format.  
- Created new columns: `Hour`, `Month`, and `Day of Week`.  
- Mapped weekday numbers (0–6) to day names (Mon–Sun).  

### 2️⃣ Exploratory Data Analysis (EDA)
- Identified the **top reasons** for 911 calls.  
- Analyzed **call frequency by month** and **hour of day**.  
- Created **count plots** and **time series trends** for visual insights.

### 3️⃣ Heatmaps & Cluster Maps
- **Day of Week vs Hour Heatmap** → shows busiest hours and days.  
- **Cluster Map** → groups similar patterns of emergency activity.  
- **Day of Week vs Month Heatmap** → shows seasonal and weekly trends.  
- **Cluster Map (Month)** → identifies monthly call behavior patterns.

---

## Insights
- 911 calls peak during **weekdays and daytime hours**.  
- **Traffic-related calls** dominate during work hours.  
- **Fire and EMS** calls show different temporal distributions.  
- Cluster analysis groups similar patterns across time, revealing **hidden relationships** between days and months.

---

## Technologies Used
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**

---

## Sample Visuals
- **Heatmap:** 911 calls by Day of Week and Hour  
- **Cluster Map:** Similarities in emergency call patterns  
- **Count Plot:** Call reasons and monthly distribution  

---

## Dataset Description
The dataset contains details of emergency 911 calls, including:
| Column | Description |
|:--------|:-------------|
| `lat`, `lng` | Latitude and longitude |
| `desc` | Description of the call |
| `title` | Type of emergency (Traffic, Fire, EMS) |
| `timeStamp` | Date and time of the call |
| `twp` | Township name |
| `addr`, `zip` | Address and ZIP code |

---

## Key Learning Outcomes
- Data preprocessing using Pandas  
- Feature extraction from datetime objects  
- Applying **groupby()**, **unstack()**, and **heatmap visualizations**  
- Interpreting **cluster patterns** using Seaborn  

---

## Author
**Arya V R**  
🎓 B.Sc. Mathematics | Aspiring Data Scientist  
   Passionate about Data Analytics, Visualization & Machine Learning  
🔗 [GitHub](https://github.com/arya-vr101) | [LinkedIn](https://www.linkedin.com/in/arya-vr)

---

## Conclusion
This project provides a hands-on demonstration of **data analysis and visualization skills** using a real-world emergency dataset.  
It highlights how Python and Seaborn can uncover meaningful insights from time-series and categorical data.

---

⭐ **If you found this project helpful, don’t forget to give it a star!**
