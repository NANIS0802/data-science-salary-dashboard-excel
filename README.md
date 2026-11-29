# 📊 Data Science Job Market & Salary Analysis (Excel Dashboard)

<img width="1616" height="774" alt="Dashboard" src="https://github.com/user-attachments/assets/4d62a7d3-7656-44c6-a249-aca4c1b004ff" />

## 📌 Overview
An interactive Excel dashboard built on **12,500+ data-related job postings** to compare salaries, job roles, employment types and hiring platforms. It helps job seekers and recruiters make data-driven decisions.

**Data:** [Data Jobs dataset by Luke Barousse](https://huggingface.co/datasets/lukebarousse/data_jobs) · **Tool:** Microsoft Excel

<details>
  <summary>👀 View raw dataset sample</summary>
  <br>
  <img src="assets/raw_data_sample.png" alt="Raw Data Sample" width="100%">
</details>

## 🎯 Business Questions
1. How do median salaries compare across data roles?
2. How does employment type (Full-time, Contractor, Part-time, Internship) affect pay?
3. Which countries and job platforms dominate data job postings?

## 🛠️ What I Did
* **Data cleaning:** handled missing values, standardized platform names and job titles, formatted `job_posted_date`, and converted the raw data into an Excel Table.
* **Analysis:** used `MEDIAN`, `COUNTIFS` and `XLOOKUP` to calculate KPIs, with drop-down lists (Data Validation) to filter them.
* **Visualization:** built bar charts, a filled map and KPI cards that update automatically with the filters.

## 🔍 Key Insights (Data Analyst | United States | Full-time)
* **Median salary:** **$90,000**, based on postings with disclosed salary.
* **Role gap:** Senior Data Scientists and Software/Data Engineers earn the most (about $130k–$150k+), while Data Analysts and Business Analysts sit around $90k.
* **Employment type:** Full-time roles have the highest median pay, ahead of Contractor, Part-time and Internship.
* **Top platform:** **Snagajob** has the most postings in this segment, out of **1,730** matching listings.

## 🚀 How to Use
1. Download `Data_Science_Salary_Dashboard.xlsx`.
2. Open it in Microsoft Excel and go to the **Final** sheet.
3. Use the yellow drop-downs (**Job Title**, **Country**, **Type**) to filter all charts and KPI cards.
