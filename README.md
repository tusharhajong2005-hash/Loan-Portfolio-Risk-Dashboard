# Loan Portfolio Risk Dashboard

Power BI dashboard analysing default risk across about 149,000 loans.

## Objective
To understand which borrower groups carry the highest default risk in a loan portfolio, the way a bank's credit risk team would.

## Dataset
Loan Default Dataset by yasserh on Kaggle (CC0 licence). 148,670 loan records and 34 columns. Status = 1 means the loan defaulted. Some category codes (such as p1 to p4 and type1 to type3) are not explained in the source, so they are used as given.

## Tools
- Power BI Desktop
- Power Query (data cleaning)
- DAX (measures and calculated columns)

## What I did
- Loaded and cleaned about 149,000 loan records in Power Query
- Wrote DAX measures: Total Loans, Total Amount, Defaults, Default Rate, Avg Interest
- Created a Credit Band column to group credit scores into four bands
- Built a 3-page dashboard with cards, column and donut charts, slicers, tooltips and a detail table
- Excluded records with blank age from the age analysis

## Key findings
1. Overall default rate is 24.64% across about 149,000 loans.
2. The North-East region has the highest default rate at 30.45% (1,235 loans), against 22.51% in the North (74,722 loans).
3. Borrowers over 74 default at 30.01% (7,175 loans).
4. Borrowers under 25 default at about 29% (1,337 loans).
5. Category p2 has a 33.08% default rate. Credit bands are spread at about 25% each.

Limitations
Some of the data fields are coded and not explained by the source.
Small groups (such as the North-East and the youngest and oldest borrowers) have far fewer loans, so their rates are less certain.
This shows patterns in the data, not proof of what causes defaults.

Files
Loan Portfolio Dashboard PDF: exported dashboard
Screenshots of each dashboard page
.pbix file: Power BI source file (to be added)

Next steps
Credit appraisal project
Company valuation project
