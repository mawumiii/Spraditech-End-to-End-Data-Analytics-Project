# Spraditech-End-to-End-Data-Analytics-Project
End-to-end data analytics project using Python, Excel and Power BI.


# SPRADITECH END-TO-END DATA ANALYTICS PROJECT

## Project Overview

This project focuses on analysing Spraditech's business data to evaluate its marketing performance, student acquisition, sales conversion, revenue collection and course performance.

The project involved working with four interconnected datasets: Enquiries, Students, Courses and Enrollments.

Using Python, Excel and Power BI, I carried out data cleaning, data transformation, exploratory data analysis, KPI development and dashboard visualisation. The analysis was used to identify business performance patterns, highlight areas requiring improvement and provide actionable recommendations to support better decision-making.

## Project Objectives

- Improve the quality and reliability of the available datasets.
- Identify and resolve missing, duplicate and inconsistent records.
- Understand monthly enquiry trends and marketing performance.
- Evaluate enquiry-to-student conversion rates.
- Assess sales representatives' performance.
- Analyse revenue collection and outstanding payments.
- Evaluate course enrolment, attendance and completion.
- Develop an interactive business performance dashboard.
- Provide recommendations based on the findings.

## Tools and Technologies

| Tool             | Purpose                                 |
| ---------------- | --------------------------------------- |
| Python           | Data cleaning and analysis              |
| Pandas           | Data manipulation and transformation    |
| NumPy            | Numerical operations                    |
| Jupyter Notebook | Python development                      |
| Microsoft Excel  | Data inspection and reporting           |
| Power BI         | Dashboard development and visualisation |
| DAX              | KPI calculations and measures           |

## Dataset Description

Four datasets were used for the project:

**1. Enquiries**

Contains prospective student information, enquiry dates, lead sources, courses of interest, assigned sales representatives and follow-up activities.

**2. Students**

Contains student information, education levels, employment status, dates of birth and registration details.

**3. Courses**

Contains course information, course IDs and course fees.

**4. Enrollments**

Contains student enrolment information, payment details, discounts, attendance, assessment scores and course completion status.

The datasets were connected using common identifiers to support integrated business analysis.

## Part 1: Data Cleaning and Preparation

Python and Pandas were used to identify and resolve data quality issues across the four datasets.

### Cleaning Activities Performed

- Removed blank rows and duplicate records.
- Standardised column names and naming conventions.
- Trimmed unnecessary spaces and corrected text casing.
- Standardised email addresses and phone number formats.
- Converted date columns into consistent date formats.
- Standardised gender, employment, payment and completion categories.
- Corrected inconsistent Course ID formats across datasets.
- Converted fee and payment columns into numerical formats.
- Handled missing and invalid values.
- Identified invalid email addresses.
- Reviewed invalid dates, payment amounts and assessment scores.
- Created additional analytical columns such as Age, AgeGroup, EnquiryMonth, EnquiryYear and Outstanding Balance.
- Documented the cleaning activities and decisions in a data cleaning log.

### Data Quality Results

The cleaning process identified and addressed several data quality issues:

| Issue                               | Records affected or removed |
| ----------------------------------- | --------------------------: |
| Blank rows in each dataset          |                           3 |
| Repeated EnquiryID records          |                          22 |
| Repeated StudentID records          |                          10 |
| Repeated EnrollmentID records       |                          12 |
| Invalid email addresses flagged     |                          24 |
| Invalid or missing phone numbers    |                          28 |
| Invalid or missing follow-up counts |                          10 |
| Impossible dates of birth           |                           9 |
| Invalid enrollment dates            |                           4 |
| Invalid payment records             |                           5 |
| Invalid assessment scores           |                           5 |

Additional standardisation was performed across the datasets to improve consistency and ensure that related records could be analysed together.

## Part 2: Exploratory Data Analysis and Business Analysis

After cleaning and preparing the datasets, I analysed the information to understand Spraditech's business performance.

### A. Marketing and Enquiry Analysis

The analysis focused on:

- Total enquiries received.
- Monthly enquiry trends.
- Enquiries by lead source.
- Enquiries by course of interest.
- Enquiry distribution by state.
- Comparison of enquiry performance across periods.

