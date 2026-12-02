# EV Charging Network Analytics Dashboard — Power BI Project

## Project Overview

This project delivers an interactive **Power BI Business Intelligence Dashboard** for an electric vehicle (EV) charging network operating across multiple cities in India[cite: 5]. Acting in the role of a Power BI Data Analyst, the solution consolidates raw operational, customer, station, and payment records into a clean relational model to track network utilization, electricity consumption, revenue performance, and customer behavior[cite: 5].

## Data Model & Schema

The Power BI data model connects three core tables via one-to-many relationships alongside a dedicated `Calendar` table for time-intelligence analysis[cite: 5, 7]:

### `Charging Sessions` (Fact Table)
Records individual EV charging events, energy usage, duration, cost, and payment outcomes[cite: 5, 6].

| Column | Role / Notes |
| :--- | :--- |
| `SessionID` | Primary Key |
| `CustomerID` | Foreign Key referencing `Customers(CustomerID)` |
| `StationID` | Foreign Key referencing `Charging Stations(StationID)` |
| `StartDate` | Session start timestamp/date |
| `EndDate` | Session end timestamp/date |
| `Energy Consumed (kWh)` | Electricity delivered during the session |
| `Charging Duration (Minutes)` | Total session length in minutes |
| `ChargingCost` | Total billed cost of the session |
| `PaymentStatus` | Transaction outcome (e.g., Successful / Unsuccessful) |
| `Charging Type` | Charger speed category (`Fast` / `Normal`)[cite: 5, 6] |

### `Charging Stations` (Dimension Table)
Stores station infrastructure metadata, geographic location, capacity, and operational status[cite: 6].

| Column | Role / Notes |
| :--- | :--- |
| `StationID` | Primary Key |
| `StationName` | Name of the charging station |
| `City` | City location |
| `State` | State location |
| `StationType` | Category/type of charging hub |
| `NumberOfCharging Points` | Total charger points available at the station |
| `InstallationDate` | Date the station was commissioned |
| `StationStatus` | Operational state (`Active` / `Inactive`)[cite: 6] |

### `Customers` (Dimension Table)
Stores registered EV driver demographics and vehicle information[cite: 6].

| Column | Role / Notes |
| :--- | :--- |
| `CustomerID` | Primary Key |
| `CustomerName` | Full name of the customer |
| `Gender` | Customer gender |
| `Age` | Customer age |
| `City` | Customer's city |
| `VehicleType` | Type of electric vehicle owned |
| `Registration Date` | Account registration date[cite: 6] |

### `Calendar` (Date Table)
Dedicated date dimension created in Power BI to enable monthly trends and date-based filtering across the report[cite: 7, 8].

## ETL & Data Preparation (Power Query)

All source datasets are imported and transformed in **Power Query** prior to modeling[cite: 6]:

* **Deduplication & Null Handling:** Identify and remove duplicate records and resolve missing/null values[cite: 6].
* **Data Type & Format Standardization:** Enforce proper numeric, text, and date data types across all tables[cite: 6].
* **Text & Value Validation:** Clean inconsistent text labels and audit numerical fields (such as energy consumed, duration, and cost) for invalid entries[cite: 6].
* **Schema Cleanup:** Remove redundant or unnecessary columns to keep the model lightweight[cite: 6].

## Core DAX Measures

Key measures implemented in DAX to power KPI cards and report visuals[cite: 7]:

* **Volume & Activity:** `Total Charging Sessions`, `Total Unique Customers`, `Active Charging Stations`, `Successful Payment Sessions`
* **Energy & Duration:** `Total Energy Consumed (kWh)`, `Average Energy Consumption per Session`, `Average Charging Duration`
* **Financial & Conversion:** `Total Revenue`, `Average Charging Cost`, `Payment Success Rate`[cite: 7]

## Dashboard Pages & Visual Breakdown

* **Overall Network Performance:** Executive KPI cards tracking `Total Charging Sessions`, `Total Revenue`, `Total Energy Consumed`, `Unique Customers`, and `Active Charging Stations`[cite: 7].
* **Charging Station Analysis:** Session volume and revenue by station, city-level energy consumption, and performance comparison between `Fast` and `Normal` charging stations[cite: 7, 8].
* **Customer Analysis:** Customer distribution by city and gender, charging sessions broken down by `VehicleType`, and overall customer usage patterns[cite: 8].
* **Time-Based Analysis:** Monthly trends tracking revenue, energy consumption (kWh), and total charging sessions[cite: 8].
* **Payment Analysis:** Breakdown of successful vs. unsuccessful payments, overall payment status distribution, and revenue contribution by payment status[cite: 8].
* **Interactive Slicers:** Cross-filtering slicers for `City`, `Charging Type`, `Payment Status`, `Vehicle Type`, and `Date`[cite: 8].

## Key Business Questions Answered

1. Which city generates the highest charging revenue[cite: 8]?
2. Which charging station receives the highest number of sessions[cite: 8]?
3. What is the total electricity consumption across the network[cite: 8]?
4. Which charging type is used more frequently: `Fast` or `Normal`[cite: 9]?
5. Which vehicle type contributes the most to charging sessions[cite: 9]?
6. How does revenue change over different months[cite: 9]?
7. Which stations have relatively low usage[cite: 9]?
8. What percentage of charging sessions have successful payments[cite: 9]?
9. Which city has the highest average energy consumption per session[cite: 9]?
10. Which locations should management focus on to improve network performance[cite: 9]?

## Repository Structure

```text
├── Dashboards.pbix   # Complete Power BI report, data model & DAX measures
├── datasets/                             # Raw/cleaned source tables (Sessions, Stations, Customers)
├── insights_summary.md                  # Key findings answering the 10 business questions
└── screenshots/                         # Exported visuals and dashboard page previews
