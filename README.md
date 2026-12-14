# Credit-risk-and-loan-performance-analysis Using MySQL

## Project Overview
This project involved conducting an exploratory credit risk analysis of borrower profiles and loan application data using MySQL to evaluate loan portfolio performance and identify factors associated with loan defaults.

The analysis focused on understanding how borrower financial characteristics, creditworthiness, employment backgrounds, and loan attributes influence repayment performance. Particular attention was given to credit scores, debt-to-income (DTI) ratios, loan purposes, loan amounts, employment status, and employment tenure.

Using SQL-based data aggregation, segmentation, conditional logic, and relational joins, I evaluated default rates across different borrower and loan categories to identify patterns and potential credit risk indicators.

The overall objective was to transform raw lending data into meaningful business insights that could support credit risk assessment, borrower segmentation, lending policy optimization, and improved loan portfolio management.

## Defining the business problem
Lending institutions operate in an environment where extending credit involves balancing loan growth with the risk of borrower default. Inadequate assessment of borrower repayment capacity can expose financial institutions to increased credit losses, higher delinquency levels, and deterioration in loan portfolio quality.

Although lenders collect extensive borrower and loan information, including credit scores, annual income, existing debt obligations, employment history, debt-to-income ratios, and loan characteristics, these data points must be analyzed collectively to understand their relationship with repayment outcomes.

The business challenge was to establish which borrower characteristics and loan attributes were associated with higher default rates, identify potentially vulnerable borrower segments, and understand how credit risk varied across the loan portfolio.

## Project objective
To evaluate loan portfolio performance and identify key borrower and loan-related factors associated with loan defaults using SQL-driven analysis, generating actionable insights to support credit risk management and informed lending decisions.

## Tools used 
The analysis was conducted using MySQL, following a structured approach to examine borrower characteristics, loan application attributes, and default outcomes.
# Data Analysis
### Overall Loan Portfolio Assessment
#### 1. What is the default rate?
<img width="456" height="116" alt="image" src="https://github.com/user-attachments/assets/d79f970d-f411-4399-baa5-e37f0b58b415" />
<img width="296" height="44" alt="image" src="https://github.com/user-attachments/assets/5dc1140d-83e5-42e9-aa4e-ef33f255af22" />
The Institution received **601 loan applications, of which 146 resulted in defaults, representing a default rate of 24.29%**. This means approximately 1 in every 4 loans defaulted, indicating significant credit risk and a need to strengthen borrower assessment and loan approval processes.
#### 2. How does it break down by credit score Range?
<img width="481" height="338" alt="image" src="https://github.com/user-attachments/assets/dded55bf-9675-4dd6-9bbe-495583c83e57" />
<img width="420" height="117" alt="image" src="https://github.com/user-attachments/assets/c9bfd0c2-b117-458c-9812-739cb2c29d62" />
The 520–599 credit score category has the highest default rate at 49.14%, while borrowers scoring 750+ have the lowest rate at 11.69%. This suggests that lower credit scores are associated with higher default risk, meaning the institution should apply stricter credit assessments to lower-scoring applicants while recognizing that higher credit scores do not eliminate default risk.
### Loan Characteristics Analysis
#### 3.  Is there a relationship between between borrower's Debt-to-income and likelihood of defaulting?
<img width="488" height="298" alt="image" src="https://github.com/user-attachments/assets/339baa1e-f699-45a4-acd5-ed1db2c01299" />
<img width="388" height="117" alt="image" src="https://github.com/user-attachments/assets/d8765766-ba0f-492b-a44a-9a124b0d3037" />
borrowers with DTI ratios of 50% and above have the highest default rate (31.73%), followed by those in the 40–49% category (25.93%), although the relationship is not consistently increasing across all categories. This suggests that borrowers with higher debt obligations relative to income may pose greater credit risk, meaning the institution should strengthen affordability assessments and closely monitor high-DTI borrowers.


