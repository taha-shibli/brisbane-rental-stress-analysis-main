# 🏘️ Greater Brisbane Rental Stress Analysis (2023–2026)

**Live dashboard:** *(Power BI Service link — add before publishing)*

---

## 📌 The Story Behind This Project

Brisbane is changing, and not slowly.

The post-COVID migration surge, Queensland's population growth, and the 2032 Olympics infrastructure wave have all collided in the one place that hits hardest for ordinary people — the rental market. What used to be a relatively affordable alternative to Sydney or Melbourne has quietly become a city where renting is no longer easy.

This project was built to answer one honest question: **where in Brisbane are people genuinely struggling to pay rent — and by how much?**

To answer that, this analysis tracks rental stress across 12 carefully chosen postcodes in Greater Brisbane, from the dense inner city through to the outer suburban fringe, covering mid-2023 to early 2026. The data comes from two official sources: bond lodgement records published quarterly by the Residential Tenancies Authority (RTA) of Queensland, and median household income figures drawn from the 2021 Australian Bureau of Statistics (ABS) Census, projected forward using Queensland-specific wage growth rates.

The result is a Power BI dashboard that does not just describe what is happening — it shows you *where* and *how fast*.

---

## 🎯 Goal

The goal of this project is to **quantify rental affordability stress across distinct geographic tiers of Brisbane** — inner city, university suburbs, middle-ring family areas, and outer comparison zones — and surface where the burden is heaviest.

In Australia, a household is formally considered to be in rental stress if rent exceeds 30% of their gross household income (Australian Institute of Health and Welfare [AIHW], 2023). That threshold is the backbone of this analysis. Every number in this project feeds back to that single, human question: what percentage of your pay cheque goes straight to your landlord before you can afford anything else?

The aim is not just to add another chart to the internet. It is to produce something that policymakers, housing advocates, and ordinary renters can look at and immediately understand what the data is saying about their street, their suburb, and their financial future.

---

## 💬 The Core Message

> **Rent in Brisbane's inner suburbs is growing faster than incomes can keep up with — and households in some of the city's most connected, desirable areas are already well past the point of financial stress.**

Across the 12 postcodes tracked in this analysis, the **overall average rental stress sits at 35.11%** — already above the 30% threshold. Postcode 4101, covering South Brisbane, West End, and Highgate Hill, sits at approximately **37%** — meaning the typical household in that area is handing over more than a third of their weekly income before they have paid for a single grocery item. Postcode 4006 (Fortitude Valley, Newstead, Bowen Hills) is at **34%**. Even postcode 4067 — the St Lucia and University of Queensland corridor, long considered relatively accessible — is at **31%**.

The growth tracking chart in the dashboard makes the structural problem clear: rental stress has been rising steadily since mid-2023, while income growth has followed a slower, flatter path. The two lines are diverging. That divergence is the story.

---

## 📊 Key Findings

### Rental Stress by Postcode

| Postcode | Prominent Suburbs | Rental Stress | Category |
|----------|-------------------|--------------|----------|
| 4101 | South Brisbane, West End, Highgate Hill | ~37% | 🔴 High |
| 4000 | Brisbane City, Spring Hill, Petrie Terrace | ~37% | 🔴 High |
| 4006 | Fortitude Valley, Bowen Hills, Newstead, Herston | ~34% | 🔴 High |
| 4067 | St Lucia, Ironside, University of Queensland | ~31% | 🔴 High |
| 4005 | New Farm, Teneriffe | ~28% | 🟡 Moderate |
| 4068 | Indooroopilly, Taringa, Chelmer | ~26% | 🟡 Moderate |
| 4030 | Lutwyche, Windsor, Wooloowin, Kalinga | ~25% | 🟡 Moderate |
| 4122 | Mount Gravatt, Mount Gravatt East, Mansfield, Wishart | ~24% | 🟡 Moderate |
| 4151 | Coorparoo | ~24% | 🟡 Moderate |
| 4113 | Runcorn, Eight Mile Plains | ~22% | 🟡 Moderate |
| 4075 | Graceville, Corinda, Sherwood, Oxley | ~22% | 🟡 Moderate |
| 4178 | Wynnum, Port of Brisbane | ~21% | 🟡 Moderate |