### B. Student Conversion and Sales Analysis

The following areas were investigated:

- Overall enquiry-to-student conversion rate.
- Conversion rate by lead source.
- Sales representative conversion performance.
- Relationship between follow-up activities and conversion.
- Average time between enquiry and student registration.
- Number of pending enquiries in the sales pipeline.

### C. Revenue and Financial Analysis

The financial analysis covered:

- Total expected revenue.
- Total revenue collected.
- Outstanding payment balances.
- Revenue collection rate.
- Revenue generated by courses.
- Discounts granted.
- Monthly revenue trends.

### D. Student and Course Performance Analysis

This section examined:

- Total course enrolments.
- Course completion rates.
- Student attendance.
- Final assessment scores.
- Certification eligibility.
- Course performance.

## Part 3: Key Performance Indicators

The following KPIs were calculated to measure business performance:

- Total Enquiries
- Enquiry-to-Student Conversion Rate
- Total Enrollments
- Expected Revenue
- Revenue Collected
- Outstanding Balance
- Revenue Collection Rate
- Course Completion Rate
- Average Attendance Rate
- Certification Rate

## Part 4: Key Findings

Based on the cleaned datasets and business analysis, the following overall performance figures were identified:

| KPI                       |     Result |
| ------------------------- | ---------: |
| Total Enquiries           |        650 |
| Conversion Rate           |     37.54% |
| Total Enrollments         |        286 |
| Revenue Collected         | 50,000,000 |
| Known Outstanding Balance | 13,000,000 |
| Revenue Collection Rate   |     79.36% |
| Course Completion Rate    |     80.47% |

These results provide an overview of Spraditech's enquiry generation, student conversion, revenue collection and course completion performance.

Further analysis of individual marketing channels, sales representatives and courses helps identify specific areas of strength and improvement.

## Part 5: Business Insights and Recommendations

Based on the analysis, the following recommendations were developed.

### 1. Marketing Performance

**Recommendation:**

- Invest more in marketing channels that generate high-quality enquiries and stronger conversion rates.
- Review underperforming marketing channels and improve their campaign strategies.
- Monitor monthly enquiry trends to identify periods of low performance.
- Develop targeted campaigns for courses with lower enquiry levels.

### 2. Student Conversion and Sales Performance

**Recommendation:**

- Establish a consistent follow-up process for prospective students.
- Monitor pending enquiries to reduce the number of lost leads.
- Identify effective sales practices among high-performing representatives and share them with the team.
- Provide additional training to representatives with lower conversion rates.
- Track conversion performance regularly.

### 3. Revenue Collection

**Recommendation:**

- Introduce structured payment reminders for students with outstanding balances.
- Monitor outstanding payments regularly.
- Review discount policies to ensure they support enrolment without unnecessarily reducing revenue.
- Track monthly revenue collection against expected revenue.

### 4. Student and Course Performance

**Recommendation:**

- Monitor student attendance to identify students at risk of dropping out.
- Provide additional academic support to students with low attendance or assessment scores.
- Review courses with lower completion rates.
- Collect student feedback to identify opportunities to improve course delivery.

## Part 6: Dashboard Development

Power BI was used to develop a business performance dashboard that presents key metrics and findings in a visual and accessible format.

The dashboard covers:

- Marketing and enquiry performance.
- Monthly enquiry trends.
- Lead source performance.
- Student conversion.
- Sales representative performance.
- Revenue and payment performance.
- Course enrolment and completion.

The dashboard supports performance monitoring and helps management identify areas that require attention.

## Conclusion

This project provided practical experience in applying data analytics to a business scenario.

By combining Python, Excel and Power BI, I transformed messy datasets into structured information, analysed business performance, developed key performance indicators and provided recommendations based on the findings.

The project demonstrates how data analytics can support informed decisions, improve operational performance and identify opportunities for business growth.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Data Transformation
- Exploratory Data Analysis
- Data Validation
- Python Programming
- Business Analysis
- KPI Development
- Power BI Dashboard Development
- DAX Measures
- Data Visualisation
- Business Insights and Recommendations
- Analytical Thinking and Problem Solving

