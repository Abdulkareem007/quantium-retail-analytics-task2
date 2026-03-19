# Quantium Retail Analytics — Task 2

## Project Overview
Evaluation of a new chip category store layout trialled in stores 77, 86 and 88 
between February and April 2019.

## Objective
Identify matched control stores for each trial store and measure whether 
the new layout had a significant impact on sales performance.

## Methodology
- Built monthly metrics: total sales, customer count, transactions per customer
- Selected control stores using Pearson correlation and normalised magnitude scoring
- Measured sales lift during trial period against scaled control benchmarks
- Ran statistical significance tests (t-test)

## Key Findings
| Store | Control | Sales Lift | Verdict |
|-------|---------|------------|---------|
| 77    | 17      | +3.9%      | Monitor |
| 86    | 138     | +14.6%     | Recommend Rollout |
| 88    | 178     | -4.8%      | Do Not Roll Out |

## Tools Used
- Python (pandas, numpy, scipy, matplotlib, reportlab)
- Jupyter Notebook

## Files
- `notebook/analysis.ipynb` — full analysis notebook
- `notebook/Quantium_Task2_Report.pdf` — final report
- `data/QVI_data.csv` — transaction dataset
