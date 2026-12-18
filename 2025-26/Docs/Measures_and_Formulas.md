# Measures & Formulas | Wedding Season Bookings Dashboard

All KPIs were built in **Power BI, Tableau and Looker Studio**.
Business rule: **revenue counts only `Completed` bookings.**

## 📋 KPI Reference (expected values on the full data)

| Group | Measure | Logic | Value |
|---|---|---|---|
| **Core** | Total Revenue | Sum of amount, Completed only | ₹96.95 Cr |
| | Total Weddings | Distinct `wedding_id` | 800 |
| | Total Bookings | Count of rows | 3,987 |
| | Avg Spend per Wedding | Revenue ÷ distinct completed weddings | ₹12.9 L |
| | Cancellation Rate | Cancelled ÷ all bookings | 10.8% |
| | Avg Rating | Average of `rating` | 4.04 |
| **Bookings** | Completed Bookings | Count where Completed | 3,445 |
| | Postponed Rate | Postponed ÷ all bookings | 2.8% |
| | Services per Wedding | Bookings ÷ weddings | 4.98 |
| **Money** | Lost Revenue | Amount of Cancelled bookings | ₹12.30 Cr |
| | Avg Booking Value | Avg amount, Completed only | ₹2.87 L |
| | Advance Collected % | Advance ÷ amount, Completed only | 32.7% |
| | Balance Due | Amount − advance, Completed only | ₹62.85 Cr |
| **Guests** | Avg Guests per Wedding | Average guests (each wedding once) | 349 |
| | Revenue per Guest | Revenue ÷ guests of completed weddings | ₹3,669 |
| **Season** | Kharmas Weddings | Weddings 16 Dec – 14 Jan | 9 |
| | Weekend Wedding % | Sat + Sun weddings ÷ all weddings | 32.4% |
| | Revenue MoM % | Change vs previous month | Dec −46.1% · Jan +6.7% · Feb +73.6% |
| **Ranking** | Revenue Share % | Share of total (e.g. per service) | Venue 41.0% |
| | City Rank | Rank by revenue | Delhi = 1 |
| | Top City / Top Service | Highest revenue | Delhi / Venue |

---

# 🟨 Power BI (DAX)
Table name: `wedding_bookings_cleaned` (shortened to `T` below; replace `T` with your table name).

## 1. Core Measures
```DAX
Total Revenue = CALCULATE(SUM(T[booking_amount]), T[booking_status] = "Completed")

Total Weddings = DISTINCTCOUNT(T[wedding_id])

Total Bookings = COUNTROWS(T)

Avg Spend per Wedding =
DIVIDE([Total Revenue],
       CALCULATE(DISTINCTCOUNT(T[wedding_id]), T[booking_status] = "Completed"))

Cancellation Rate =
DIVIDE(CALCULATE(COUNTROWS(T), T[booking_status] = "Cancelled"), COUNTROWS(T))

Avg Rating = AVERAGE(T[rating])
```

## 2. Booking Measures
```DAX
Completed Bookings = CALCULATE(COUNTROWS(T), T[booking_status] = "Completed")

Postponed Rate =
DIVIDE(CALCULATE(COUNTROWS(T), T[booking_status] = "Postponed"), COUNTROWS(T))

Services per Wedding = DIVIDE([Total Bookings], [Total Weddings])
```

## 3. Money Measures
```DAX
Lost Revenue = CALCULATE(SUM(T[booking_amount]), T[booking_status] = "Cancelled")

Avg Booking Value = CALCULATE(AVERAGE(T[booking_amount]), T[booking_status] = "Completed")

Advance Collected % =
DIVIDE(CALCULATE(SUM(T[advance_paid]), T[booking_status] = "Completed"), [Total Revenue])

Balance Due =
SUMX(
    FILTER(T, T[booking_status] = "Completed"
              && NOT ISBLANK(T[booking_amount]) && NOT ISBLANK(T[advance_paid])),
    T[booking_amount] - T[advance_paid])
```
> Balance Due skips rows with a blank amount or advance. In DAX, `amount − BLANK` = amount, which would overstate the balance.

## 4. Guest Measures (each wedding counted once)
```DAX
Avg Guests per Wedding =
AVERAGEX(VALUES(T[wedding_id]), CALCULATE(MAX(T[guest_count])))

Revenue per Guest =
DIVIDE([Total Revenue],
       CALCULATE(SUMX(VALUES(T[wedding_id]), CALCULATE(MAX(T[guest_count]))),
                 T[booking_status] = "Completed"))
```
> `SUM(guest_count)` would count each wedding about 5 times (once per booking).

