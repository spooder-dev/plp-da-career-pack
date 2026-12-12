# Data Analytics Interview Preparation

## Technical Questions

---

## 1. Explain a LEFT JOIN in SQL.

A LEFT JOIN combines data from two tables while keeping all records from the table on the left side of the join, even if there is no matching record in the right table.

For example, if I have a counties table and a hospital statistics table, I can use a LEFT JOIN to keep all counties and include their healthcare statistics where available.

Example:

```sql
SELECT *
FROM counties c
LEFT JOIN hospital_statistics h
ON c.county_id = h.county_id;
```

This is useful when I want to identify missing relationships or ensure that records from the main table are not excluded.

---

## 2. How do you handle missing data?

I first investigate the missing values before deciding how to handle them.

My process is:

1. Identify which columns contain missing values.
2. Understand why the values are missing.
3. Determine whether removing, replacing, or keeping the missing values is appropriate.

For numerical data, I may use methods such as mean or median replacement depending on the situation. For categorical data, I may use the most common category or create an "Unknown" category.

In my healthcare analytics project, I performed a data quality audit before cleaning to understand the condition of the dataset.

---

## 3. What is the difference between mean and median?

The mean is the average value calculated by adding all values and dividing by the number of observations.

The median is the middle value when data points are arranged in order.

The mean is affected by extreme values, while the median is more resistant to outliers.

For example, when analysing income data where a few individuals earn significantly more than others, the median may provide a more accurate representation of the typical value.

---

## 4. What does a p-value mean?

A p-value helps determine whether there is enough statistical evidence to reject the null hypothesis.

A smaller p-value suggests that the observed relationship is unlikely to have happened by chance.

For example, in my healthcare analytics project, I used Pearson correlation to test whether there was a relationship between healthcare staffing levels and patient waiting times.

If the p-value is below a chosen significance level, commonly 0.05, we reject the null hypothesis and conclude that there is statistical evidence of a relationship.

---

## 5. How would you investigate a sudden drop in sales?

I would approach it systematically:

### Step 1: Validate the data
I would confirm that the drop is real and not caused by missing data, incorrect calculations, or data pipeline issues.

### Step 2: Identify when and where the decline happened
I would analyse trends over time and compare performance across products, locations, or customer segments.

### Step 3: Investigate possible causes
I would look at factors such as pricing changes, customer behaviour, marketing campaigns, product availability, or technical issues.

### Step 4: Communicate findings
I would present the insights using visualisations and recommend possible actions based on the evidence.

---

# Behavioural Questions (STAR Method)

---

# 1. Tell me about a challenging project you worked on.

## Situation

During my PLP Data Analytics capstone, I worked on a healthcare resource allocation project that required building an end-to-end analytics workflow.

## Task

My responsibility was to prepare the data, analyse healthcare indicators, and create insights that could support resource allocation decisions.

## Action

I cleaned and validated the dataset using Python, created reusable cleaning functions, analysed the data using SQL, built a Healthcare Pressure Index, and created visualisations to communicate findings.

I also performed statistical testing using Pearson correlation to investigate relationships between healthcare variables.

## Result

I successfully created a complete analytics pipeline from raw data preparation to stakeholder-focused insights. The project strengthened my skills in Python, SQL, data cleaning, and communicating analytical findings.

---

# 2. Tell me about a time you learned a new skill quickly.

## Situation

During my software quality assurance role, I needed to work with testing tools and understand different parts of the software development process.

## Task

I needed to quickly learn how to test applications effectively and communicate issues clearly with developers.

## Action

I studied the tools, practised writing test scenarios, learned API testing using Postman, explored automated testing using Playwright, and improved my understanding of requirements and acceptance criteria.

## Result

I became more confident in identifying issues, validating software behaviour, and collaborating with developers. The experience also strengthened my ability to learn new technical tools independently.
