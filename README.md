## **Zara Product Data Analysis (SQL Project)**

### 

### **Overview**

Analyzed a 2024 Zara product dataset using SQL to clean, deduplicate, and evaluate product distribution, pricing, promotions, and sales performance.

---

### **Data Cleaning & Preparation**

* Imported raw dataset into SQL (*zara\_clothes*)  
* Created a working table (*zara\_clean*)  
* Identified **24 duplicate SKUs with conflicting product details**  
* Built a deduplicated final table (*zara\_final*) with **228 unique products**  
* Standardized text fields and categorical values  
* Renamed columns for clarity (*e.g., terms → clothing\_type, section → customer\_type*)

---

### **Key Insights**

* **Product distribution is heavily skewed toward men** (194 vs 34 women’s products)  
* **Jackets dominate the catalog** (\~58% of all items)  
* Jackets also have the **highest average price ($106.52)**  
* **Front-of-store products are priced higher**, indicating premium placement strategy  
* **Promoted products are higher-priced and slightly higher-selling**, suggesting promotions focus on valuable items  
* **Seasonality had minimal impact** on pricing and sales  
* Jackets contribute the **largest share of total sales volume**

---

### **Tools Used**

* SQL (SQLite)  
* Tableau (for visualization)

---

**Dashboard**

(see image below)