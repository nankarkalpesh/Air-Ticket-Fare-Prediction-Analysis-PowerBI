# Air-Ticket-Fare-Prediction-Analysis-PowerBI
Power BI dashboard analyzing India domestic air ticket fares (Mar–Jun 2019) with 30-day forecast
# ✈️ Air-Ticket-Fare-Prediction-Analysis-PowerBI

Power BI dashboard built on India domestic flight data (Mar–Jun 2019) to analyze fare trends, airline performance, route pricing, and forecast ticket prices for the next 30 days.

---

## 📌 Project Overview

This project contains a Power BI report (`Air_Ticket_Fare_Prediction_Analysis.pbix`) analyzing **10,683 flights** across **12 airlines** on **India domestic routes** from **March to June 2019**.

The dashboard is split into **2 report pages**:
- **Page 1 → Air Ticket Fare Prediction** — Full analysis & KPIs
- **Page 2 → Next 30 Days Forecast** — Fare forecasting up to July 27, 2019

---

## 🖼️ Dashboard Screenshots

### 📊 Page 1 — Air Ticket Fare Prediction (Analysis)
![Page 1 - Analysis](Screenshots/page1_analysis.png)

### 📈 Page 2 — Next 30 Days Forecast
![Page 2 - Forecast](Screenshots/page2_forecast.png)

---

## 📊 Key KPIs (From Dashboard)

| KPI | Value |
|-----|-------|
| 📦 Total Records | 10,683 flights |
| 💰 Avg Fare | ₹ 9,087 |
| ⬇️ Lowest Fare | ₹ 1,759 |
| ⬆️ Highest Fare | ₹ 79,512 |
| 🏢 Total Airlines | 12 |
| 🗺️ Route Type | India Domestic |
| 📅 Data Period | Mar – Jun 2019 |

---

## 📋 Dashboard Features

### Page 1 — Air Ticket Fare Prediction

- **KPI Cards** — Avg Fare, Lowest Fare, Highest Fare, Total Records
- **Avg Fare by Airline** — Bar chart comparing all 12 airlines
- **Avg Fare by Class** — Business (₹58,359) vs Premium (₹10,958) vs Economy (₹8,150)
- **Avg Fare by Month** — Mar, Apr, May, Jun monthly trend line
- **Avg Fare by Route** — Top routes: Bangalore–New Delhi (₹12K), Delhi–Cochin (₹11K)
- **Avg Fare by Total Stops** — 0 stops (₹4,523) → 1 stop (₹10,315) → 2 stops (₹16,346) → 3 stops (₹17,293)
- **Market Share by Airline** — Donut chart (Jet Airways 36%, IndiGo 19%, Air India 16%)
- **Airline Flight Count Table** — Jet Airways (3,855), IndiGo (2,053), Air India (1,752)...
- **Route Detail Table** — Source, Destination, Avg/Max/Min Ticket Price, Total Flights
- **Slicers** — Source, Destination, Airline filters

### Page 2 — Next 30 Days Forecast (From June 27, 2019)

- **Avg Ticket Price Trend** — Full Mar–Jul 2019 line chart with shaded forecast zone
- **Zoomed Forecast View** — Jun 16 to Jul 27 drill-down with interactive date slider
- **Avg Fare by Airline** — Horizontal bar chart (Jet Airways ₹11,717 → Trujet ₹4,140)
- **Forecast Period** — Up to July 27, 2019 (next 1 month from last data point)

---

## 🏆 Top Airlines by Avg Fare

| Airline | Avg Fare |
|---------|----------|
| Jet Airways | ₹ 11,717 |
| Multiple Carriers | ₹ 10,908 |
| Vistara | ₹ 7,804 |
| GoAir | ₹ 5,861 |
| IndiGo | ₹ 5,674 |
| SpiceJet | ₹ 4,338 |
| Trujet | ₹ 4,140 |

---

## 🗺️ Top Routes by Avg Fare

| Route | Avg Fare |
|-------|----------|
| Bangalore → New Delhi | ₹ 12K |
| Delhi → Cochin | ₹ 11K |
| Kolkata → Bangalore | ₹ 9K |
| Bangalore → Delhi | ₹ 5K |
| Mumbai → Hyderabad | ₹ 5K |
| Chennai → Kolkata | ₹ 5K |

---

## 🛠 Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| Power BI Desktop | Dashboard creation & visualizations |
| Excel (.xlsx) | Raw dataset source |
| DAX | KPI measures & calculations |
| Power Query | Data cleaning & transformation |
| Power BI Forecasting | Built-in 30-day fare prediction |

---

## 📁 Project Structure

```
Air-Ticket-Fare-Prediction-Analysis-PowerBI/
│
├── Air_Ticket_Fare_Prediction_Analysis.pbix   ← Power BI report
│
├── Dataset/
│   └── air_ticket_data.xlsx                   ← Raw Excel dataset
│
├── Screenshots/
│   ├── page1_analysis.png                     ← Page 1 screenshot
│   └── page2_forecast.png                     ← Page 2 screenshot
│
└── README.md
```

---

## 📐 DAX Measures Used

```dax
Avg Fare = AVERAGE('Data'[Price])

Lowest Fare = MIN('Data'[Price])

Highest Fare = MAX('Data'[Price])

Total Records = COUNTROWS('Data')

Avg Fare Business =
CALCULATE([Avg Fare], 'Data'[Class] = "Business")

Avg Fare Economy =
CALCULATE([Avg Fare], 'Data'[Class] = "Economy")
```

---

## 🔄 Data Transformation (Power Query)

1. Loaded raw Excel file into Power BI via Power Query
2. Removed null and duplicate rows
3. Changed `Date_of_Journey` to Date data type
4. Extracted Month Name from date column for trend analysis
5. Standardised airline names (trimmed extra spaces)
6. Cleaned `Total_Stops` column (e.g. "non-stop" → 0)
7. Verified `Price` column is Whole Number type

---

## 📌 Business Insights Found

- ✈️ **Jet Airways** is the most expensive airline (avg ₹11,717) but also the market leader with **36% market share**
- 💸 **Business class** costs **7x more** than Economy (₹58,359 vs ₹8,150)
- 🛑 **More stops = higher fare** — 3-stop flights cost nearly 4x more than non-stop
- 📅 **March fares** are highest (₹10.7K) — likely due to holiday/peak season demand
- 🔮 **Forecast shows** fares stabilising around ₹8.7K heading into July 2019
- 🗺️ **Bangalore–New Delhi** is the most expensive domestic route (avg ₹12K)

---

## 🚀 How to Use

1. Download and open `Air_Ticket_Fare_Prediction_Analysis.pbix` in **Power BI Desktop**
   - Free download: https://powerbi.microsoft.com/desktop
2. If data doesn't load, go to `Home → Transform Data → Data Source Settings` and point it to `Dataset/air_ticket_data.xlsx`
3. Click `Home → Refresh` to reload data
4. Use the **Source / Destination / Airline slicers** on Page 1 to filter
5. Use the **date range slider** on Page 2 to explore the forecast window

---

## 🤝 Contributions

Contributions are welcome! Feel free to open issues or pull requests to improve the dashboard or add new insights.

---

## ⭐ Support

If you found this project helpful, please ⭐ star the repository!

---

## 👤 Author

**Kalpesh Nankar**
📧 nankarkalpesh290@gmail.com
