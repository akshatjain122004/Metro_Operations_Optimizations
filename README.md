# 🚇 Metro Operations Optimization – New Delhi

## 📌 Project Overview
This project focuses on analyzing **Delhi Metro operational data** to understand and optimize **route planning, scheduling, stop coverage, and service efficiency**. Using GTFS-formatted datasets, the analysis extracts insights that can help improve **metro frequency planning, passenger flow management, and operational efficiency**.

The analysis is implemented using **Python in a Jupyter Notebook (`main.ipynb`)**.

---

## 📂 Dataset Description
The dataset follows the **GTFS (General Transit Feed Specification)** standard used by metro and public transport systems worldwide.

### Files Used:
- **agency.txt**  
  Contains information about the Delhi Metro Rail Corporation (DMRC), including agency name and operational details.

- **calendar.txt**  
  Defines metro service availability across weekdays, weekends, and holidays.

- **routes.txt**  
  Contains metro route information such as route IDs and route names.

- **trips.txt**  
  Represents individual metro trips assigned to specific routes and service schedules.

- **stops.txt**  
  Contains details of metro stations including stop ID, name, and geographic location.

- **stop_times.txt**  
  Specifies arrival and departure times of trains at each station.

- **shapes.txt**  
  Provides geographic path data for metro routes used for visualization and spatial analysis.

---

## 🎯 Objectives of the Analysis
- Analyze **route coverage and connectivity** across New Delhi  
- Study **trip frequency and scheduling patterns**  
- Evaluate **station-level service density**  
- Identify opportunities for **operational optimization**  
- Understand **time-based service distribution** for better frequency planning  

---

## 🔍 Key Insights Generated
The notebook performs analyses such as:
- Route-wise and trip-wise service distribution
- Station utilization and stop frequency
- Peak vs off-peak service patterns
- Route geometry visualization using shape data
- Identification of high-traffic stations and routes

These insights help in **data-driven metro planning and operational decision-making**.

---

## 🛠️ Tech Stack Used
- **Python**
- **Pandas** – Data cleaning and transformation  
- **NumPy** – Numerical operations  
- **Matplotlib / Seaborn** – Data visualization  
- **Jupyter Notebook** – Interactive analysis environment  

---

## ▶️ How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Delhi-Metro-Operations-Optimization.git
