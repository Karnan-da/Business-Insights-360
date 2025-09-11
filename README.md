# 📊 AtliQ Hardware Sales Performance Dashboard

## 🔗 Link to [Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiOGZmZmQ1NTktZjlkYi00ZDliLWE3NjUtYjVjMTQyNDEyN2I2IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9&pageName=36557d36d658b2f1f522)


## 🚨 Problem Statement
AtliQ Hardware, a leading computer hardware supplier with offices across India, is facing challenges in sales tracking and performance insights in an increasingly competitive market.  
The Sales Director, Bhavin Patel, currently depends on verbal updates and multiple Excel files submitted by regional managers. Unfortunately, these reports are often fragmented, biased, or overwhelming, making it difficult to gain a clear view of the company’s performance.

This lack of consolidated, transparent, and actionable insights frustrates Bhavin, as he requires accurate information to identify declining regions, plan promotions effectively, and strengthen customer engagement.

✅ **Proposed Solution**:  
A centralized, data-driven **Power BI dashboard** that delivers real-time, reliable, and easy-to-digest insights.  

With this solution, the Sales Director can:
- Monitor sales performance across regions quickly  
- Spot problem areas and uncover growth opportunities  
- Automate monthly sales reports via email  
- Make data-driven decisions without depending on incomplete or sugarcoated reports  

This shift towards visualization-based insights will ensure **data transparency, accountability, and improved decision-making**, ultimately helping AtliQ Hardware increase sales and remain competitive.

---

## 🛠️ Tech Stack
- SQL  
- Power BI Desktop  
- Excel  
- DAX Language  

---

### 🔹 Power BI Techniques Learned
- Asking the right business questions before starting the project  
- Creating calculated columns & measures using DAX  
- Data modeling best practices  
- Using bookmarks for switching visuals  
- Page navigation with buttons  
- Applying `DIVIDE()` to avoid division-by-zero errors  
- Creating a date table using **M language**  
- Dynamic titles based on filters  
- KPI indicators & conditional formatting  
- Data validation  
- Publishing to **Power BI Service** & setting up **automatic refresh**  
- Creating a Power BI App & managing workspaces  

---

## 💡 Business Terminology
- Gross Price  
- Pre-Invoice Deductions  
- Post-Invoice Deductions  
- Net Invoice Sale  
- Gross Margin  
- Net Sales  
- Net Profit  
- COGS – Cost of Goods Sold  
- YTD – Year to Date  
- YTG – Year to Go  
- Net Error / ABS Error  
- Forecast Accuracy  

---

## ❓ Key Questions Before Starting
- What is the primary objective of building this dashboard?  
- How will success be measured?  
- Timeline or deadline for delivery?  
- Do stakeholders expect a prototype/preview?  
- Who are the end users and for what purpose?  
- What are the expected outcomes?  
- What resources or datasets are required?  
- Any design/layout preferences?  

---

## 📂 Dataset Understanding
### Database: `gdb041`
- **dim_customer**:  
  - 27 markets (India, USA, Spain, etc.)  
  - 75 unique customers  
  - 2 platforms: Brick & Mortar, E-commerce  
  - 3 channels: Retailer, Direct, Distributor  

- **dim_market**:  
  - 27 markets, 7 sub-zones, 4 regions (APAC, EU, LATAM, NAN)  

- **dim_product**:  
  - Divisions: P&A, PC, Notebook, Desktop, N&S  
  - 14 product categories (e.g., Internal HDD, Keyboard)  
  - Multiple variants  

- **fact_forecast_monthly**:  
  - Forecasted demand (monthly)  
  - Denormalized, standardized dates  
  - Improves satisfaction & reduces warehouse costs  

- **fact_sales_monthly**:  
  - Similar to forecast structure  
  - Holds **actual sales quantity**  

### Database: `gdb056`
- **freight_cost**: Travel & logistics costs  
- **gross_price**: Gross price per product  
- **manufacturing_cost**: Cost per product/year  
- **pre_invoice_deductions**: % deductions per customer/year  
- **post_invoice_deductions**: Post-invoice deduction details  

---

## 🔌 Importing Data into Power BI
- Database: **MySQL**  
- Imported using credentials & connected directly to Power BI  

## 📸 Data Model
<img width="1089" height="744" alt="image" src="https://github.com/user-attachments/assets/a500f1b1-b56d-4f91-a2df-dc0334bc908b" />

## 📸 Home Page
<img width="1366" height="770" alt="image" src="https://github.com/user-attachments/assets/5d97acef-f0e2-45c1-8143-574f3d7b067c" />

## 📸 Finance
<img width="1343" height="759" alt="image" src="https://github.com/user-attachments/assets/32c0db8f-4abb-427d-98a5-f2c46de969b5" />

## 📸 Sales
<img width="1328" height="747" alt="image" src="https://github.com/user-attachments/assets/083a72ce-323d-42d6-b278-65ff77638a3e" />

## 📸 Marketing
<img width="1326" height="743" alt="image" src="https://github.com/user-attachments/assets/5f3d9adf-3665-4621-9612-dfd4f69d4f8b" />

## 📸 Supply Chain
<img width="1331" height="749" alt="image" src="https://github.com/user-attachments/assets/77fbd41c-3730-4f41-8d26-f005ca001e2b" />

## 📸 Executive 
<img width="1333" height="754" alt="image" src="https://github.com/user-attachments/assets/80d998c3-6c0e-4c3e-8b10-ad697e61920a" />

---

## 🎯 Project Outcome
This Power BI report enables **data-driven decision-making** by providing a **unified view of sales and forecasts**.  
It not only answers immediate questions but also empowers stakeholders to explore **“why” scenarios**, leading to **smarter and faster decisions**.

