![Employee Attrition Analysis — Case Study](images/employee-attrition-banner.png)

# Employee Attrition Analysis

**Python · Exploratory Data Analysis · Logistic Regression**

**Employees who worked overtime left far more often in this dataset: 36.3%, compared with 6.2% of employees who did not work overtime.**

That difference caught my attention. I wanted to understand whether it was still there when I considered job satisfaction, monthly income and seniority.

I explored **1,470 fictional HR records** using Python. This is an educational project, not an analysis of real employees.

![Attrition by overtime status](images/overtime_attrition.png)

## The question

**Which factors are associated with employees leaving, and what should a business investigate further?**

## What I found

- **36.3%** of employees who worked overtime left (**173 of 476**).
- **6.2%** of employees who did not work overtime left (**62 of 994**).
- **235 of 1,470 employees (16.0%)** left overall.
- Overtime remained strongly associated with attrition after I accounted for job satisfaction, income and job level: **odds ratio 7.34 (95% confidence interval 5.26–10.26)**.
- Income was closely related to job level (correlation about **0.93**), so I was careful not to treat differences by income as proof that pay caused attrition.

![Adjusted overtime association](images/overtime_adjusted_odds.png)

The odds ratio refers to **odds**, not a 7.34-fold increase in probability. These findings show an association, **not proof that overtime causes employees to leave**.

## How I approached the analysis

I checked and explored the data, compared attrition across groups and used logistic regression to examine several variables together.

I compared six regression models to see whether the relationship changed as I introduced other variables. The overtime odds ratio ranged from approximately 5.3 to 8.6 across the models.

### Why logistic regression?

Attrition is a **Yes/No** outcome. I tried an ordinary least squares (OLS) model as a comparison and checked its predicted values. It produced **291 negative predictions**, which cannot represent probabilities. Logistic regression kept its predictions between 0 and 1, making it a better fit for this question.

## What this could mean for a business

If I saw a similar pattern in an actual workforce, my next step would be to look more closely at workload, staffing and scheduling. I would also want to understand whether employees doing overtime differ from others in ways the dataset doesn't capture.

The analysis points to questions worth investigating. It doesn't establish that reducing overtime would, by itself, reduce employee turnover.

## Explore my work

- [Python notebook complete analysis](employee_attrition_analysis.ipynb)
- [Overtime comparison chart](images/overtime_attrition.png)
- [Adjusted odds ratio chart](images/overtime_adjusted_odds.png)
- [Python dependencies](requirements.txt)

The notebook loads a [fictional teaching dataset hosted by the lecturer](https://github.com/stevenolanecon/7002LBSAI/blob/main/data/hr_attrition.csv). I haven't included a copy of the data in this repository. To reproduce the analysis, install the dependencies and run the notebook from the first cell.

## Limitations

The data are fictional and observational. Overtime is recorded only as Yes/No, not hours worked. Unmeasured differences, such as workload or management practices, could affect the results. Some groups are small, so estimates should be interpreted carefully.

## About this project

I carried out this analysis for my **Research Methods in Analytics** module at **Liverpool John Moores University**. I explored the data, chose the variables, tested alternative models and interpreted the findings.

I presented my work to **Stephen Nolan**, my Research Methods lecturer, and answered his questions about why I chose logistic regression. Explaining the comparison with OLS was one of the ways I defended my modelling approach.

The project helped me practise not just finding patterns, but explaining why I used a method and what its results can and cannot tell us.

---

**Otito Emekekwue** · MSc Business Analytics and Artificial Intelligence
