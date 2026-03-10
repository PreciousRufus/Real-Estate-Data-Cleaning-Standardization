# Real-Estate-Data-Cleaning-Standardization
End-to-end data cleaning project transforming a fragmented real estate CSV into a standardized Excel database. Resolved 20%+ data inconsistencies by normalizing multi-format currency (B, M, K), fixing date/phone integrity (+234), and auditing transaction ID collisions. Features advanced string manipulation and nested logic for financial reporting.
# Real Estate Data Cleaning & Standardization Project
## 📌 Project Overview
This project involved transforming a fragmented and "noisy" real estate dataset into a structured, analysis-ready database. The raw data, originally in CSV format, contained significant inconsistencies in transaction references, currency formatting, and geographical tagging.

## 🛠️ The Challenge (Situation)
The initial dataset was a "flat" CSV file with several data integrity issues:
* **Inconsistent Delimiters:** Names and locations were merged using multiple symbols (`/`, `-`, and `.`).
* **Non-Numeric Financials:** Property values were stored as text strings (e.g., `55m`, `NGN 1.2B`, `150k`).
* **Date & Phone Conflicts:** Dates were a mix of US and UK formats, while phone numbers lacked a standardized international prefix.
* **ID Collisions:** Duplicate transaction references were found pointing to different property entries.

## 🚀 Technical Actions Taken
### 1. Environment Migration
Converted the raw **CSV to Excel (XLSX)** to implement complex logical formulas and data validation rules that standard CSV files cannot support.

### 2. Advanced String Manipulation & Text-to-Columns
* **Delimiter Normalization:** Used `SUBSTITUTE` and `TRIM` to separate names from estate locations.
* **Location Recovery:** Employed `Go To Special -> Blanks` to identify missing data and labeled them as "Not Disclosed" to maintain reporting accuracy.

### 3. Financial Data Vectorization
Developed a nested `IF` and `UPPER` formula to convert text-based currency abbreviations into pure integers for calculation:
> **Formula Logic:** `IF(Suffix="B", *10^9, IF(Suffix="M", *10^6, ...))`

### 4. Chronological & Contact Standardization
* **Date Parsing:** Used the `Date(Year, Month, Day)` function combined with `TEXT-TO-COLUMNS` to force uniform **YYYY-MM-DD** formatting.
* **Internationalization:** Cleaned phone strings of special characters `( ) . -` and appended the **+234** prefix using conditional logic.

### 5. Integrity Audit (De-duplication)
* Used **Conditional Formatting** to identify "ID Collisions."
* Flagged unique transactions sharing the same ID for manual investigation rather than blind deletion to preserve valid sales records.

## 📈 Key Results
* **Accuracy:** Eliminated a projected 15-20% error margin in total revenue reporting caused by text-based currency strings and duplicate IDs.
* **Ready for Analysis:** The final dataset is fully compatible with Pivot Tables, Power BI, and SQL for immediate business intelligence.
* **Standardization:** Achieved 100% uniformity across 5+ critical data columns.

---
**Tools Used:** Microsoft Excel (Advanced Formulas, Power Query, Data Validation)
