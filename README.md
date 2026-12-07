# Campaign Fundraising and Spending in 2026 Senate Races

## Research question

How did reported campaign fundraising and spending compare among 2026 U.S. Senate candidates in Iowa, Michigan, Ohio and Texas?

## Project overview

This project uses Federal Election Commission (FEC) data to compare campaign receipts and disbursements for Senate candidates in four selected states. These 
States particularly stick out in the 2026 Midterm Elections with historic results.

The dataset includes candidates with FEC financial records for the 2026 election cycle. It includes primary candidates as well as general election candidates, so it does not represent only the final November candidates in each state.

Ohio's 2026 Senate race was a special election to fill a vacant seat. The other states in this project held regularly scheduled Senate elections.

## Data

- **Source:** [FEC OpenFEC API](https://api.open.fec.gov/developers/)
- **Endpoint:** `/v1/candidates/totals/`
- **Election cycle:** 2026
- **Office:** U.S. Senate
- **States:** Iowa, Michigan, Ohio and Texas
- **Collected:** November 8, 2026
- **Records after cleaning:** 94
  - Iowa: 12
  - Michigan: 25
  - Ohio: 16
  - Texas: 41
- **Sample in the repository:** `data/sample/sample_clean.csv`, with three records per state

The FEC's `receipts` field reports money received by a campaign. `disbursements` reports campaign spending. These figures describe candidate campaigns and do not include all spending by outside groups, such as independent expenditures by Super PACs.

## Collection and cleaning

The data was collected using the Federal Election Commission (FEC) OpenFEC API for the 2026 election cycle. The collection notebook retrieves candidate financial information for Iowa, Michigan, Ohio and Texas.

The data was cleaned using Python and pandas by selecting relevant financial variables, converting monetary values into numeric formats, standardizing dates and removing duplicate candidate IDs.

The full cleaned dataset contains 94 candidate records and is available in `data/processed/fec_2026_senate_clean.csv`. A smaller sample containing three records per state is also available in `data/sample/sample_clean.csv`.

Additional independent expenditure data was collected using the FEC Schedule E endpoint to compare outside spending supporting and opposing selected candidates.

## Analysis

This project compares campaign fundraising and spending across four notable 2026 U.S. Senate races in Iowa, Michigan, Ohio and Texas.

The analysis focuses on the following questions:

- How do median campaign receipts and disbursements differ across the four states?
- How do these comparisons change when excluding candidates with zero reported financial activity?
- How does campaign spending compare between the highest spending Democratic and Republican candidates in each state?
- How does outside spending supporting and opposing these candidates compare with their own campaign finances?

Python, pandas and Matplotlib were used to analyze the data and create visualizations. Independent expenditure data was collected through the FEC Schedule E endpoint to provide additional context about outside spending.

## How to run this project

### Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- requests
- matplotlib
- FEC API key for collecting independent expenditure data

Install the required Python libraries by running:

    pip install pandas requests matplotlib jupyter

### Instructions

1. Clone or download this repository.
2. Open the repository folder in Jupyter Notebook or JupyterLab.
3. Open `Final Project Data Analysis.ipynb`.
4. Run the cells in order from top to bottom.
5. Enter an FEC API key when prompted to retrieve outside spending data.
6. Review the resulting tables and visualizations.

A free FEC API key can be obtained at https://api.open.fec.gov/developers/.

The cleaned candidate dataset is already included in the repository. Running the original collection notebook is optional.

### Repository contents

- `senate_clean_and_collect_2026-3.ipynb`  
  Collects and cleans candidate financial data from the FEC API.

- `Final Project Data Analysis.ipynb`  
  Analyzes campaign finances and generates visualizations.

- `data/processed/`  
  Contains the full cleaned candidate dataset.

- `data/sample/`  
  Contains a smaller sample of the cleaned dataset.

- `party_spending_by_state.png`  
  Compares the highest spending Democratic and Republican candidates in each state.

- `campaign_outside_comparison.png`  
  Compares campaign receipts, disbursements, outside support and outside opposition.

- `proposal.md`  
  Contains the revised project proposal.

- `report.md`  
  Contains the final written analysis.
  
## Methods

I analyzed 94 Senate candidate records using Python and pandas. I first checked the dataset for missing values, duplicate candidate IDs and the number of records per state.

I calculated median campaign receipts and disbursements for each state using all candidate records. I then repeated the analysis using only positive reported amounts to understand how zero values affected the results.

Next, I identified the highest spending Democratic and Republican candidate in each state. I used the FEC Schedule E endpoint to collect independent expenditure data associated with these eight candidates and grouped the expenditures by support and opposition.

Finally, I used Matplotlib to create two visualizations comparing campaign spending by party and campaign finances with outside spending.

## Key Findings

- Iowa had the highest median receipts ($963,981.89) and disbursements ($961,344.34) among candidates with positive reported amounts.
- Texas had the lowest median receipts ($12,961.43) and disbursements ($12,301.19) among candidates with positive reported amounts.
- The highest spending Democratic candidate spent more than the highest spending Republican candidate in all four states.
- James Talarico of Texas reported the highest individual campaign spending at approximately $136.43 million.
- Sherrod Brown of Ohio faced approximately $195.10 million in reported outside opposition spending in the retrieved records.

## Visualizations

### Campaign Spending by Party

![Campaign spending by state](party_spending_by_state.png)

This visualization compares the highest spending Democratic and Republican candidates in each state.

### Campaign and Outside Spending

![Campaign and outside money by candidate](campaign_outside_comparison.png)

This visualization compares campaign receipts, campaign disbursements, outside support and outside opposition for the eight selected candidates.

## Data dictionary

| Field | Meaning |
|---|---|
| `candidate_id` | FEC identifier for the candidate |
| `candidate_name` | Candidate name as listed by the FEC |
| `party_code` | FEC party abbreviation |
| `party_name` | Full party name reported by the FEC |
| `state` | State abbreviation for the Senate race |
| `office` | Federal office code; `S` means Senate |
| `receipts` | Total campaign receipts reported for the 2026 cycle |
| `disbursements` | Total campaign spending reported for the 2026 cycle |
| `cash_on_hand` | Campaign cash on hand at the end of the reported period |
| `debts_owed` | Debt reported as owed by the campaign committee |
| `coverage_start_date` | Start date of the financial reporting period |
| `coverage_end_date` | End date of the financial reporting period |
| `last_filing_date` | Date of the latest FEC filing shown |

## Limitations

- The dataset includes both primary and general election candidates, so the highest spending candidates do not necessarily represent the final candidates on the November ballot.
- Financial reporting periods differ across candidates, and the data may not reflect final election cycle totals.
- Candidates with zero reported receipts or disbursements affect median calculations.
- Outside spending includes both support and opposition throughout the election cycle, including primary elections.
- The independent expenditure API requests retrieved up to 100 records per candidate, meaning some outside spending totals may be incomplete.
- Ohio held a special election, making its circumstances different from the other three Senate races.
- This analysis focuses on four selected states and cannot be generalized to all U.S. Senate races.
- Campaign spending alone cannot establish whether financial resources caused a particular election outcome.

## Ethics and Responsible Data Collection

I collected data through the Federal Election Commission's official API without crawling individual webpages. My candidate collection code includes an identifying User-Agent and pauses between requests.

The complete raw API responses were excluded from this repository because they contain unnecessary personal information, including candidate addresses. My personal API key is also excluded.

The repository includes the cleaned dataset, a smaller sample, a data dictionary and collection code to support transparency and reproducibility.

The independent expenditure data is retrieved through live API requests, so results may change as additional financial reports become available.

## AI Disclosure

I used ChatGPT to assist with understanding the FEC API, troubleshooting Python code, organizing my analysis and drafting and revising project documentation.

## Data Sources

- [Federal Election Commission](https://www.fec.gov/)
- [OpenFEC API Documentation](https://api.open.fec.gov/developers/)
- [FEC Independent Expenditures](https://www.fec.gov/help-candidates-and-committees/making-independent-expenditures/)
