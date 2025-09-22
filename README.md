# 🚖 Uber Trip Analysis – Power BI Project  

## 📌 Table of Contents  
- 🚖 **Overview**  
- ❗ **Business Problem**  
- 📊 **Dataset**  
- 🛠 **Tools & Technologies**  
- 📂 **Project Structure**  
- 🧹 **Data Cleaning & Preparation**  
- 🔬 **Exploratory Data Analysis (EDA)**  
- ❓ **Research Questions & Key Findings**  
- 📈 **Dashboard**  
- ▶️ **How to Run This Project**  
- ✅ **Final Recommendations**  
- 👤 **Author & Contact**  

---

## 🚖 Overview  
This project presents a **comprehensive analysis of Uber trip data** using **Power BI**.  
It uncovers insights into **bookings, revenue, trip efficiency, customer preferences, and demand behavior**.  

The solution is divided into **three dashboards**:  
1. **Overview Analysis** – High-level KPIs, booking trends, payment & vehicle insights, and location analysis.  
2. **Time Analysis** – Demand patterns by hour, day, and week to optimize operations and pricing.  
3. **Details Tab** – Granular trip-level data with drill-through functionality for deeper insights.  

---

## ❗ Business Problem  
In a competitive ride-hailing industry, Uber needs to:  
- Track **booking and revenue growth**.  
- Assess **trip efficiency** (distance & duration).  
- Understand **customer preferences** (vehicle types, payment methods).  
- Forecast **time-based demand** (hourly, daily, weekly).  
- Identify **hotspot locations** for pickups & drop-offs.  
- Provide **detailed records** for transparent decision-making.  

---

## 📊 Dataset  
- **Source:** Uber trip transaction records  
- **File Format:** Integrated into Power BI  
- **Key Variables:**  
  - Booking ID  
  - Date & Time  
  - City / Location (Pickup & Drop-off)  
  - Payment Type  
  - Vehicle Type  
  - Trip Distance & Duration  
  - Trip Fare Value  

---

## 🛠 Tools & Technologies  
- **Power BI Desktop** – Data visualization & dashboarding  
- **DAX** – Measures, calculated columns, dynamic titles  
- **Power Query** – Data transformation & cleaning  
- **Excel/CSV** – Dataset integration  

---

## 📂 Project Structure  
📁 uber-trip-analysis-powerbi/

├── 📊 uber_trip_analysis.pbix # Power BI dashboard file

├── 📄 uber_trip_analysis_requirement.pdf # Business requirements

├── 📄 uber_executive_summary.pdf # Executive summary

├── 📁 dashboards/

│ ├── 🖼️ uber_overview_analysis_dashboard.png

│ ├── 🖼️ uber_time_analysis_dashboard.png

│ └── 🖼️ uber_details_dashboard.png

└── 📄 README.md # Project documentation

---

## 🧹 Data Cleaning & Preparation  
- Removed duplicate & incomplete trip records.  
- Standardized payment types and vehicle categories.  
- Activated inactive relationships (Pickup vs Drop-off).  
- Built **Disconnected Tables** for Dynamic Measure Selector.  
- Added calculated fields for **Average Booking Value, Distance & Time**.  

---

## 🔬 Exploratory Data Analysis (EDA)  
1. **Booking Trends** – Strong weekend demand, peak 9 AM – 9 PM.  
2. **Revenue Distribution** – $1.6M generated across 103.7K bookings.  
3. **Trip Efficiency** – Avg. trip: **3 miles** & **16 minutes**.  
4. **Vehicle Insights** – UberX dominates (38.7K trips), Uber Green adoption rising.  
5. **Payment Preferences** – Uber Pay leads (66%), Cash second (33%).  
6. **Location Insights** – Penn Station top pickup, Upper East Side top drop-off.  

---

## ❓ Research Questions & Key Findings  
- **Which vehicle type is most preferred?** → UberX (38.7K trips, $583K revenue).  
- **Which payment type dominates?** → Uber Pay (66% share).  
- **When does demand peak?** → Evenings & weekends.  
- **Which locations are most active?** → Penn Station (Pickup), Upper East Side (Drop-off).  
- **How efficient are trips?** → Avg. 3 miles, 16 minutes per trip.  

---

## 📈 Dashboard  

### 🔹 Overview Analysis  
![Overview Dashboard](uber_overview_analysis_dashboard.png)

### 🔹 Time Analysis  
![Time Analysis Dashboard](uber_time_analysis_dashboard.png)

### 🔹 Details Tab  
![Details Dashboard](uber_details_dashboard.png)  

---

## ▶️ How to Run This Project  
1. Download and open `uber_trip_analysis.pbix` in **Power BI Desktop**.  
2. Explore the three dashboards:  
   - Overview Analysis  
   - Time Analysis  
   - Details Tab  
3. Use slicers to filter by **Date, City, Payment Method, Vehicle Type**.  
4. Interact with **drill-through** features for trip-level details.  

---

## ✅ Final Recommendations  
- **Optimize Driver Allocation** – Align supply with weekend & evening demand.  
- **Dynamic Pricing** – Apply surge pricing during peak hours.  
- **Promote Digital Adoption** – Incentivize wallets & alternate payment usage.  
- **Eco-Friendly Push** – Expand Uber Green to meet sustainability demand.  
- **Location Strategy** – Focus on hotspots (Penn Station, Upper East Side) while expanding in underutilized areas.  

---

## 👤 Author & Contact  
**Soundarya G S**  
Business/Data Analyst  

📧 Email: [soundaryags948@gmail.com]  
🔗 LinkedIn: [https://www.linkedin.com/in/soundarya-g-s/]  

---


