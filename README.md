# People Analytics Capstone: Pay, Attrition, and the Labor Market

A data analysis project that looks at whether employees who are paid below their peers leave at higher rates, and then compares those results against current U.S. labor market trends.

## The Question

> Is employee attrition concentrated among employees paid below their peers? Given how U.S. job openings, hires, and quits have changed since 2019, which roles should HR prioritize for a pay review to retain the most people at the lowest cost?

**Supporting Questions**

1. How does each employee's monthly income compare to peers in the same job role and level, and how large are the gaps?
2. Do employees paid below their peer median leave at a higher rate than those paid at or above it, and does that hold across overtime, years since last promotion, and job satisfaction?
3. How have job openings, hires, quits, and total separations changed since 2019 across industries in the U.S. Bureau of Labor Statistics JOLTS data, and how does the attrition rate in the IBM data compare with current national rates?

## Data

| Dataset                                           | Contents                                                                                                                                                     | Source                                                                                   |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| IBM HR Analytics Employee Attrition & Performance | A fictional employee dataset: 1,470 employees and 35 columns covering pay, job role and level, overtime, satisfaction, tenure, and whether the employee left | Kaggle: https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset |
| JOLTS (Job Openings and Labor Turnover Survey)    | Monthly U.S. job openings, hires, quits, layoffs, and separations by industry, from December 2000 to the present                                             | U.S. Bureau of Labor Statistics: https://download.bls.gov/pub/time.series/jt             |

**JOLTS files used:** `jt.data.1.AllItems`, `jt.series`, `jt.industry`, `jt.dataelement`, `jt.seasonal`, and `jt.period`. These were downloaded in December 2026.

**The data files are not included in this repository.** To reproduce the analysis, download the files from the public sources above.

## Approach

1. **Clean the IBM Data:** check for missing values, duplicates, and impossible values, then remove columns that carry no information or fall outside the project question.
2. **Compare Pay with Peers:** compare each employee's monthly income with the median pay of employees in the same job role and level, then compare attrition for employees paid below their peers with everyone else.
3. **Prepare the JOLTS Data:** decode the BLS series codes with the lookup files and narrow to national, industry-level data from 2019 onward.
4. **Analyze Labor Market Trends:** examine how openings, hires, quits, and separations have changed, and compare national separation rates with attrition in the IBM data.
5. **Export the Tables:** save the final cleaned and analyzed tables as CSV files for the dashboard (kept out of the repository with the other data files).
6. **Build a Dashboard and Presentation:** present the findings in a Power BI dashboard with a short introductory presentation.

## Tools

- Python (pandas) in Jupyter Notebook for Cleaning/Analysis
- PowerPoint for the Introduction
- Power BI for the Dashboard

## Repository Contents

| File                         | Description                                                                        |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| `HR_Data_Analysis.ipynb`     | The analysis notebook: data cleaning, analysis, and table exports for Power BI     |
| `docs/Capstone_Proposal.pdf` | The approved capstone proposal: question, data sources, deliverables, and schedule |

Dashboard and Presentation files will be added once they are completed.

## Project Status

- [x] Data Question Defined
- [x] Data Downloaded
- [x] IBM Data Cleaned
- [x] Peer Pay Comparison and Attrition Analysis
- [x] JOLTS Data Preparation
- [x] JOLTS Trend Analysis
- [x] Tables Exported for Power BI
- [ ] Power BI Dashboard
- [ ] PowerPoint Presentation

## Key Findings

**IBM Pay and Attrition**

- Overall attrition in the IBM data is 16.1% (237 of 1,470 employees).
- Employees paid more than 10% below their peer median left at 20.5%, compared with 13.9% for those within 10% of the median and 14.8% for those more than 10% above.
- The pattern is strongest for underpaid employees who work overtime, 40.0% of whom left (46 of 115), and for underpaid employees with low job satisfaction (26.9%, compared with 16.1% for underpaid employees with high satisfaction).
- Years since last promotion shows a mixed pattern. Employees promoted within the last 2 years who are still paid more than 10% below their peers left at 22.8%, the highest rate of any group.
- Research Scientists and Laboratory Technicians have the most estimated extra leavers among underpaid employees (about 7.7 each), followed by Sales Representatives (about 4.8, from a small group of 23). Underpaid Sales Executives left less often than other Sales Executives, so the data does not support prioritizing them.

**U.S. Labor Market (JOLTS)**

- The monthly quit rate for total private employment rose from 2.6 (2019) to 3.1 (2022), then fell to 2.2 by 2025. Layoffs spiked in 2020 (2.7), pushing total separations to their 2019–2025 high of 5.2.
- By 2025, openings, hires, quits, and total separations were all below their 2019 levels.
- Leisure and hospitality has the highest quit rate in every year, and government (federal and state and local) has the lowest.
- The IBM attrition rate (16.1%) is lower than every national estimate (quits about 26–37%, total separations about 43–62%), but the IBM data is fictional and the national figures are approximations, so the comparison is context only.

## How to Run

1. Download the data files from the sources listed above.
2. Place them in a folder named `data`, located two folders above the notebook (the notebook reads files from `../../data/`). Save the IBM file as `IBM_HR_Data.csv`. The notebook also saves its cleaned and exported tables to this folder. Adjust the paths in the notebook if your folders are arranged differently.
3. Install Python 3, Jupyter, and pandas.
4. Open `HR_Data_Analysis.ipynb` and run the cells from top to bottom.

## Limitations

- The IBM dataset is fictional, so the findings illustrate an analytical approach and do not describe a real workforce.
- The IBM `Attrition` column records whether an employee left but does not say whether the exit was voluntary or involuntary. JOLTS reports quits and layoffs separately, so the comparison is made against total separations, with quits as the voluntary portion.
- JOLTS has no occupation breakdown, and its state and regional data are available only for total nonfarm employment. The BLS data therefore serves as an industry-level benchmark and is not joined to individual IBM job roles.
- The BLS annual figures are average monthly rates. Multiplying them by 12 gives a rough annual equivalent, not an official annual rate, so the comparison with IBM attrition is illustrative.
- BLS did not publish 54 values from August to October 2025 because of the 2025 lapse in appropriations. These are left blank, not set to zero.
- The annual JOLTS comparison covers 2019–2025. Monthly data runs through October 2026, and the latest month is preliminary.
- Pay gaps are measured within groups of at least 10 employees (same job role and level), so 26 employees in smaller groups are left out of the peer comparison. The results show associations, not proof that pay caused anyone to leave.

## Author

Ty Hawkersmith | https://www.linkedin.com/in/tyhawkersmith

