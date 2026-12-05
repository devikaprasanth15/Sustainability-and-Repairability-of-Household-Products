# Sustainability and Repairability of Household Products

An exploratory analysis of 178,749 repair records from RepairMonitor, the platform used by Repair Café volunteers, to find out what gets a second life and what ends up in the bin. Repairs succeed about 63% of the time, and the biggest barriers are missing spare parts and products that cannot be opened, not the age of the product.

## 📊 Key Findings & Insights
* **Product type matters most:** Simple items such as clothing and basic tools are fully repaired about 96% to 97% of the time, while small electrical appliances are fully repaired only about 51% to 55% of the time.
* **Spare parts and design are the main barriers:** Spare-part reasons make up about **a third** of recorded failure reasons, "No way to fix the product" is the most common single reason (about 21%), and products that cannot be opened add almost another 10%.
* **Age has little effect:** About 63% of products up to 2 years old are fully repaired, against about 61% for products over 20 years old, and repairability scores have stayed flat over the years.
* **Repair activity is growing but concentrated:** Recorded repairs rose from 28 in 2015 to 45,165 in 2025, and the Netherlands contributes about half of all repairs.

Repair outcome of the 10 most repaired products
<img width="1240" height="800" alt="image" src="https://github.com/user-attachments/assets/f29f679a-bd5d-4041-a6f6-a61480664c8d" />



Most common reasons for unsuccessful repairs
<img width="1240" height="800" alt="image" src="https://github.com/user-attachments/assets/6280e950-5269-4bbd-a81b-623bb844fe98" />


## 📁 Dataset Overview
* **Source:** [RepairMonitor](https://dashboard.repairmonitor.org/?language=en), Repair Café International Foundation (volunteer-recorded repairs, April 2015 to August 2026)
* **Size:** 178,749 rows, 22 columns after combining `repairs.csv` and `repairs_text.csv` (171,401 rows analysed once the incomplete 2026 data was removed)
* **Key Features:** `Repaired` (target outcome: yes / half / no), `Kind Of Product` and `Category` (what was repaired), `Brand`, `Country`, `Repair Date`, `Estimated Year Of Production`, `Repairability` (0-10 volunteer score), `Failure Reasons` (why a repair failed)

## 🛠️ Tools & Workflow
* **Tools:** Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn, Plotly
* **Process:**
  1. **Data Cleaning:** Combined the two files, converted placeholders to missing values, corrected invalid production years, checked duplicates and outliers, and created new columns (repair year, product age, repair score).
  2. **Exploratory Analysis (EDA):** Univariate, bivariate and multivariate analysis of outcomes, products, brands, failure reasons, repairability and product age, using counts, `groupby`, pivot tables and correlation.
  3. **Conclusion:** Built interactive Plotly charts and turned the results into key insights and recommendations for product design, Repair Cafés and data collection.

## ⚠️ Limitations
* Brand, production year and repairability are missing in about 44%, 64% and 30% of records.
* The failure reason is recorded for only about 40% of unsuccessful repairs.
* About half of all repairs come from the Netherlands, so the results mainly describe Dutch Repair Cafés.

## 🚀 How to Run This Notebook
1. Clone the repository:
   ```bash
   git clone https://github.com/devikaprasanth15/Sustainability-and-Repairability-of-Household-Products.git
   cd Sustainability-and-Repairability-of-Household-Products
   ```
2. Install required libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Make sure `repairs.csv` and `repairs_text.csv` are in the same folder as the notebook (they can be downloaded from the [RepairMonitor dashboard](https://dashboard.repairmonitor.org/?language=en)), then launch Jupyter and open it:
   ```bash
   jupyter notebook Sustainability_and_Repairability_of_Household_Products.ipynb
   ```
   Run the cells from top to bottom. Section 5 uses tables created in Section 4, so Section 4 must be run first.

---

*Data source: RepairMonitor, Repair Café International Foundation. Please check the platform's terms before reusing or redistributing the data.*
