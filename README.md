
# NYC Motor Vehicle Collisions: Power BI Executive Dashboard

An executive briefing and interactive Power BI dashboard built from 383,283 New York City collision records (2 January 2022 to 18 May 2026). It is designed for a city leadership audience and answers three questions: **is road safety improving, when and where is the risk highest, and what should be done about it?**

![Dashboard](Dashboard.png)

## Key findings

- **Fewer collisions, more severe ones.** From 2022 to 2025, annual collisions fell about 11% while casualties rose about 5%. Casualties per collision went from 0.50 to 0.58.
- **Early 2026 shows improvement.** Casualties from 1 January to 18 May are about 12% lower than the same period in 2025, on nearly identical collision volume.
- **The evening is the danger window.** 15:00 to 22:00 holds 41% of collisions but 45% of casualties. Severity peaks at 21:00.
- **Two-wheelers are the most vulnerable.** Bikes, e-bikes, mopeds and e-scooters are 3.7% of collisions but 6.4% of casualties, at about 0.95 casualties per collision compared with 0.53 for cars.
- **Intersection violations are costly.** Failure to yield and traffic-control violations cause 9.7% of collisions but 15.5% of casualties.
- **Brooklyn and Queens carry the burden.** Together they account for 63% of casualties where the borough is known.

## What is in this repository

| File | Description |
|---|---|
| `NYC_Collision_Mayor_Briefing_v2.pbix` | The Power BI report (2 pages) |
| `NYC_Collision_Executive_Briefing.docx` | A 4-page written executive briefing with charts and recommended actions |
| `dashboard.png` | Screenshot of the main dashboard page |

## Dashboard pages

1. **Mayor's Briefing.** KPI cards (collisions, casualties, casualties per collision), year and borough filters, trend by year, hourly pattern with the evening peak highlighted, casualties by borough, severity by vehicle type and casualties by cause.
2. **Timing & Location.** A day-by-hour heatmap, collisions by hour for each borough, and casualties by month of year.

## Recommended actions (from the briefing)

1. Target enforcement and signal-timing reviews at the 15:00 to 22:00 window.
2. Prioritise intersection fixes where failure-to-yield and signal violations cluster.
3. Extend protection for bike, e-bike, moped and e-scooter riders, and set a casualty target for them.
4. Review design and speed management on the highway corridors with the most casualties, such as the Belt Parkway, the Long Island Expressway and the BQE.
5. Close data gaps by requiring borough, cause and street at report entry.

## Data

- **Source:** NYC motor vehicle collision data. *(https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95/about_data)*
- **Fields used:** collision ID, timestamp, borough, street names, total casualties, primary cause, primary vehicle, and derived year, month, hour and day of week.
- The raw CSV is not included because of its size. The data is already imported into the `.pbix` file.

## Tools

- **Power BI Desktop** for the report and visuals
- **Python** (pandas, matplotlib) for data profiling and the written briefing charts

## How to open

1. Download `NYC_Collision_Mayor_Briefing_v2.pbix`.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free for Windows).
3. Use the Year and Borough dropdowns to filter the visuals.

## Limitations

- The casualty field combines injuries and deaths, so fatalities cannot be reported separately.
- 25% of collisions have no borough, 25% have an unspecified cause and 30% have no street. Borough rankings exclude the unknown-borough records.
- 2026 covers only 1 January to 18 May, so it is compared with the same dates in 2025.
- Rising casualties per collision may partly reflect fewer minor collisions being reported, not only more severe crashes.
- In the heatmap, days of the week sort alphabetically rather than Monday to Sunday.

## Author

**Ye Naung** · [LinkedIn](https://www.linkedin.com/ye-naung-khant/) · [GitHub](https://github.com/YeNaung16)
