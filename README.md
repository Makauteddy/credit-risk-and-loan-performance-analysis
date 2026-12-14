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

###  Loan Characteristics Analysis
#### 4. Which loan puposes has the highest default_rate?
<img width="444" height="176" alt="image" src="https://github.com/user-attachments/assets/bcd30755-3892-499d-a56b-fe974e2cebd8" />

<img width="386" height="168" alt="image" src="https://github.com/user-attachments/assets/c323ae30-6407-4e84-98bd-330823c43972" />

Wedding loans recorded the highest default rate at 32.14% (18 defaults out of 56 applications), followed by Home Improvement loans at 28.57% and Auto Loans at 27.12%. This indicates that wedding-related loans have the highest observed default risk among the loan categories analyzed, suggesting that the bank should review affordability assessments, borrower repayment capacity, and underwriting criteria for this loan segment to minimize potential credit losses.

#### 5. Does the Average loan amount differ significantly between defaulted and non-defaulted?
<img width="432" height="171" alt="image" src="https://github.com/user-attachments/assets/3f44389c-ca53-49a1-8697-82b4e6282bc8" />

<img width="415" height="65" alt="image" src="https://github.com/user-attachments/assets/40acd902-3020-404d-8d68-7f952d975468" />

Defaulted loans had a slightly higher average loan amount of 22,571, compared to 22,013 for non-defaulted loans, a difference of approximately 558. This suggests that loan size alone may not be a strong indicator of default risk;

### Employment and Borrower Stability Analysis
#### 6. How does employment status affect default risk?
<img width="452" height="188" alt="image" src="https://github.com/user-attachments/assets/79486fe4-3fe6-4781-8949-a6de720367b4" />

<img width="414" height="117" alt="image" src="https://github.com/user-attachments/assets/8a217be2-0396-4035-a717-ecc2d6d71ca8" />

Part-time employees have the highest default rate at **27.69%**, followed by self-employed borrowers at 24.76%, while contract employees have the lowest rate at 22.73%. This suggests that employment status may be associated with repayment risk, with part-time and self-employed borrowers exhibiting higher default rates, indicating that the bank should pay closer attention to income stability and repayment capacity when assessing these applicants.

#### 7. How does years_employed  affect default risk? 
<img width="512" height="296" alt="image" src="https://github.com/user-attachments/assets/5875a4c1-5fe0-4366-b2f3-03ad1da10ff2" />

<img width="485" height="303" alt="image" src="https://github.com/user-attachments/assets/7e0f804a-9f3c-496a-8607-8fbeaae5219b" />

The analysis segments borrowers by years of employment (less than 2, 2–5, 5–10, and 10+ years) and calculates the default rate for each group to assess the relationship between employment tenure and loan repayment performance. For the actual business interpretation, please share the query results table so I can identify which employment-tenure category has the highest default risk and explain what this means for the bank.

## Summary
1.Out of 601 loan applications, 146 resulted in defaults, representing a default rate of 24.29%, indicating significant credit risk within the loan portfolio.

2. Borrowers with credit scores of 520–599 recorded the highest default rate of 49.14%, while those scoring 750+ recorded the lowest at 11.69%.

3. Borrowers with DTI ratios of 50% and above had the highest default rate of 31.73%, suggesting that higher existing debt obligations may affect repayment capacity.

4.  Wedding loans recorded the highest default rate at 32.14%, followed by Home Improvement loans at 28.57%, highlighting differences in default risk across loan categories.

5.  Defaulted loans had a slightly higher average loan amount (22,571) than non-defaulted loans (22,013), suggesting that loan size alone may not explain default risk.

6. Part-time employees recorded the highest default rate at 27.69%, followed by self-employed borrowers at 24.76%, indicating potential differences in repayment risk across employment categories.

## Recommendations
1. Strengthen Credit Score Assessment: Introduce more robust creditworthiness assessments for borrowers with lower credit scores, particularly the 520–599 category, which recorded the highest default rate of 49.14%.

2. Improve Affordability Assessments: Strengthen debt-to-income (DTI) evaluations, particularly for borrowers with DTI ratios of 40% and above, to ensure loan repayments remain manageable relative to existing financial obligations.

3. Review High-Risk Loan Categories: Investigate the factors contributing to higher default rates in wedding and home improvement loans and consider strengthening affordability checks for these loan products.

4. Evaluate Employment and Income Stability: Incorporate income consistency and employment stability into borrower assessments, particularly for part-time and self-employed applicants.

5. Enhance Borrower Risk Segmentation: Develop borrower risk categories using multiple indicators, including credit scores, DTI ratios, employment characteristics, and loan purpose, rather than relying on individual metrics.

6. Strengthen Loan Portfolio Monitoring: Establish regular monitoring of default rates across borrower segments and loan categories to identify emerging risks and enable timely intervention.

7. Review Lending and Underwriting Criteria: Use historical default patterns to evaluate existing loan approval requirements and identify opportunities to improve credit risk assessment without unnecessarily restricting credit access.

8. Adopt Data-Driven Credit Risk Management: Leverage SQL analysis and business intelligence dashboards to track default trends, monitor portfolio performance, and support evidence-based lending decisions.