**Dashboard summary (2023–2026 average across all postcodes):**
- Average Rental Stress: **35.11%**
- Average Weekly Rent: **$773.08**
- Average Weekly Income: **$2,200.28**

### What These Numbers Mean in Real Life

A household in West End earning the postcode median of roughly $2,200 per week and renting a standard 2-bedroom flat is spending upwards of $810 on rent alone. That leaves approximately $1,390 for everything else — utilities, groceries, transport, childcare, health costs. That is not comfortable. That is pressure.

The growth tracking chart in the dashboard brings this to life: from July 2023 through to January 2026, rental stress growth has consistently outpaced income growth. The two trend lines are moving in the same direction, but at different speeds — and the gap is widening, not narrowing.

---

## 🗺️ How Brisbane Was Divided

One of the most deliberate decisions in this project was to **treat Brisbane as a collection of distinct geographic rings, not a single uniform market**. It is not. Renting in Fortitude Valley and renting in Wynnum are fundamentally different financial experiences, even if they are both technically "Brisbane."

To build a fair cross-section of the city, 12 postcodes were selected and grouped into four tiers:

### 1. Inner Brisbane CBD & City Fringe
**Postcodes:** 4000, 4005, 4006
**Suburbs:** Brisbane City, Spring Hill, Petrie Terrace, New Farm, Teneriffe, Fortitude Valley, Bowen Hills, Newstead, Herston

These are the most densely populated and most expensive postcodes in the dataset. High demand, constrained supply, and proximity to major employment hubs mean rents here move fast. They serve as the high-stress benchmark for the rest of the analysis.

### 2. Inner South & University Areas
**Postcodes:** 4101, 4067, 4068
**Suburbs:** South Brisbane, West End, Highgate Hill, St Lucia, Ironside, University of Queensland, Indooroopilly, Taringa, Chelmer

This tier captures a compelling demographic mix: university students (domestic and international), academics, young professionals, and long-term renters. The presence of the University of Queensland campus adds persistent demand pressure to 4067 that does not follow typical market cycles.

### 3. North/South Middle Suburbs
**Postcodes:** 4030, 4122, 4151
**Suburbs:** Lutwyche, Windsor, Wooloowin, Kalinga, Mount Gravatt, Mount Gravatt East, Mansfield, Wishart, Coorparoo

Historically positioned as the "affordable middle ground" — close enough to the city to be convenient, far enough to be cheaper. The question this project asks is whether that affordability buffer still exists, or whether rising rents have now eroded it.

### 4. Outer Brisbane Comparison Areas
**Postcodes:** 4113, 4075, 4178
**Suburbs:** Runcorn, Eight Mile Plains, Graceville, Corinda, Sherwood, Oxley, Wynnum, Port of Brisbane

These postcodes serve as the outer ring reference group. If rental stress is creeping toward 30% even here — in areas that were supposed to represent relief from inner-city pricing — it signals that the crisis is no longer geographically contained. It is spreading.

---

## 🔬 Data Sources

### 1. Residential Tenancies Authority (RTA) — Quarterly Bond Lodgement Data

Queensland's RTA publishes median rent figures every quarter, derived from new bond lodgements. This represents what a tenant actually pays when entering a new lease agreement today — not the ongoing rent of long-term tenants. For the purposes of understanding current market affordability, this is the most relevant and real-time indicator available.

> Residential Tenancies Authority. (2024). *Median rents quarterly data*. Queensland Government. https://www.rta.qld.gov.au/renting/during-a-tenancy/rental-market-data/median-rents-quarterly-data

### 2. Australian Bureau of Statistics (ABS) — 2021 Census of Population and Housing

