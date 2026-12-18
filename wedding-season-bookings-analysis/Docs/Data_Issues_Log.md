# Data Issues Log | Wedding Season Bookings (2025-26)

Every problem found in the raw data, and how it was fixed in Python (pandas).
Notebooks: [`Cleaning_Wedding.ipynb`](../Note_book/Cleaning_Wedding.ipynb) · [`cleaning.Vendor_data.ipynb`](../Note_book/cleaning.Vendor_data.ipynb)

**Raw:** 4,106 bookings · 176 vendors  →  **Clean:** 3,987 bookings · 168 vendors

## Bookings

| # | Column | Issue Found | Rows | Fix Applied |
|---|---|---|---|---|
| 1 | booking_id | Test / dummy / blank rows (`TEST001`, `test-02`, `DUMMY`) | 4 | Kept only IDs matching `WB#####` |
| 2 | booking_id | Extra spaces and lowercase IDs (`" WB00567"`, `wb00123`) | 158 | `.str.strip().str.upper()` |
| 3 | (all) | Duplicates: 90 exact copies + 25 hidden by spaces/case | 115 | `drop_duplicates('booking_id')` |
| 4 | booking_date, event_date | 4 formats: `2025-11-22`, `22/11/2025`, `22-Nov-2025`, `Nov 22 2025` | ~3,000 | Converted to `YYYY-MM-DD` |
| 5 | booking_date, event_date | Event date before booking date (columns swapped) | 28 | Swapped back |
| 6 | event_date | Blank | 16 | Filled from the same wedding (`groupby('wedding_id')`) |
| 7 | city | 41 spellings for 10 cities (`Bombay`, `new delhi`, `Bangalore`, `Hyd`, `LKO`) | 1,181 | Mapped to standard names |
| 8 | wedding_type | Case variations; blanks | 149 blank | Standardised; blanks filled from the same wedding |
| 9 | guest_count | `0`, `-50`, `99999`, `abc`, blank | 107 | Valid range 10–2,000; invalid filled from the same wedding |
| 10 | service_type | 29 spellings for 7 services (`Caterer`, `Photo & Video`, `DJ`, `Henna`) | 950 | Mapped to 7 services |
| 11 | package | 17 variations (`PREMIUM`, `Premium Package`, `luxury`) | 407 | Removed "Package"; proper case |
| 12 | booking_amount, advance_paid | Text amounts (`₹1,58,500`, `Rs. 52000`, `52000 INR`, `4.56L`) | 1,625 | Symbols removed; lakh `L` × 100,000; `pd.to_numeric` |
| 13 | booking_amount | Negative values (`-125000`) | 51 | Treated as sign error, made positive |
| 14 | booking_amount | Blank / `NULL` / `TBD` | 73 | Left blank (cannot be recovered) |
| 15 | advance_paid | Advance greater than booking amount | 61 | Set to blank |
| 16 | payment_mode | 22 variations (`GPay`, `PhonePe`, `CC`, `NetBanking`, `No Cost EMI`) | – | Grouped: UPI, Credit Card, Debit Card, Net Banking, Cash, EMI |
| 17 | booking_status | 14 variations (`Canceled`, `cancel`, `Done`, `Rescheduled`) | 850 | Grouped: Completed, Cancelled, Postponed |
| 18 | booking_channel | 19 variations (`Insta`, `walkin`, `WedMeGood`, `App`) | – | Grouped into 6 channels |
| 19 | rating | Text / out of range (`five`, `0`, `6`, `10`, `4.5.`) | 68 | `five` → 5; anything outside 1–5 set to blank |
| 20 | rating | Rating on cancelled / postponed bookings | 14 | Set to blank (only completed bookings can be rated) |
| 21 | vendor_id | Lowercase IDs (`v012`) | 115 | `.str.upper()` |
| 22 | customer_name, phone | Personal data (PII), not needed for analysis | – | Columns dropped |

## Vendors

| # | Column | Issue Found | Rows | Fix Applied |
|---|---|---|---|---|
| 1 | vendor_id | Duplicate vendors (same ID repeated) | 8 | Dropped duplicates |
| 2 | city, service_type | Same spelling issues as bookings | – | Same mappings reused |
| 3 | is_verified | 10 variations (`Y`, `yes`, `1`, `TRUE`, `N`, `0`, blank) | 176 | Yes / No (blank treated as **No**, 7 rows) |
| 4 | joined_year | `20XX`, blank | 5 | Left blank |
| 5 | vendor_name | Not required for the dashboard | – | Column dropped |

## Values Left Blank After Cleaning (by design)

| Column | Blank rows | Reason |
|---|---|---|
| booking_amount | 71 | Blank / TBD in source; excluded from revenue |
| advance_paid | 122 | Blank in source, or larger than booking amount |
| rating | 593 | Booking not completed, or invalid value |
| vendor_id | 8 | Blank in source (a further 15 IDs such as `VX12` are not in the vendor list) |

## Final Validation

| Check | Result |
|---|---|
| Rows / unique weddings | 3,987 / 800 ✅ |
| Duplicate or invalid booking IDs | 0 ✅ |
| Cities / services / packages | 10 / 7 / 4 ✅ |
| Event date before booking date | 0 ✅ |
| Advance > booking amount | 0 ✅ |
| Ratings on non-completed bookings | 0 ✅ |
| Total revenue (Completed) | ₹96,95,03,000 ✅ |
