# Healthcare & Medical Billing Analysis Dashboard

An interactive **Power BI** business intelligence dashboard analyzing healthcare patient billing, hospital department performance, insurance claim distributions, and treatment revenue trends to support data-driven operational decisions.

---

## Project Overview
Healthcare providers and hospital administrators need clear visibility into billing efficiency, patient demographics, and claim settlement patterns to reduce revenue leakage and optimize resource allocation. This project transforms raw healthcare billing records into an interactive executive report tracking key financial and operational KPIs.

## Repository Structure
* `healthcare_dashboard.pbix` — Interactive Power BI report file containing the data model, DAX measures, and multi-page visualizations.
* `healthcare_provide_dataset.zip` — Source dataset covering patient visits, medical conditions, admission types, billing amounts, and insurance providers.
* `medical_billing_preview.png` — High-resolution preview of the main Power BI report canvas.

---

## Data Preparation & Modeling
* **Data Cleaning (Power Query):** Standardized text casing, formatted admission and discharge date columns, verified null values, and removed duplicate transaction records.
* **Feature Engineering:** Created calculated columns/groups for **Patient Age Brackets**, **Length of Stay (Days)**, and **Billing Tier Categories** to enable demographic and operational segmentation.
* **DAX Measures:** Built custom DAX calculations for **Total Billing Amount**, **Total Patients**, **Average Billing per Patient**, **Average Length of Stay**, and **Insurance Claim Share (%)**.

---

## Key Dashboard Features & KPIs
* **Executive KPI Cards:** Instant summary of Total Revenue/Billing, Patient Volume, Average Treatment Cost, and Average Stay Duration.
* **Department & Condition Breakdown:** Visual comparison of billing volume across medical conditions, admission types (Emergency, Urgent, Elective), and hospital departments.
* **Insurance & Payment Analysis:** Breakdown of total billed amounts by insurance provider and payment status.
* **Interactive Slicers:** Dynamic filtering by **Admission Type**, **Medical Condition**, **Insurance Provider**, **Gender**, and **Date Range**.

---

## Key Insights
* **Overall Billing & Cost Breakdown:** Generated **$260K** in total billing (averaging **$905 per visit**), driven primarily by **Treatment Costs ($146K; $508 avg)**, followed by **Room Charges ($82K; $286 avg)** and **Medication Costs ($32K; $110 avg)**.
* **Patient Financial Responsibility:** **Out-of-Pocket payments ($132K; $461 avg)** slightly exceeded **Insurance Coverage ($127K; $443 avg)**, indicating that patients covered roughly half of total billed expenses directly.
* **Top Revenue-Generating Departments:** **General Surgery** led all departments with **$84,116 (32.40%)** of total billing, followed by **Cardiology ($65,185; 25.11%)** and **Orthopedics ($59,883; 23.07%)**—together accounting for over **80%** of hospital billing.
* **Highest-Billing Diagnostic Procedures:** **CT Scans** generated the highest procedure revenue at **$74,437 (28.67%)**, ahead of **X-Rays ($62,560; 24.10%)** and **MRI Scans ($51,271; 19.75%)**.
* **Service Type & Diagnosis Patterns:** **Outpatient services** accounted for the largest share of billing across every tracked condition—led by **Asthma (72.94%)**, **Migraine (67.33%)**, and **Appendicitis (62.46%)**—whereas **Hypertension** had the highest **Inpatient** billing share (**32.70%**).
* **Geographic Performance:** **Sheffield** led all cities in total billing volume, followed by **Glasgow**, **Edinburgh**, **Liverpool**, and **Manchester**[cite: 2].

---

## Dashboard Preview

![Healthcare & Medical Billing Dashboard](https://github.com/Vishnu031224/medical_billing_analysis/blob/main/medical_billing_preview.png)

---

## Tools & Technologies
* **Business Intelligence:** Microsoft Power BI Desktop
* **Data Transformation & Modeling:** Power Query, DAX
