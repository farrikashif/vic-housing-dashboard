# Victorian Housing Lending Dashboard (Sep 2019 – Sep 2026)

A Power BI dashboard analysing new home lending in Victoria using public ABS and RBA data, with observations written from a credit risk perspective.

![Dashboard](Images/dashboard1.png)

## Problem
Is new home lending in Victoria shifting towards higher-risk borrowers, and is Victoria's market behaving differently from NSW?

This is a question a credit risk or portfolio team asks when monitoring where risk may be building up in new lending. The dashboard looks at three signals:
- **Borrower mix:** how the share of investor loans has changed
- **First home buyers:** how their share in Victoria compares with NSW
- **State comparison:** whether Victoria and NSW move together or apart

## Key credit insights

![Insights](Images/dashboard2.png)

**1. Victoria and NSW move together.**
Since 2019, new home loans in Victoria and NSW have risen and fallen at the same time. This suggests national factors, such as interest rates, drive both markets in the same manner. For lenders, this means spreading loans across the two states gives limited diversification benefit. A future rate rise could affect both portfolios at once, so stress testing should apply the same rate scenario to both rather than assuming one market will offset the other.

**2. The investor share rose, then eased.**
Owner-occupiers have always made up most new loans in Victoria, but the mix has changed. The investor share rose from 23% in Dec 2020 to a peak of 37% in late 2025, before easing to 31%, around its 2019 level. Investor loans carry more risk because repayments partly depend on rental income, which may not keep up if rates rise. Lenders should test investor applications at higher rates, allow for vacancies when assessing rental income, and monitor the investor share of new lending.

**3. Victoria has more first home buyers.**
Since 2019, first home buyers have made up a larger share of owner-occupier loans in Victoria than in NSW in every quarter. The share peaked at 49% in Sep 2020 and is now 38%, compared with 32.5% in NSW. This may suggest it is easier to enter the Victorian market. However, first home buyers usually have smaller deposits and higher LVRs, and less experience managing a loan, which makes them more sensitive to rate rises. Lenders should apply clear LVR limits, check serviceability with a buffer, and use the higher of declared expenses and HEM.

## Limitations
- **Interpretation, not proof of risk:** the data shows changes in the mix of new lending. The credit points are my interpretation based on standard credit risk principles, as the data does not include loan performance.
- **No arrears or default data:** the dashboard cannot show whether these loans are actually performing worse.
- **No loan-level risk measures:** it does not include LVRs or debt-to-income ratios, so it cannot show whether individual loans are getting riskier.
- **Counts, not values:** it uses the number of loans, so it does not show changes in loan size.

## Next steps
- Add APRA's quarterly property exposure data (share of new loans with high LVRs and high debt-to-income) to support the credit points with evidence.
- Rebuild the data preparation in SQL.

## Data
| Source | What it provides |
|---|---|
| ABS Lending Indicators, Sep Qtr 2026 – Table 4 | Owner-occupier new loan commitments by state |
| ABS Lending Indicators – Table 14 | Investor new loan commitments by state |
| ABS Lending Indicators – Table 24 | First home buyer new loan commitments by state |
| RBA Statistical Table F6 | Average interest rates on new housing loans (monthly) |

- Loan figures are **seasonally adjusted**, **number of loans**, excluding refinancing.
- The period starts in **Sep 2019** because state-level investor data begins then.
- Data downloaded 4 Dec 2026.

## Method
1. **Excel:** selected the NSW and Victoria series from each ABS table and combined them into one quarterly table.
2. **Excel:** converted monthly RBA rates to quarterly averages (AVERAGEIFS with EOMONTH) to match the ABS quarters.
3. **Excel:** calculated total loans (owner-occupier + investor) and first home buyer share (first home buyers ÷ owner-occupier loans).
4. **Power BI:** checked data types in Power Query, built four charts, and created DAX measures (CALCULATE, VAR, DIVIDE, EDATE) for the latest-quarter KPI cards.

## Files
| Folder | Contents |
|---|---|
| `data/Raw` | Original ABS and RBA downloads |
| `data/Clean` | Cleaned workbook (`housing_clean.xlsx`) |
| `dashboard` | Power BI file (`.pbix`) and PDF export |
| `Images` | Dashboard screenshots |

## Tools
Excel · Power BI (Power Query, DAX)

## Author
Fakhra Ahmad – credit risk professional with 13+ years in banking, building data analysis skills.