## 5. Season Measures
```DAX
Kharmas Weddings =
CALCULATE([Total Weddings],
          T[event_date] >= DATE(2025, 12, 16), T[event_date] <= DATE(2026, 1, 14))

Weekend Wedding % =
DIVIDE(CALCULATE([Total Weddings], FILTER(T, WEEKDAY(T[event_date], 2) >= 6)),
       [Total Weddings])
```

## 6. Ranking & Share Measures
```DAX
Revenue Share % =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALLSELECTED(T[service_type])))

City Rank = RANKX(ALLSELECTED(T[city]), [Total Revenue], , DESC, Dense)

Running Revenue =
CALCULATE([Total Revenue],
          FILTER(ALLSELECTED(T[event_date]), T[event_date] <= MAX(T[event_date])))

Top City    = MAXX(TOPN(1, VALUES(T[city]), [Total Revenue]), T[city])

Top Service = MAXX(TOPN(1, VALUES(T[service_type]), [Total Revenue]), T[service_type])
```

## 7. Display Labels (for KPI cards only, these return text)
```DAX
Revenue Label     = "₹ " & FORMAT([Total Revenue] / 10000000, "0.00") & " Cr"
Avg Spend Label   = "₹ " & FORMAT([Avg Spend per Wedding] / 100000, "0.0") & " L"
Lost Revenue Label = "₹ " & FORMAT([Lost Revenue] / 10000000, "0.00") & " Cr"

Dynamic Title =
"Wedding Season Dashboard – " & SELECTEDVALUE(T[city], "All Cities")
```

## 8. Calculated Columns
```DAX
Lead Days = DATEDIFF(T[booking_date], T[event_date], DAY)

Lead Time Bucket =
SWITCH(TRUE(),
    T[Lead Days] < 30,  "0-1 Month",
    T[Lead Days] < 90,  "1-3 Months",
    T[Lead Days] < 180, "3-6 Months",
    "6+ Months")

Event Month = FORMAT(T[event_date], "MMM YYYY")
Month Sort  = YEAR(T[event_date]) * 100 + MONTH(T[event_date])

Weekday    = FORMAT(T[event_date], "dddd")
Weekday No = WEEKDAY(T[event_date], 2)

Season Period =
IF(T[event_date] >= DATE(2025, 12, 16) && T[event_date] <= DATE(2026, 1, 14),
   "Kharmas", "Muhurat Season")

Guest Size =
SWITCH(TRUE(),
    T[guest_count] <= 150, "Small (≤150)",
    T[guest_count] <= 400, "Medium (151-400)",
    "Large (400+)")
```
> **Sort fix:** select `Event Month` → *Column tools → Sort by column → Month Sort*. Do the same for `Weekday` → `Weekday No`. Otherwise months sort alphabetically (Dec, Feb, Jan, Nov).

## 9. Calendar Table (daily chart with zero days + MoM)
```DAX
Calendar =
ADDCOLUMNS(
    CALENDAR(DATE(2025, 11, 1), DATE(2026, 2, 28)),
    "Month",    FORMAT([Date], "MMM YYYY"),
    "Month No", YEAR([Date]) * 100 + MONTH([Date]))
```
Then: *Model view* → link `Calendar[Date]` to `T[event_date]` → *Mark as date table*.

```DAX
Weddings Daily = [Total Weddings] + 0

Revenue MoM % =
VAR CurrentMonth = [Total Revenue]
VAR PrevMonth    = CALCULATE([Total Revenue], DATEADD('Calendar'[Date], -1, MONTH))
RETURN DIVIDE(CurrentMonth - PrevMonth, PrevMonth)
```
> Use `Calendar[Date]` / `Calendar[Month]` on the axis. `+ 0` makes days with no wedding show as 0, so the Kharmas dip drops to the floor.

---

# 🟦 Tableau (Calculated Fields)

## 1. Core
```
Total Revenue          SUM(IF [Booking Status] = "Completed" THEN [Booking Amount] END)
Total Weddings         COUNTD([Wedding Id])
Total Bookings         COUNT([Booking Id])
Avg Spend per Wedding  [Total Revenue] / COUNTD(IF [Booking Status] = "Completed" THEN [Wedding Id] END)
Cancellation Rate      SUM(IF [Booking Status] = "Cancelled" THEN 1 ELSE 0 END) / COUNT([Booking Id])
Avg Rating             AVG([Rating])
```

