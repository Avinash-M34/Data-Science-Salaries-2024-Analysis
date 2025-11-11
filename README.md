# Data-Science-Salaries-2024-Analysis
Project Overview

This project performs an in-depth analysis of Data Science Salaries (2024) across different roles, experience levels, company sizes, and work types (remote/on-site).
The goal is to understand which factors influence salaries in the data industry and how job attributes like experience, company location, and employment type impact compensation.

The analysis focuses on uncovering insights that can guide:

Job seekers exploring data science roles

Organizations benchmarking salary structures

Analysts learning real-world EDA techniques

🛠️ Tools & Libraries Used
Category	Tools / Libraries
Programming Language	Python
Data Handling	Pandas, NumPy
Visualization	Matplotlib, Seaborn
Environment	Jupyter Notebook
Dataset	DataScience_Salaries_2024.csv

Project Objectives

1. Clean and prepare the dataset for accurate analysis

2.Standardize and rename categorical variables for readability

3. Explore data through descriptive statistics and visualizations

4.Identify salary trends based on:

      Experience level

      Job title

     Employment type

     Company size

     Remote work ratio

    Country / company location

 5. Present key insights through visually compelling plots and charts

Data Cleaning & Preparation

   Removed duplicate entries and verified missing data

   Renamed coded values (e.g., “EN → Junior”, “SE → Expert”, etc.)

   Converted numerical fields to categorical (e.g., remote ratio values → "Fully Remote", "On-site")

  Created a clean copy of the dataset for safe experimentation

Exploratory Data Analysis (EDA)

1️⃣ Experience Level Distribution

Visualized the proportion of employees across experience levels.

Found Intermediate and Expert professionals dominate the market.

2️⃣ Job Title Analysis

Count plots and pie charts revealed the Top 10 most common job roles.

Popular roles: Data Scientist, Machine Learning Engineer, Data Engineer.

3️⃣ Company Size Distribution

Compared small, medium, and large organizations.

Large companies dominate hiring but medium-sized firms showed balanced pay scales.

4️⃣ Work Mode Insights

Analyzed the ratio between Fully Remote, Partially Remote, and On-Site roles.

Remote work remains a significant contributor to job satisfaction and salary growth.

5️⃣ Salary Distribution

Visualized the overall salary spread using histograms and boxplots.

Identified salary outliers and top-paying job roles.

6️⃣ Salary vs Experience

Created bar charts showing average salary by experience level.

Directors and Experts earn the highest mean salary.

7️⃣ Salary vs Job Title

Used groupby and bar plots to identify Top 10 highest paying job titles.

Data Science Managers and Machine Learning Engineers topped the list.

8️⃣ Salary vs Company Location

Computed average salaries by country.

United States, Germany, and Canada reported the highest salary brackets.

9️⃣ Correlation Heatmap

Generated a correlation matrix between work_year, salary_in_usd, and remote_ratio.

Helps visualize numerical feature relationships.

Key Insights

Remote work roles often offer salaries comparable to or higher than on-site jobs.

Experience is the most significant factor impacting salary.

Large companies provide more opportunities but don’t always pay the most.

Data Science and ML roles continue to dominate top-paying positions globally.

Salary gaps exist between countries — U.S. and Western Europe remain leaders.


📈 Visualization Samples

Bar charts showing salary comparison by experience level

Pie charts showing job role distribution

Line plots showing salary trends by employment type

Example:
   [Pie charts showing job role distribution] (<img width="1299" height="736" alt="Screenshot 2025-11-11 210720" src="https://github.com/user-attachments/assets/7e6f8a16-db20-4244-bd05-4da3ace06b02" />)
   [Bar charts showing salary comparison by experience level] (<img width="1274" height="709" alt="Screenshot 2025-11-11 211025" src="https://github.com/user-attachments/assets/cb6bb0c6-be3d-4384-bfa1-bc348fcbe9cf" />)


