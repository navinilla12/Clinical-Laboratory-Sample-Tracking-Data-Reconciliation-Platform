# 🧬 Clinical Laboratory Sample Tracking & Data Reconciliation Platform

## 📌 Overview
This project simulates a real-world **clinical laboratory data management system** similar to workflows used in CROs like Medpace. It focuses on **sample tracking, data validation, reconciliation, and quality reporting** using Python, SQL, and SQLite.

The system generates synthetic healthcare data and performs end-to-end **data quality checks, reconciliation, KPI tracking, and audit reporting**.

---

## 🎯 Key Features

- 🧪 Clinical specimen tracking system
- 🔍 Missing data detection (patient IDs, requisitions)
- 🔁 Duplicate sample identification
- 🧾 Requisition form matching & validation
- 📊 Data reconciliation engine (MATCHED vs MISSING)
- 🧮 Data quality scoring system
- 🗄️ SQLite database integration
- 📈 KPI reporting dashboard
- 📤 Excel + CSV export for reporting
- 📉 Visualization of lab performance metrics

---

## 🛠️ Tech Stack

- Python (Pandas, NumPy)
- SQL (SQLite)
- Excel Automation
- Data Visualization (Matplotlib)
- Google Colab

---

## 📂 Dataset

Synthetic healthcare dataset generated using:
- 500 Patients
- 800 Laboratory Specimens
- Requisition Forms
- Barcode-based sample tracking simulation

No external dataset download required.

---

## ⚙️ Project Workflow

### 1. Data Generation
- Creates synthetic patient and specimen datasets
- Simulates real-world laboratory data conditions

### 2. Data Quality Engine
- Missing value detection
- Duplicate record identification
- Referential integrity validation

### 3. Data Cleaning
- Handles missing patient IDs
- Removes duplicate samples
- Ensures dataset consistency

### 4. Reconciliation Engine
- Matches specimens with requisition forms
- Flags missing or unmatched records

### 5. KPI Generation
- Total samples
- Missing requisitions
- Duplicate samples
- Rejected samples

### 6. Reporting & Export
- Excel audit report generation
- CSV exports for Power BI dashboards
- SQLite database storage

---

## 📊 Sample Outputs

- Reconciliation Status: MATCHED / MISSING_REQUISITION
- Data Quality Score per sample
- KPI Dashboard summary
- Audit-ready Excel reports

---

## 🗃️ Database

SQLite database (`Laboratory.db`) contains:
- patients
- specimens
- requisitions
- reconciliation results

---

## 📈 Visualization

- KPI bar charts for lab performance
- Data quality distribution overview

---

## 🚀 How to Run

1. Open in Google Colab or Jupyter Notebook
2. Run all cells sequentially
3. Outputs will be generated in:
   - `/output` folder
   - Excel reports
   - CSV files
   - SQLite database

---

## 💡 Business Use Case

This system replicates real-world **Clinical Data Management workflows** used in CRO environments:

- Sample tracking in reference labs
- Data reconciliation before clinical reporting
- Quality assurance for patient records
- Audit-ready documentation generation

---

## 👨‍💻 Author

Vaishnavi Surnilla  
M.S. Information Technology, University of Cincinnati  

---

## 📌 Future Improvements

- Add real-time dashboard (Streamlit)
- Implement barcode scanning simulation
- Integrate API-based data ingestion
- Expand to multi-site clinical trial data