## 2. Bookings & Money
```
Completed Bookings     SUM(IF [Booking Status] = "Completed" THEN 1 ELSE 0 END)
Postponed Rate         SUM(IF [Booking Status] = "Postponed" THEN 1 ELSE 0 END) / COUNT([Booking Id])
Services per Wedding   COUNT([Booking Id]) / COUNTD([Wedding Id])
Lost Revenue           SUM(IF [Booking Status] = "Cancelled" THEN [Booking Amount] END)
Avg Booking Value      AVG(IF [Booking Status] = "Completed" THEN [Booking Amount] END)
Advance Collected %    SUM(IF [Booking Status] = "Completed" THEN [Advance Paid] END) / [Total Revenue]
Balance Due            SUM(IF [Booking Status] = "Completed" THEN [Booking Amount] - [Advance Paid] END)
```

## 3. Guests (LOD: each wedding counted once)
```
Avg Guests per Wedding AVG({INCLUDE [Wedding Id] : MAX([Guest Count])})
Completed Guests       SUM({INCLUDE [Wedding Id] : MAX(IF [Booking Status] = "Completed" THEN [Guest Count] END)})
Revenue per Guest      [Total Revenue] / [Completed Guests]
Wedding Spend          {FIXED [Wedding Id] : SUM(IF [Booking Status] = "Completed" THEN [Booking Amount] END)}
```
> `INCLUDE` calculates per wedding first, then aggregates, and it respects filters. `Wedding Spend` can be used as a dimension to show a spend distribution.

## 4. Season
```
Kharmas Weddings       COUNTD(IF [Event Date] >= #2025-12-16# AND [Event Date] <= #2026-01-14#
                              THEN [Wedding Id] END)
Weekend Wedding %      COUNTD(IF DATENAME('weekday', [Event Date]) = "Saturday"
                                 OR DATENAME('weekday', [Event Date]) = "Sunday"
                              THEN [Wedding Id] END) / COUNTD([Wedding Id])
```

## 5. Table Calculations (ranking, share, running total)
```
Revenue Share %        [Total Revenue] / TOTAL([Total Revenue])
City Rank              RANK([Total Revenue])
Running Revenue        RUNNING_SUM([Total Revenue])
Revenue MoM %          (ZN([Total Revenue]) - LOOKUP(ZN([Total Revenue]), -1))
                       / ABS(LOOKUP(ZN([Total Revenue]), -1))
```
> Right-click the pill → *Compute Using* → the dimension on the axis (e.g. Service Type or MONTH(Event Date)).

## 6. Dimensions & Labels
```
Lead Days              DATEDIFF('day', [Booking Date], [Event Date])

Lead Time Bucket       IF [Lead Days] < 30 THEN "0-1 Month"
                       ELSEIF [Lead Days] < 90 THEN "1-3 Months"
                       ELSEIF [Lead Days] < 180 THEN "3-6 Months"
                       ELSE "6+ Months" END

Season Period          IF [Event Date] >= #2025-12-16# AND [Event Date] <= #2026-01-14#
                       THEN "Kharmas" ELSE "Muhurat Season" END

Guest Size             IF [Guest Count] <= 150 THEN "Small (≤150)"
                       ELSEIF [Guest Count] <= 400 THEN "Medium (151-400)"
                       ELSE "Large (400+)" END

Weekday                DATENAME('weekday', [Event Date])

Revenue Label          "₹ " + STR(ROUND([Total Revenue] / 10000000, 2)) + " Cr"
Avg Spend Label        "₹ " + STR(ROUND([Avg Spend per Wedding] / 100000, 1)) + " L"
```

---

# 🟩 Looker Studio (Calculated Fields)
> Create these in the **data source** (*Resource → Manage added data sources → Edit → Add a field*) so they can be reused in every chart.

## 1. Core
```
Event Date             PARSE_DATE("%Y-%m-%d", event_date)
Booking Date           PARSE_DATE("%Y-%m-%d", booking_date)
Total Revenue          SUM(CASE WHEN booking_status = "Completed" THEN booking_amount ELSE 0 END)
Total Weddings         COUNT_DISTINCT(wedding_id)
Total Bookings         COUNT(booking_id)
Avg Spend per Wedding  SUM(CASE WHEN booking_status = "Completed" THEN booking_amount ELSE 0 END)
                       / COUNT_DISTINCT(CASE WHEN booking_status = "Completed" THEN wedding_id ELSE NULL END)
Cancellation Rate      SUM(CASE WHEN booking_status = "Cancelled" THEN 1 ELSE 0 END) / COUNT(booking_id)
Avg Rating             AVG(rating)
```

