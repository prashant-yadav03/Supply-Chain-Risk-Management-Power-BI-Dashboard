# 🚚 Supply Chain Risk Management – Power BI Dashboard

## 📌 Project Overview  
This project focuses on analyzing **supplier risks, shipment delays, inventory levels, and overall supply chain performance** for **GlobalLogiX**, a multinational logistics company.  
The goal was to build an **interactive Power BI dashboard** that helps identify **high-risk suppliers, delayed shipments, inventory shortages, and regional supply chain risks**, providing **data-driven insights** to improve operational efficiency.

---

## 🎯 Objectives  
- Visualize **supplier risk and reliability**.  
- Track **shipment delays, return reasons, and on-time performance**.  
- Monitor **warehouse stock levels** with threshold alerts.  
- Build **supplier performance dashboards** with KPIs.  
- Develop a **composite supply chain risk score** using DAX.  

---

## 📂 Dataset & Context  
The project uses simulated datasets designed for supply chain analytics, including:  
- **Suppliers Table** – Supplier info, risk score, reliability rating  
- **Shipments Table** – Shipment details, status (on-time/delayed), damages  
- **Warehouses Table** – Stock levels, demand forecasts, replenishment data  
- **Orders Table** – Purchase orders & delivery status  
- **Returns Table** – Returned shipments, reasons & costs  

---

## 🔧 Project Workflow  

### ✅ Beginner-Level Tasks
1. **High-Risk Suppliers** – Table showing suppliers with Risk Score > 80 and Reliability < 3  
2. **Delayed Shipments** – Line chart showing delays trend in the last 6 months  
3. **Inventory Monitoring** – Bar chart showing stock by warehouse with conditional formatting  

### ⚙️ Intermediate-Level Tasks
4. **Return Reasons Analysis** – Pie chart with % distribution of return causes  
5. **On-Time vs Delayed Orders** – Stacked column chart by destination  
6. **Supplier Performance Dashboard** – KPIs for risk, defect rate, and delivery time  
7. **Dynamic KPI Metrics** – Avg Delivery Time, % Late Shipments, Avg Supplier Risk Score  

### 🚀 Advanced-Level Task
9. **Composite Risk Score Model**  
   - Formula using weighted DAX:  
     - Supplier Risk Score (40%)  
     - Shipment Delay Frequency (30%)  
     - Defect Rate (20%)  
     - Inventory Shortages (10%)  
   - Visualized with a **heatmap across regions**  

---

## 📊 Dashboard Snapshots  

### 🔴 High-Risk Suppliers & Warehouses  
<img width="1295" height="730" alt="image" src="https://github.com/user-attachments/assets/0bb9aaeb-62f6-4ca8-8725-52e08ef4d122" />

### 🌍 Supply Chain Status (Returns, On-Time Delivery, Risk by Country)  
<img width="1296" height="731" alt="image" src="https://github.com/user-attachments/assets/19149dab-ff74-459d-9769-94d122eaa567" />

### 📈 Supplier Performance Dashboard (KPIs & Regional Insights)  
<img width="1292" height="730" alt="image" src="https://github.com/user-attachments/assets/dec9a4ec-b6dc-4644-a897-a2f1db8e17e2" />

---

## 🔍 Key Insights  
- **Supplier Risk:** 20+ suppliers flagged as high risk with poor reliability.  
- **Delayed Shipments:** Delay trend peaked at ~80 shipments in Jan 2024 before dropping.  
- **Inventory:** Several warehouses below threshold levels → replenishment required.  
- **Returns:** Main causes split evenly across *Quality Issues, Late Delivery, Damaged Items, Wrong Products*.  
- **Regional Risks:** UK & Europe showed higher composite risk scores compared to Asia.  
- **KPIs:** Avg Supplier Risk Score = **74.44**, % Late Shipments = **20.54%**, Avg Delivery Time ~ **1.02 days**.  

---

## 🛠️ Tools & Techniques  
- **Power BI** – Data visualization & dashboard building  
- **DAX** – Custom measures for KPIs and risk models  
- **Power Query** – Data transformation & cleaning  
- **Geospatial Maps** – Risk scores & supplier KPIs across regions  

---

## 🚀 How to Use  
1. Clone this repository  
2. Open the `.pbix` file in Power BI Desktop  
3. Explore dashboards with slicers: **Country, Supplier Risk Score, Reliability Rating, Warehouse ID**  

---
