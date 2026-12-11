# 🏦 Consumer Financial Complaints Data Cleaning & Resolution Analysis (Excel)

## 📌 Project Overview
This project cleans, standardizes, and analyzes **Consumer Financial Protection Bureau (CFPB)** complaint records across major US banks, credit bureaus, and mortgage servicers using **Microsoft Excel**.

---

## 🛠️ Key Data Cleaning & Feature Engineering Steps
* **Mixed Date Format Standardization:** Resolved inconsistent date formats (`MM/DD/YYYY` vs. `YYYY-MM-DD`) across `Date received` and `Date resolved` into clean ISO-standard dates (`Corrected Date Received`, `Corrected Date Resolved`).
* **State Code Mapping & Validation:** Standardized two-letter US state abbreviations (`FL`, `CA`, `TX`, `NY`, etc.) into full state names (`STATE_NAME`) using lookup formulas and flagged missing/territory entries (`NaN` for `PR`, `VI`, `AE`, `AP`, `GU`).
* **KPI & Time-Series Feature Engineering:**
  * Calculated **`Resolution Time` (in days)** between complaint receipt and resolution.
  * Extracted **`Year`**, **`Quarter` (`Q1`–`Q4`)**, and **`Month-Year` (`Oct-2015`)** attributes for trend analysis.
* **Operational & Risk Analysis:** Evaluated complaint volume by financial product (Mortgages, Debt Collection, Credit Reporting, Credit Cards), submission channel (`Web`, `Email`, `Phone`, `Postal mail`), timely response rates, and consumer dispute trends.

---

## 📸 Workbook Preview
<img width="1682" height="797" alt="image" src="https://github.com/user-attachments/assets/00acae07-e4ae-4b89-9116-a38cc9b67b90" />
<img width="1436" height="849" alt="image" src="https://github.com/user-attachments/assets/800d2e50-4182-4ee3-9f95-b19c70295314" />
<img width="1410" height="880" alt="image" src="https://github.com/user-attachments/assets/bd74c7bc-abc3-4156-a383-25a3f698d63e" />
<img width="1402" height="800" alt="image" src="https://github.com/user-attachments/assets/6d6aa2b8-45ec-48c0-8531-9a5df5d8050e" />
<img width="1727" height="791" alt="image" src="https://github.com/user-attachments/assets/cbe0b0c5-4542-48fe-948e-f8f09f9a599b" />
<img width="1617" height="776" alt="image" src="https://github.com/user-attachments/assets/a408d87c-ba72-457a-986a-6d1a0be32e35" />