## 2. Bookings & Money
```
Completed Bookings     SUM(CASE WHEN booking_status = "Completed" THEN 1 ELSE 0 END)
Postponed Rate         SUM(CASE WHEN booking_status = "Postponed" THEN 1 ELSE 0 END) / COUNT(booking_id)
Services per Wedding   COUNT(booking_id) / COUNT_DISTINCT(wedding_id)
Lost Revenue           SUM(CASE WHEN booking_status = "Cancelled" THEN booking_amount ELSE 0 END)
Avg Booking Value      AVG(CASE WHEN booking_status = "Completed" THEN booking_amount ELSE NULL END)
Advance Collected %    SUM(CASE WHEN booking_status = "Completed" THEN advance_paid ELSE 0 END)
                       / SUM(CASE WHEN booking_status = "Completed" THEN booking_amount ELSE 0 END)
Balance Due            SUM(CASE WHEN booking_status = "Completed" THEN booking_amount - advance_paid ELSE 0 END)
Revenue (Cr)           SUM(CASE WHEN booking_status = "Completed" THEN booking_amount ELSE 0 END) / 10000000
```
> For `Revenue (Cr)`, set *Style → Prefix* `₹` and *Suffix* ` Cr`. Set % fields to *Type → Percent*.

## 3. Season
```
Kharmas Weddings       COUNT_DISTINCT(CASE WHEN Event Date >= DATE(2025, 12, 16)
                                            AND Event Date <= DATE(2026, 1, 14)
                                       THEN wedding_id ELSE NULL END)
Weekend Wedding %      COUNT_DISTINCT(CASE WHEN WEEKDAY(Event Date) IN (0, 6) THEN wedding_id ELSE NULL END)
                       / COUNT_DISTINCT(wedding_id)
```

## 4. Dimensions
```
Lead Days              DATE_DIFF(Event Date, Booking Date)

Lead Time Bucket       CASE WHEN Lead Days < 30 THEN "0-1 Month"
                            WHEN Lead Days < 90 THEN "1-3 Months"
                            WHEN Lead Days < 180 THEN "3-6 Months"
                            ELSE "6+ Months" END

Season Period          CASE WHEN Event Date >= DATE(2025, 12, 16) AND Event Date <= DATE(2026, 1, 14)
                            THEN "Kharmas" ELSE "Muhurat Season" END

Guest Size             CASE WHEN guest_count <= 150 THEN "Small (≤150)"
                            WHEN guest_count <= 400 THEN "Medium (151-400)"
                            ELSE "Large (400+)" END

Weekday                FORMAT_DATETIME("%A", Event Date)
Event Month            FORMAT_DATETIME("%b %Y", Event Date)
```

## 5. Chart Settings (no formula needed)
| Need | Where |
|---|---|
| Revenue Share % | Metric → ✏️ → *Comparison calculation* → **Percent of total** |
| Running Revenue | Metric → ✏️ → *Running calculation* → **Running sum** |
| Revenue MoM % | Setup → *Default date range* + *Comparison date range* → **Previous period** |
| Days with no wedding = 0 | Style → *Missing data* → **Line to Zero** |

---

## ⚠️ Common Mistakes (and the fix)

| Mistake | Wrong result | Fix |
|---|---|---|
| Counting `booking_id` instead of `wedding_id` | Avg spend ₹2.8 L | `DISTINCTCOUNT` / `COUNTD` on `wedding_id` |
| Revenue without the Completed filter | Avg spend ₹15.0 L | Completed filter inside **every** revenue formula |
| `SUM(guest_count)` | Guests counted about 5× | Count each wedding once (`AVERAGEX` / `INCLUDE`) |
| Sum of Lead Days | Venue ~87,000 days | **Average** aggregation |
| Date hierarchy / day-of-month | Peak 55, months mixed | Exact continuous date |
| Line chart on daily data | Kharmas dip hidden | Bars, or zero-fill (Calendar table / Line to Zero) |
| Months sorted A–Z | Dec, Feb, Jan, Nov | Sort by `Month Sort` column |
