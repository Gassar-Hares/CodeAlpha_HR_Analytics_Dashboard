# 📊 HR Analytics & Attrition Dashboard (CodeAlpha Internship - Task 2)

An interactive and executive-ready Power BI dashboard designed to analyze and optimize Human Resources processes, track employee turnover, and utilize AI-driven analytics to predict workforce attrition.


## 🎯 Project Objectives (Task Requirements)
* **Track Turnover & Headcount:** Monitor employee turnover rates and evaluate total workforce size.
* **Analyze Satisfaction & Performance:** Visualize employee job satisfaction levels across departments alongside performance ratings.
* **Predictive Analytics:** Leverage built-in AI components to forecast employee attrition drivers to aid proactive hiring and retention decisions.


## 📈 Dashboard Key Features & Metrics
* **Total Employees:** Displays the exact workforce count of **1,470** active employees.
* **Attrition Rate:** Calculated using custom DAX measures, showing an overall attrition rate of **16.12%**.
* **Job Satisfaction by Department:** Bar chart illustrating the average satisfaction scores across *Sales, Research & Development, and Human Resources*.
* **Performance Rating Analysis:** Donut chart analyzing employee ratings (84.63% at Rating 3 and 15.37% at Rating 4).
* **Predictive Insights (Key Influencers):** An AI visual configured to analyze what drives employee attrition to be `Left`. Key findings indicate that:
  * Working **OverTime** increases the likelihood of leaving by **2.93x**.
  * Having a tenure of **1 year or less** at the company increases attrition risk by **2.70x**.


## 🛠️ Data & Formulas Used (DAX Measures)
Below are the key DAX formulas built for this report:

### 1. Total Employees
```DAX
Total Employees = COUNT('IBM HR Analytics Employee Attrition & Performance'[EmployeeNumber])
Attrition Count = CALCULATE([Total Employees], 'IBM HR Analytics Employee Attrition & Performance'[Attrition] = "Left")
Attrition Rate % = DIVIDE([Attrition Count], [Total Employees], 0)```
