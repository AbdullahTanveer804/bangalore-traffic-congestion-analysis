# Bangalore Traffic Congestion Analysis — Power BI & Python EDA

![Cybex IT Group Internship](https://img.shields.io/badge/Cybex_IT_Group-Data_Analyst_Internship-0A66C2?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-3_Page_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-Pandas_%7C_Matplotlib_%7C_Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Privacy](https://img.shields.io/badge/Data_Privacy-No_Raw_Data_Published-2EA44F?style=for-the-badge)

> **Internship Project Highlight:** Built during my **Data Analyst Internship at Cybex IT Group**, combining a 3-page interactive Power BI smart-city dashboard with Python exploratory analysis across **8,936 daily corridor observations** in Bangalore (`2022–2024`).

<!-- Uncomment once exported into assets/: ![Traffic Overview and Trends Dashboard](assets/01_traffic_overview_trends.png) -->

---

## 1. Business Problem

Rapid urban growth across Bangalore creates severe daily commuting delays, elevated emissions, and uneven road utilization. This analysis investigates **8,936 road-corridor records** from **January 2022 to August 2024** to pinpoint:
1. Which **areas and intersections** operate in chronic gridlock?
2. Whether congestion is purely weekday-driven or sustained **7 days a week**?
3. How strongly **road capacity saturation, weather, roadwork, public transit, and pedestrian/cyclist activity** interact with traffic flow and environmental impact?

---

## 2. Executive KPI Highlights

| Metric | Value | Operational Context |
| :--- | :---: | :--- |
| **Observations Analyzed** | **8,936** | 8 Bangalore areas (`2022-01-01` to `2024-08-09`), 0 nulls |
| **Average Congestion Level** | **80.82%** | Virtually flat across weekdays (`80.89%`) & weekends (`80.64%`) |
| **Average Road Capacity Utilization** | **92.03%** | Corridors consistently operate near saturation |
| **Average Vehicle Speed** | **39.45 km/h** | Drops to `36.06 km/h` in Koramangala |
| **Most Congested Zone** | **Koramangala (93.99%)** | Followed by M.G. Road (`90.58%`) & Indiranagar (`87.64%`) |
| **Least Congested Zone** | **Electronic City (54.45%)** | ~39.5 percentage-point gap vs. Koramangala |

---

## 3. Power BI Dashboard & Notebook

> [!NOTE]
> **Dashboard Status:** The 3-page Power BI report (*Traffic Overview & Trends*, *Congestion & Road Performance Analysis*, and *Safety, Environment & Smart City Insights*) is currently being polished. Visual exports (PNG screenshots and `dashboard_preview.pdf`) will be added to `assets/` in the next update—while the full Python EDA notebook below is complete and viewable now.

<!-- Uncomment once exported into assets/:
| Traffic Overview & Trends | Congestion & Road Performance | Safety, Environment & Smart City |
| :---: | :---: | :---: |
| ![Traffic Overview](assets/01_traffic_overview_trends.png) | ![Road Performance](assets/02_congestion_road_performance.png) | ![Smart City Insights](assets/03_safety_environment_smart_city.png) |

- 📄 **[View Full 3-Page Dashboard (PDF)](assets/dashboard_preview.pdf)**
-->

- 📊 **[01 — Exploratory Data Analysis Notebook](notebooks/01_exploratory_data_analysis.ipynb)**

> **Data Privacy Notice:** Raw `.csv` datasets and `.pbix` binaries (which embed imported tables inside their data model) are intentionally excluded from this public repository via `.gitignore`. All findings are presented via high-resolution Power BI exports and fully executed Python notebooks.

---

## 4. Dataset Schema Overview

- **Volume:** `8,936` daily corridor records × `16` original columns (`2022–2024`), `0` missing values, `0` duplicate rows.

| Feature Group | Columns | Description |
| :--- | :--- | :--- |
| **Location & Time** | `Date`, `Area Name`, `Road/Intersection Name` | Observation date across 8 major Bangalore zones & intersections |
| **Traffic Flow** | `Traffic Volume`, `Average Speed`, `Travel Time Index`, `Congestion Level`, `Road Capacity Utilization` | Daily vehicle volume, speed (km/h), delay index, congestion %, capacity % |
| **Disruptions** | `Incident Reports`, `Weather Conditions`, `Roadwork and Construction Activity` | Daily incidents, weather (`Clear`, `Overcast`, `Fog`, `Rain`, `Windy`), roadwork (`Yes`/`No`) |
| **Smart City & Sustainability** | `Environmental Impact`, `Public Transport Usage`, `Traffic Signal Compliance`, `Parking Usage`, `Pedestrian and Cyclist Count` | Emissions impact score, transit share, compliance %, parking %, active mobility |

---

## 5. Key Insights (Verified from EDA)

1. **Chronic 7-Day Saturation — Not Just Weekday Commuting:** Overall congestion averages **80.82%** with **92.03%** road capacity utilization, and weekend congestion (**80.64%**) is nearly identical to weekdays (**80.89%**).
2. **Stark Geographic Divide:** **Koramangala (`93.99%`)**, **M.G. Road (`90.58%`)**, and **Indiranagar (`87.64%`)** experience near-gridlock (`95.8%–97.4%` capacity utilization), led by intersections like **Sony World Junction (`94.13%`)**, **Sarjapur Road (`93.85%`)**, **Anil Kumble Circle (`90.78%`)**, and **Trinity Circle (`90.37%`)**. By contrast, **Electronic City (`54.45%`)** and **Yeshwanthpur (`62.37%`)** flow far more freely.
3. **Capacity & Volume Dominate Over Weather/Roadwork:** Across weather categories (`80.30%–82.37%`) and roadwork flags (`80.78%` vs. `80.82%`), aggregate congestion stays tightly clustered around `81%`, proving structural capacity oversubscription—not isolated weather—drives delays.
4. **Strong Emissions & Safety Coupling:** Congestion correlates strongly with **Road Capacity Utilization (`r = 0.865`)**, **Traffic Volume (`r = 0.837`)**, **Environmental Impact (`r = 0.837`)**, **Travel Time Index (`r = 0.752`)**, and **Incident Reports (`r = 0.418`)**, while **Pedestrian & Cyclist Count (`r = -0.739`)** drops sharply on gridlocked corridors.

---

## 6. Urban Mobility Recommendations

1. **Prioritize Signal & Bottleneck Redesign in Top 3 Zones:** Focus adaptive signal timing and junction geometry improvements on **Koramangala**, **M.G. Road**, and **Indiranagar** (specifically Sony World Junction, Sarjapur Road, and Anil Kumble Circle).
2. **Scale High-Capacity Transit Along >90% Capacity Corridors:** Public transport usage (`45.09%` mean, `r = -0.003` with congestion) currently lacks the scale to relieve peak demand—expanding metro-feeder and bus priority lanes in top-5 congested areas can shift private vehicle volume.
3. **Protect Active Mobility & Enforce Off-Peak Roadwork:** Build physically separated pedestrian/cyclist lanes on congested central corridors and mandate overnight schedules for roadwork (`9.9%` of corridor-days).

---

## 7. Repository Structure & Local Reproduction

```text
bangalore-traffic-congestion-analysis/
├── README.md
├── requirements.txt
├── .gitignore                         # Excludes data/, *.csv, *.xlsx, *.pbix
├── assets/
│   ├── 01_traffic_overview_trends.png
│   ├── 02_congestion_road_performance.png
│   ├── 03_safety_environment_smart_city.png
│   ├── dashboard_preview.pdf
│   └── README.md
└── notebooks/
    └── 01_exploratory_data_analysis.ipynb
```

To run the notebook locally with your own copy of the dataset:
```bash
pip install -r requirements.txt
# Place bangalore_traffic_dataset.csv in data/
jupyter notebook notebooks/
```