The ABS provides median weekly household income by Postal Area (POA) through the Census. As the most recent Census was conducted in 2021, this project uses that data as the income baseline and projects it forward to 2026 using a Queensland-specific compound annual growth rate (CAGR).

> Australian Bureau of Statistics. (2021). *2021 Census of population and housing: General community profile*. ABS. https://www.abs.gov.au/census/find-census-data

---

## 🧠 Key Assumptions

Good analytical work requires honesty about what was assumed — and why. Here is a plain-language breakdown of every major assumption made in this project:

**1. The 30% Threshold Defines Rental Stress**
A household is classified as being in rental stress when weekly rent exceeds 30% of median weekly household income. This is the standard benchmark used by the AIHW (2023) and Queensland housing bodies to define housing affordability stress, and it is the central organising principle of this analysis.

**2. 2-Bedroom Flats as the Standard Unit of Comparison**
Only 2-bedroom flat data was extracted from the RTA dataset. Comparing a postcode-level median income against a 1-bedroom or 3-bedroom property would introduce significant distortion — different dwelling types serve different household sizes with very different income profiles. The 2-bedroom flat is the most liquid and representative dwelling type for the typical Brisbane renting household. Using it consistently makes postcodes comparable to each other.

**3. Income Projected Forward Using a CAGR of 3.3–3.5%**
Because the ABS Census was conducted in 2021, actual 2023–2026 income figures are not yet available. A compound annual growth rate of 3.3–3.5% was applied to project incomes forward. This figure was anchored to Queensland state budget forecasts and ABS wage data specific to the Queensland labour market — not a national average, which would have introduced distortion from Sydney and Melbourne's different wage dynamics (Australian Bureau of Statistics, 2023).

**4. The Postcode Median Income Applies Uniformly to Renters**
The ABS provides one median household income figure per postcode. This project assumes that figure is a reasonable representation of the typical renting household in that area. In reality, there is always variation within a postcode — but the median remains the best available proxy from publicly accessible data.

**5. RTA Bond Data Accurately Reflects Current Market Conditions**
Bond lodgement data captures new leases only — not ongoing rents paid by long-term tenants. This is treated as a feature, not a limitation: it means the analysis reflects what someone entering the market *right now* would face. For assessing current affordability, this is the most meaningful metric.

**6. The Analysis Is Bounded to the Brisbane/Queensland Labour Market**
All economic indicators applied — wage growth, CAGR, income projections — use Queensland-specific data. This prevents contamination from Sydney's or Melbourne's structurally different housing and labour markets, and ensures the assumptions reflect the economic reality that Brisbane renters actually live in.

**7. 12 Postcodes Represent Greater Brisbane**
This project does not attempt to process all 150+ Brisbane postcodes. Instead, the 12 selected postcodes form a deliberate stratified cross-section — inner city, university belt, middle-ring family suburbs, and outer corridors — structured to capture macro-trends across the full city without requiring an unwieldy dataset.

---

## 🛠️ How It Was Built

### Step 1 — Data Collection (Excel)

Raw data was downloaded directly from two official government sources and stored as structured Excel workbooks:
- RTA Queensland bond lodgement data (median weekly rent by postcode, property type, and quarter)
- ABS 2021 Census DataPack (median weekly household income by Queensland Postal Area)

No third-party data, no scraped sources. Everything in this project traces back to a publicly available official file.

### Step 2 — Data Cleaning & Transformation (Power Query)

All data preparation was done inside Power BI using Power Query. Key steps included:

- **RTA data:** Filtered to 2-bedroom flats only and the 12 selected Brisbane postcodes. Standardised postcode formats, removed null rent values, and restructured quarterly columns into a clean long-format table — one row per postcode per quarter.
- **ABS income data:** Extracted median weekly household income by Queensland postcode. Applied a 3.3–3.5% compound annual growth rate to project 2021 baseline figures forward to each quarter in the 2023–2026 window.
- **Merge:** Joined the cleaned rent table and the projected income table on postcode and quarter to produce a single unified analytical dataset.

