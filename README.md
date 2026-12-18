<div align="center">

# Wedding Season Bookings Analysis (India 2025-26) | Python + Multi-Platform BI Dashboard

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=flat&logo=looker&logoColor=white)
[![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/ajitjha01/wedding-season-bookings)
[![Tableau Public](https://img.shields.io/badge/Live-Tableau%20Public-E97627?style=flat)](https://public.tableau.com/app/profile/ajit.jha/viz/WeddingSeasonBookingsDashboard/Dashboard1)
[![Looker Studio](https://img.shields.io/badge/Live-Looker%20Studio-4285F4?style=flat)](https://datastudio.google.com/s/l9aVu7GYg74)
![Status](https://img.shields.io/badge/Status-Season%202025--26%20Complete-success)

**Messy Raw Data → Python Cleaning (pandas) → Validation → KPI Modelling → Visualization → Insights**

</div>

An end-to-end analytics project on the **Indian wedding season (1 Nov 2025 – 28 Feb 2026)**: **800 weddings, 3,987 bookings, 10 cities and 7 services**. Messy booking data with **25+ real-world quality issues** was cleaned in **Python (pandas)**. The cleaned data then feeds one business dashboard, built the same way in **Power BI**, **Tableau** and **Looker Studio**. The project covers when couples marry, what they spend on, where the money is, how early they book, and which channels cancel the most.

> **Raw → clean in Python · Three BI tools · Dataset on Kaggle · 800 weddings · ₹96.95 Cr revenue · ~6 hours end to end**

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Business Problem and Objectives](#2-business-problem-and-objectives)
3. [Live Dashboards](#3-live-dashboards)
4. [Dataset](#4-dataset)
5. [Project Workflow](#5-project-workflow)
6. [AI + Human Collaboration](#6-ai--human-collaboration)
7. [KPI Definitions](#7-kpi-definitions)
8. [Dashboard Design](#8-dashboard-design)
9. [Key Insights](#9-key-insights)
10. [Business Recommendations](#10-business-recommendations)
11. [Tools and Skills Demonstrated](#11-tools-and-skills-demonstrated)
12. [Repository Structure](#12-repository-structure)
13. [How to Use](#13-how-to-use)
14. [Limitations](#14-limitations)
15. [Future Enhancements](#15-future-enhancements)
16. [Author](#16-author)
17. [License](#license)

---

## 1. Project Overview

### Executive Summary

| Total Revenue | Weddings | Bookings | Avg Spend per Wedding | Cancellation Rate | Avg Rating |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **₹96.95 Cr** | **800** | **3,987** | **₹12.9 L** | **10.8%** | **4.04 / 5** |

**Five things decision-makers should know**
1. **Muhurat dates drive demand.** November and February account for **66.5%** of weddings. The busiest day is **1 Dec 2025, with 24 weddings**.
2. **The Kharmas dip is real.** Only **9 weddings** took place from 16 Dec to 14 Jan, a 30-day dead zone for vendors.
3. **Venue and catering are the business.** Together they make up **71.7% of revenue**; venue alone is 41.0%.
4. **Delhi earns the most revenue (₹17.8 Cr)**, but **Udaipur has the highest spend per wedding (₹16.1 L)**.
5. **Marketplace leads cancel the most (15.2%)**, almost twice the rate of Instagram (8.1%). Cancelled bookings were worth **₹12.3 Cr**.

---

## 2. Business Problem and Objectives

### Problem Statement
The Indian wedding industry is **highly seasonal and fragmented**. Venues, caterers, decorators and wedding platforms receive bookings from many channels: website, app, Instagram, walk-ins and marketplaces. Because the data is entered by hand, it is **messy and unreliable**. Businesses cannot answer basic questions: when demand peaks, which services and cities earn the most, how early couples book, and which channels bring the most cancellations.

### Objectives
| # | Business Question | Analysis Area |
|---|---|---|
| 1 | When does demand peak, and when does it fall? | Seasonality / muhurat |
| 2 | Which services drive revenue? | Service mix |
| 3 | Which cities earn the most, in total and per wedding? | Regional analysis |
| 4 | How do Traditional, Destination and Intimate weddings compare? | Wedding type |
| 5 | How early is each service booked? | Booking lead time |
| 6 | Which channels cancel the most, and how much revenue is lost? | Cancellations |

### Who Can Use This
| Stakeholder | How it helps |
|---|---|
| **Wedding platforms / aggregators** | Plan campaigns around demand peaks and compare channel performance |
| **Venues and hotels** | Set prices for high-demand muhurat dates and fill the off-season |
| **Vendors** (caterers, decorators, photographers, makeup, DJ) | Know when to market and which cities to target |
| **Wedding planners / event companies** | Budget benchmarks by city and wedding type |

---

## 3. Live Dashboards

| Platform | Access |
|---|---|
| Tableau Public | [View Interactive Dashboard](https://public.tableau.com/app/profile/ajit.jha/viz/WeddingSeasonBookingsDashboard/Dashboard1) · [Workbook `.twb`](2025-26/Dashboard/Wedding%20Season%20Bookings%20Dashboard.twb) |
| Looker Studio | [View Interactive Dashboard](https://datastudio.google.com/s/l9aVu7GYg74) |
| Dataset (Kaggle) | [View / Download Dataset](https://www.kaggle.com/datasets/ajitjha01/wedding-season-bookings) |
| Power BI | [Download `.pbix`](2025-26/Dashboard/Wedding%20Season%20Bookings%20Dashboard.pbix) (open in Power BI Desktop) |

### Dashboard Previews

**Power BI**

![Power BI](2025-26/Screenshots/powerbi_dashboard.JPG)

**Tableau**

![Tableau](2025-26/Screenshots/tableau_dashboard.JPG)

**Looker Studio**

![Looker Studio](2025-26/Screenshots/looker_dashboard.JPG)

---

## 4. Dataset

| Attribute | Detail |
|---|---|
| Type | Realistic simulated dataset of Indian wedding bookings, deliberately made messy for cleaning practice |
| Raw (dirty) | [`2025-26/data/raw/wedding_bookings_raw.csv`](2025-26/data/raw/wedding_bookings_raw.csv): 4,106 rows with 25+ issues; [`2025-26/data/raw/vendors_raw.csv`](2025-26/data/raw/vendors_raw.csv): 176 vendors |
| Kaggle | [Wedding Season Bookings on Kaggle](https://www.kaggle.com/datasets/ajitjha01/wedding-season-bookings): clean bookings file, CC0 (Public Domain), free to download and practise |
| Clean | [`2025-26/data/clean/wedding_bookings_cleaned.csv`](2025-26/data/clean/wedding_bookings_cleaned.csv): 3,987 rows × 16 columns (used by all dashboards); [`2025-26/data/clean/vendors_clean.csv`](2025-26/data/clean/vendors_clean.csv): 168 vendors |
| Period | 1 Nov 2025 – 28 Feb 2026 (Indian wedding season) |
| Scope | 10 cities · 7 services · 800 weddings · 3 wedding types · 6 booking channels |
| Grain | One row per booking (one wedding has about 5 bookings) |
| Practice | Raw version in this repo (practise cleaning) and clean version on Kaggle and in this repo (practise dashboards) |

### Data Dictionary

| Column | Description |
|---|---|
| `booking_id / wedding_id / vendor_id` | Booking, wedding and vendor keys |
| `booking_date / event_date` | When the service was booked, and the wedding date |
| `city` | Delhi, Mumbai, Udaipur, Bengaluru, Jaipur, Goa, Hyderabad, Lucknow, Kolkata, Chandigarh |
| `wedding_type` | Traditional / Destination / Intimate |
| `guest_count` | Number of guests |
| `service_type` | Venue, Catering, Decoration, Photography, Music & DJ, Makeup, Mehendi |
| `package` | Basic / Standard / Premium / Luxury |
| `booking_amount / advance_paid` | Amounts in ₹ |
| `payment_mode` | UPI, Credit Card, Debit Card, Net Banking, Cash, EMI |
| `booking_status` | Completed / Cancelled / Postponed |
| `booking_channel` | Website, Mobile App, Instagram, Referral, Marketplace, Walk-in |
| `rating` | 1–5, completed bookings only |

### Data Cleaning Summary (Python / pandas)
| Issue | Example | Fix |
|---|---|---|
| Duplicates (exact, plus hidden by spaces or case) | `WB00618 ` vs `wb00618` | Trim and uppercase IDs, then drop duplicates (115 rows) |
| Test / junk rows | `TEST001`, `DUMMY` | Kept only valid IDs (`WB#####`) |
| Four date formats | `22/11/2025`, `22-Nov-2025`, `Nov 22 2025` | Converted to `YYYY-MM-DD` |
| City spellings | `Bombay`, `new delhi`, `Bangalore`, `LKO` | 41 spellings mapped to 10 cities |
| Service spellings | `Caterer`, `Photo & Video`, `Henna` | 29 spellings mapped to 7 services |
| Amounts stored as text | `₹1,58,500`, `Rs. 52000`, `4.56L`, `-125000` | Removed symbols, converted lakh values, fixed negative signs |
| Invalid values | Guests `abc` / `99999`, rating `10` | Set to blank, or filled from the same wedding |
| Logic errors | Event date before booking date; advance larger than amount | Swapped the dates; removed the invalid advance |
| Personal data (PII) | `customer_name`, `phone` | Dropped the columns |

📄 **All 27 issues and their fixes:** [`2025-26/Docs/Data_Issues_Log.md`](2025-26/Docs/Data_Issues_Log.md)

---

## 5. Project Workflow

```
Profile → Clean → Validate → Design → Build → Publish
```

| Stage | What was done |
|---|---|
| **Profile** | Explored the raw CSVs in Jupyter and listed every issue (`2025-26/Docs/Data_Issues_Log.md`) |
| **Clean** | Fixed IDs, dates, spellings, amounts and logic errors with vectorised pandas code (`2025-26/Note_book/`) |
| **Validate** | Checked row counts, totals and business rules after each step |
| **Design** | Planned one dashboard layout and the KPI definitions |
| **Build** | Built the same dashboard in Power BI (DAX), Tableau and Looker Studio (calculated fields) |
| **Publish** | Published to Tableau Public and Looker Studio; wrote insights and recommendations |

### Challenges and Learnings
| Challenge | What I learned |
|---|---|
| About **100 amounts were written in lakh** (`4.56L`) and turned blank on a simple number conversion | Check every format before converting, and handle the lakh format explicitly |
| **25 duplicates were hidden** by extra spaces and lowercase IDs | Standardise keys (trim and uppercase) *before* removing duplicates |
| Average spend first showed **₹2.8 L instead of ₹12.9 L** | `COUNT` vs `DISTINCTCOUNT`: a wedding is not a booking (one wedding has about 5 bookings) |
| Revenue was too high when cancelled bookings were included | Apply the business rule (Completed only) inside every revenue formula |
| The daily chart merged the same day number across different months | BI tools build date hierarchies automatically; use the exact, continuous date |
| A line chart hid the Kharmas dip by joining the empty days | Choose a chart type that shows gaps honestly (bars, or a line that drops to zero) |

---

## 6. AI + Human Collaboration

This project was built **with** AI, not **by** AI. AI did the speed work; I owned the decisions, the checks and the final output.

### 6.1 Who Did What
| Task | AI Assistant | Me (Human) |
|---|---|---|
| Problem framing and KPI selection | – | ✅ Defined the business questions and the KPIs |
| Data profiling | Suggested checks to run | ✅ Ran them and decided what counts as an issue |
| **Data cleaning code (pandas)** | ✅ **Drafted and debugged the code** | ✅ Asked for simple, readable code, reviewed every step and ran it |
| Validation | – | ✅ Reconciled row counts and totals and checked business rules |
| Business rules | – | ✅ Revenue = Completed only; one wedding ≠ one booking; dropped PII |
| **Dashboards (Power BI, Tableau, Looker)** | Second opinion when a number looked wrong | ✅ **Designed and built all three dashboards myself** |
| Insights and recommendations | – | ✅ Interpreted the results for the business |
| Documentation | Helped with structure and wording | ✅ Checked every number against the data |

### 6.2 How I Verified the AI Output
| Check | Result |
|---|---|
| Row count after each step | 4,106 raw → 115 duplicates and 4 test rows removed → **3,987 clean** |
| Unique values after mapping | Exactly **10 cities**, **7 services**, **3 statuses**, **6 channels** |
| Amount conversion | Lakh values (`4.56L`) converted to ₹456,000; no text left in numeric columns |
| Business logic | No event date before booking date; no advance larger than the amount; ratings only on completed bookings |
| KPI cross-check | Same revenue (₹96.95 Cr), weddings (800) and cancellation rate (10.8%) in **all three tools** |

### 6.3 Where Human Judgement Made the Difference
| Situation | What happened | My decision |
|---|---|---|
| Code style | The first AI version used complex custom functions | Switched to simple, vectorised pandas (`.str`, `pd.to_numeric`) that a beginner can read |
| `.str.title()` | Turned `DJ` into `Dj` | Caught it in review and mapped service names explicitly |
| Lakh check | `NULL` also ends with "L", so it looked like a lakh value | Handled `NULL` / `TBD` *before* the lakh conversion |
| Vendor names | Not needed for the analysis | Dropped `vendor_name` and all customer PII on purpose |
| Avg spend per wedding | First result: ₹2.8 L (counting bookings) | Fixed to distinct weddings → **₹12.9 L** |
| Lead days | Tool default was Sum | Changed to **Average** per service |

### 6.4 Time
About **6 hours** in total, from messy raw data to three published dashboards. AI mainly saved time on writing and debugging the cleaning code; the dashboard work was done by hand.

### 6.5 My Responsible-AI Principles
- **Disclose:** this README states clearly where AI was used.
- **Verify:** no AI output was used without checking it against the data.
- **Own the decisions:** business rules, KPIs and recommendations are mine.
- **Protect privacy:** customer names and phone numbers were dropped from the data.

---

## 7. KPI Definitions

| KPI | Definition | Logic |
|---|---|---|
| **Total Revenue** | Booking amount of completed bookings | `CALCULATE(SUM(booking_amount), booking_status = "Completed")` |
| **Total Weddings** | Unique weddings | `DISTINCTCOUNT(wedding_id)` |
| **Total Bookings** | All bookings | `COUNT(booking_id)` |
| **Avg Spend per Wedding** | Revenue ÷ completed weddings | `DIVIDE([Total Revenue], CALCULATE(DISTINCTCOUNT(wedding_id), booking_status = "Completed"))` |
| **Cancellation Rate** | Cancelled ÷ total bookings | `DIVIDE(CALCULATE(COUNT(booking_id), booking_status = "Cancelled"), [Total Bookings])` |
| **Lead Days** | Days between booking and wedding (average per service) | `AVERAGEX(Bookings, event_date - booking_date)` |
| **Lost Revenue** | Value of cancelled bookings | `CALCULATE(SUM(booking_amount), booking_status = "Cancelled")` |

📄 **20+ measures** (core KPIs, lost revenue, advance %, revenue per guest, Kharmas weddings, MoM %, ranking, LOD and table calculations) in DAX, Tableau and Looker: [`2025-26/Docs/Measures_and_Formulas.md`](2025-26/Docs/Measures_and_Formulas.md)

> Revenue counts **Completed** bookings only.

---

## 8. Dashboard Design

| Section | Visual | Question it answers |
|---|---|---|
| Filters | Dropdowns | City · Service Type · Wedding Type |
| KPI cards | 5 cards | Revenue, weddings, bookings, avg spend, cancellation rate |
| Weddings by event date | Daily bar / line (continuous date) | When are the muhurat peaks and the Kharmas dip? |
| Revenue by service | Bar chart | Where does the money go? |
| City-wise revenue | Bar chart | Which cities earn the most? |
| Revenue by wedding type | Pie / donut | Traditional vs Destination vs Intimate |
| How early each service is booked | Bar chart (avg lead days) | When should each vendor start marketing? |

**Interactivity:** One page, built the same way in all three tools; every filter updates all KPIs and charts.

---

## 9. Key Insights

### 9.1 Seasonality and Muhurat
- February has **34.4%** of weddings and November **32.1%** (66.5% together); December 16.5%, January 17.0%.
- Busiest days: **1 Dec 2025 (24 weddings)** and **15 Feb 2026 (23)**.
- **Kharmas (16 Dec – 14 Jan): only 9 weddings** in 30 days.

### 9.2 Service Mix
| Service | Share of Revenue |
|---|---:|
| Venue | 41.0% |
| Catering | 30.7% |
| Decoration | 12.3% |
| Photography | 9.7% |
| Music & DJ | 3.1% |
| Makeup | 2.6% |
| Mehendi | 0.7% |

### 9.3 Cities
| City | Revenue | Spend per Wedding |
|---|---:|---:|
| Delhi | ₹17.81 Cr | ₹14.3 L |
| Mumbai | ₹14.11 Cr | ₹14.5 L |
| Udaipur | ₹11.12 Cr | **₹16.1 L** |
| Bengaluru | ₹10.22 Cr | ₹13.4 L |
| Jaipur | ₹9.97 Cr | ₹11.6 L |
| Goa | ₹9.44 Cr | ₹14.8 L |

- Udaipur and Goa are destination markets with fewer, bigger weddings.

### 9.4 Wedding Type and Packages
- Traditional **72.2%** of revenue · Destination 21.0% · Intimate 6.8%.
- Standard (31.7%) and Premium (30.9%) packages lead; Luxury is 27.3%.

### 9.5 Booking Lead Time
- Venue **117 days** · Catering 99 · Photography 88 · Decoration 70 · Makeup 59 · Music & DJ 46 · Mehendi **34**.
- The venue is booked first, about 4 months ahead, and every other service follows.

### 9.6 Channels and Cancellations
- Cancellation rate: Marketplace **15.2%** · Walk-in 13.9% · Mobile App 10.6% · Website 10.5% · Referral 9.6% · Instagram **8.1%**.
- Cancelled bookings were worth **₹12.3 Cr**, about 13% of completed revenue.
- Customers paid an average **32.7% advance** on completed bookings; UPI is the most used payment mode.

---

## 10. Business Recommendations

| # | Recommendation | Based on |
|---|---|---|
| 1 | **Fill the Kharmas off-season with discounted packages, pre-wedding shoots and corporate events** | Only 9 weddings in 30 days |
| 2 | **Charge premium prices and plan staff early for peak muhurat dates (e.g. 1 Dec, 15 Feb)** | 24 and 23 weddings in one day |
| 3 | **Cross-sell catering and decoration at the moment of venue booking** | Venue is booked first; venue + catering = 71.7% of revenue |
| 4 | **Time marketing by service: venues 5–6 months ahead; Mehendi, Makeup and DJ 1–2 months ahead** | Lead days 117 vs 34–59 |
| 5 | **Ask Marketplace leads for a higher advance; invest more in Instagram and Referral** | Lowest vs highest cancellation rates |
| 6 | **Build premium destination packages for Udaipur and Goa** | Highest spend per wedding |

---

## 11. Tools and Skills Demonstrated

| Area | Details |
|---|---|
| **Data Cleaning** | Python, pandas, Jupyter: vectorised `.str` methods, `pd.to_numeric`, mapping, `groupby` fill, duplicate handling |
| **Data Validation** | Row-count reconciliation, business-rule checks, logic-error fixes |
| **BI Tools** | Power BI (DAX, CALCULATE, DISTINCTCOUNT, text measures for Cr / L), Tableau (calculated fields, LOD, continuous dates), Looker Studio (calculated fields, PARSE_DATE, DATE_DIFF) |
| **Analysis** | Seasonality, service mix, regional benchmarking, lead-time and cancellation analysis |
| **AI Collaboration** | Prompting, reviewing and validating AI-generated code; keeping business decisions human-owned |
| **Business Skills** | KPI design, business opportunities, honest documentation of AI use |

---

## 12. Repository Structure

```
wedding-season-bookings-analysis/
├── 2025-26/                                        # Season 2025-26 (one folder per season)
│   ├── Dashboard/
│   │   ├── Wedding Season Bookings Dashboard.pbix  # Power BI report
│   │   └── Wedding Season Bookings Dashboard.twb   # Tableau workbook
│   ├── data/
│   │   ├── clean/                                  # Cleaned data (used by dashboards)
│   │   │   ├── vendors_clean.csv                   # Dataset
│   │   │   └── wedding_bookings_cleaned.csv        # Final dataset (3,987 rows)
│   │   └── raw/                                    # Original messy data
│   │       ├── vendors_raw.csv                     # Dataset
│   │       └── wedding_bookings_raw.csv            # Dataset
│   ├── Docs/
│   │   ├── Data_Issues_Log.md                      # Every issue found and how it was fixed
│   │   └── Measures_and_Formulas.md                # 20+ measures in DAX, Tableau and Looker
│   ├── Note_book/
│   │   ├── cleaning.Vendor_data.ipynb              # Vendors cleaning notebook
│   │   └── Cleaning_Wedding.ipynb                  # Bookings cleaning notebook
│   └── Screenshots/
│       ├── looker_dashboard.JPG                    # Dashboard screenshot
│       ├── powerbi_dashboard.JPG                   # Dashboard screenshot
│       └── tableau_dashboard.JPG                   # Dashboard screenshot
├── LICENSE                                         # MIT License
└── README.md                                       # Project documentation (this file)
```

### Season-wise Folder Structure
Each wedding season has its **own folder** (`2025-26/`). Next season, a new `2026-27/` folder will be added with the same structure (data, notebooks, dashboards, screenshots). The same cleaning notebooks and dashboards can then be reused to compare seasons **year over year**: revenue growth, demand shifts across muhurat dates, city trends and cancellation rates.

---

## 13. How to Use

1. **No software needed:** open the live Tableau Public or Looker Studio link in Section 3.
2. **Clone the repository:**
   ```bash
   git clone https://github.com/Ajitjha3095/wedding-season-bookings-analysis.git
   ```
3. **Power BI:** open `2025-26/Dashboard/Wedding Season Bookings Dashboard.pbix` in Power BI Desktop. If prompted, point the data source to `2025-26/data/clean/wedding_bookings_cleaned.csv` (Transform Data → Data source settings) and click Refresh.
4. **Tableau:** open `2025-26/Dashboard/Wedding Season Bookings Dashboard.twb` in Tableau Desktop or Tableau Public. If asked, use *Edit Connection* to locate `2025-26/data/clean/wedding_bookings_cleaned.csv`.
5. **Get the data:** download the clean file from [Kaggle](https://www.kaggle.com/datasets/ajitjha01/wedding-season-bookings) or use `2025-26/data/clean/`.
6. **Practise cleaning:** start from `2025-26/data/raw/wedding_bookings_raw.csv`, try to clean it yourself, then compare with `2025-26/data/clean/` and `2025-26/Docs/Data_Issues_Log.md`.
7. **Python:** open the notebooks in `2025-26/Note_book/` with Jupyter (`pip install pandas`).

---

## 14. Limitations

- The dataset is **simulated** (designed to look like real Indian wedding bookings), so the findings show the analytical approach rather than actual market figures.
- It covers **one season**, so year-over-year comparison is not possible yet.
- There is **no cost or margin data**, so profitability cannot be measured.
- 73 booking amounts were blank or `NULL`/`TBD` in the raw data and could not be recovered.

---

## 15. Future Enhancements

- [ ] Add a **vendor performance** page (verified vs unverified vendors, top vendors by revenue)
- [ ] Add the **2026-27 season** in a new `2026-27/` folder and build a year-over-year comparison
- [ ] **Forecast** demand for upcoming muhurat dates
- [ ] Rebuild the cleaning pipeline in **SQL** as a second approach
- [ ] Add the **raw (messy) version** to the Kaggle dataset for cleaning practice

---

## 16. Author

**Ajit Jha**  
Analytics Professional | Business Intelligence & Data Analytics

`Data Analytics` • `Business Intelligence` • `SQL` • `Python` • `pandas` • `Power BI` • `DAX` • `Tableau` • `Looker Studio` • `Excel` • `Data Visualization`

| Platform | Link |
|---|---|
| Portfolio | [ajitjha.netlify.app](https://ajitjha.netlify.app/) |
| LinkedIn | [linkedin.com/in/ajitjha01](https://www.linkedin.com/in/ajitjha01) |
| GitHub | [github.com/Ajitjha3095](https://github.com/Ajitjha3095) |
| Tableau Public | [public.tableau.com/app/profile/ajit.jha](https://public.tableau.com/app/profile/ajit.jha) |
| Kaggle | [kaggle.com/ajitjha01](https://www.kaggle.com/ajitjha01) |

If you find this project useful, feel free to explore the dashboards and insights, and consider giving the repository a star.

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<sub>Dataset: <a href="https://www.kaggle.com/datasets/ajitjha01/wedding-season-bookings">Wedding Season Bookings (Kaggle)</a>, CC0: Public Domain. Simulated dataset created for learning and portfolio purposes. Data cleaning was AI-assisted; dashboards, analysis and documentation by Ajit Jha.</sub>
