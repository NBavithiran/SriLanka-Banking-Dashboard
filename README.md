# Sri Lanka Banking Sector Performance Dashboard (2021–2025)

A Power BI dashboard comparing the profitability, efficiency, asset quality and capital strength of Sri Lanka's top five listed private commercial banks through the 2022 economic crisis and the recovery that followed.

## Banks covered
| Bank | CSE ticker |
|---|---|
| Commercial Bank of Ceylon PLC | COMB.N0000 |
| Hatton National Bank PLC | HNB.N0000 |
| Sampath Bank PLC | SAMP.N0000 |
| Seylan Bank PLC | SEYB.N0000 |
| National Development Bank PLC | NDB.N0000 |

## Business questions
1. How did the banks' profits change through the crisis (2022) and recovery (2024–2025)?
2. Which bank is the most profitable (ROE) and the most efficient (cost to income)?
3. How did asset quality (Stage 3 loans) and capital strength (CAR) change?
4. How has each bank grown in size (assets, loans, deposits)?

## Data
- **Source:** each bank's 2025 Annual Report ("Ten Years at a Glance" / "Decade at a Glance", Financial Highlights and income statements), published on the Colombo Stock Exchange and the banks' websites.
- **Coverage:** 5 banks × 5 years (2021–2025) = 25 rows, Bank-level figures in LKR Mn.
- **Collection:** figures were entered manually from the PDF reports into Excel. The dataset is [`SL_Banks_Data.xlsx`](SL_Banks_Data.xlsx). Estimates, Group-level figures and comparability issues are described in the Limitations section below.

## Dashboard pages (screenshots)
| Overview | Bank Comparison |
|---|---|
| ![Overview](01_overview.png) | ![Bank Comparison](02_comparison.png) |
| **Efficiency & Quality** | **Growth** |
| ![Efficiency & Quality](03_efficiency.png) | ![Growth](04_growth.png) |

📄 **View without Power BI:** [SL_banking_dashboard.pdf](SL_banking_dashboard.pdf)

## Data model
- `BankData` – fact table (one row per bank per year)
- `Banks` – dimension table (bank name, full name, size group, ticker)
- Relationship: `Banks[Bank]` 1 → * `BankData[Bank]`


## Key DAX measures
All measures are in [`measures.dax`](measures.dax). Examples:

```DAX
PAT LY =
VAR CurrentYear = MAX ( BankData[Year] )
RETURN CALCULATE ( [Total PAT], BankData[Year] = CurrentYear - 1 )

PAT Growth % = DIVIDE ( [Total PAT] - [PAT LY], [PAT LY] )

Asset Market Share % =
DIVIDE ( [Total Assets], CALCULATE ( [Total Assets], REMOVEFILTERS ( Banks[Bank] ) ) )
```

## Dashboard pages
1. **Overview** – KPI cards, sector profit trend, profit by bank
2. **Bank Comparison** – total assets, ROE, market share (donut) and a profit matrix by bank and year
3. **Efficiency & Quality** – cost to income, loans to deposits, Stage 3 trend, CAR vs the 12.5% regulatory minimum
4. **Growth** – loans and deposits trends, profit growth by bank, ROE vs cost-to-income scatter

Features: synced Bank and Year slicers across all pages (single-select year), consistent bank colours, edited visual interactions, and conditional formatting.

## Key insights
- **Crisis and recovery:** combined profit after tax of the five banks fell from Rs 64 Bn (2021) to Rs 58 Bn (2022) during the economic crisis, then rose to Rs 157 Bn in 2025, about 2.4 times the 2021 level.
- **Size and profitability:** Commercial Bank is the largest bank (Rs 3.26 trillion in assets, 34% of the group) and had the highest ROE in 2025 (19.5%), followed by HNB (18.1%).
- **Asset quality:** Stage 3 (impaired loan) ratios peaked in 2022–2023 and fell sharply by 2025.
- **Efficiency and capital:** HNB was the most cost-efficient bank in 2025 (cost to income 37.8%), and every bank stayed well above the 12.5% minimum total capital ratio (lowest: NDB at 15.9%).
- **Growth:** NDB (+22%) and Seylan (+20%) had the fastest profit growth in 2025, while total loans of the five banks grew about 33%, the fastest in five years.

## Limitations
- In 2024, HNB, Commercial Bank and NDB were affected by one-off gains and losses from the Sri Lanka International Sovereign Bond (SLISB) restructuring.
- Commercial Bank reports cost to income *including* taxes on financial services; the other banks report it without.
- Some NDB figures for 2021–2023 are Group-level or back-calculated, because NDB's ten-year summary is Group only.
- CAR, Stage 3 and NIM are not available for every bank in every year.

## Repository files
```
├── README.md                    project description
├── SL_banking_dashboard.pbix    Power BI dashboard
├── SL_banking_dashboard.pdf     PDF of all 4 pages
├── SL_Banks_Data.xlsx           dataset (5 banks × 5 years)
├── measures.dax                 all DAX measures
└── 01_overview.png … 04_growth.png   dashboard screenshots
```

## Tools
Power BI Desktop · Power Query · DAX · Excel

## Author
Nanthakumar Bavithiran
Linkedin:- https://www.linkedin.com/in/nanthakumar-bavithiran-8b3a472b4