### Step 3 — Calculations & Measures (DAX)

Core analytical measures were built using DAX inside Power BI:

| Measure | What It Does |
|---|---|
| `Rent Stress %` | Divides median weekly rent by projected median weekly income, multiplied by 100 |
| `Stress Category` | Returns "High", "Moderate", or "Low" based on whether rental stress is above 30%, between 20–30%, or below 20% |
| `RentStress_Increase` | Percentage change in rental stress relative to the Q3 2023 baseline — used in the growth tracking chart |
| `Income_Growth` | Percentage change in projected income relative to the Q3 2023 baseline — used alongside RentStress_Increase to visualise the widening gap |
| `Dynamic Overall Average` | City-wide average rental stress that updates automatically based on whatever postcode and year filters are active |

### Step 4 — Dashboard & Visualisation (Power BI)

The final output is a fully interactive Power BI dashboard with four connected components:

**KPI Cards** — Four headline metrics at the top: average rental stress %, average weekly rent, average weekly income, and a dynamic stress category label that updates based on the selected postcode and year.

**Growth Tracking Line Chart** — Overlays rental stress growth and income growth from July 2023 to January 2026. This is the chart that tells the story most clearly: two lines moving in the same direction, but at different speeds, with the gap between them growing wider every quarter.

**Rent Stress % by Postcode Bar Chart** — Compares each postcode's average rental stress against the dynamic city-wide average. Postcodes above the line stand out immediately. Selecting any bar filters the rest of the dashboard to that postcode.

**Geographic Choropleth Map** — Postcodes shaded red (High Stress), amber (Moderate), or green (Low) so the spatial pattern across Greater Brisbane is visible at a glance. Fully synchronised with all other visuals.

---

## 📂 Repository Structure

```
├── raw_data/
│   ├── RTA_MedianRents_QLD.xlsx          # Source: RTA Queensland bond lodgement data (quarterly)
│   └── ABS_Census_2021_QLD_POA.xlsx      # Source: ABS 2021 Census DataPack — QLD Postal Areas
│
├── processed_data/
│   └── rental_stress_final.xlsx          # Cleaned, merged dataset used in Power BI
│
├── dashboard/
│   └── Exec-Summary.pbix                 # Power BI source file — interactive dashboard
│
└── README.md
```

---

## 🔮 What This Could Become

A few natural extensions that would make this analysis more complete:

- **2026 ABS Census integration:** When the next Census is released, the income baseline can be replaced with real measured figures rather than CAGR projections — significantly improving the accuracy of stress calculations
- **Full postcode coverage:** Scaling to all 150+ Brisbane postcodes for a complete city-wide picture, not just a representative cross-section
- **Household composition breakdown:** Segmenting stress by household type (single income, dual income, single parent) to identify who is most financially exposed within each suburb
- **Cross-city comparison:** Benchmarking Brisbane's rental stress trajectory against Western Sydney, Melbourne's inner north, and Adelaide as part of a unified national affordability dashboard

---

## 📚 References

Australian Bureau of Statistics. (2021). *2021 Census of population and housing: General community profile*. ABS. https://www.abs.gov.au/census/find-census-data

Australian Bureau of Statistics. (2023). *Wage price index, Australia*. ABS. https://www.abs.gov.au/statistics/economy/price-indexes-and-inflation/wage-price-index-australia

Australian Institute of Health and Welfare. (2023). *Housing assistance in Australia 2023*. AIHW. https://www.aihw.gov.au/reports/housing-assistance/housing-assistance-in-australia-2023/contents-2023/financial-assistance

Residential Tenancies Authority. (2024). *Median rents quarterly data*. Queensland Government. https://www.rta.qld.gov.au/renting/during-a-tenancy/rental-market-data/median-rents-quarterly-data

---

*Built by Taha · Brisbane, 2026*  
*Data: RTA Queensland (2024) + ABS Census 2021 · Visualisation: Microsoft Power BI*
