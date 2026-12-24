# Rochester and Buffalo Crime Analytics

A Power BI portfolio project by **Daniel Shiferaw** that examines changes in reported offenses across two New York cities.

[View the portfolio brief](Daniel_Shiferaw_Crime_Analytics_Portfolio.pdf) · [Download the Power BI project](Rochester_Buffalo_Crime_Application_Package.zip) · [View the report home page](Report_Home.jpg)

## Background

Citywide totals can hide shifts in which offenses are being reported and where those reports are concentrated. I built this report to move from a citywide trend to the offense groups behind it, then to the patrol sections and districts where the reports were recorded.

## Questions I wanted to answer

1. Which offense groups account for the long-term decline in reported volume?
2. Do the one-, two-, and five-year comparisons tell the same story for each city?
3. Which groups drive the change in a matched year-to-date window, and where should a reviewer look next?

## Key findings

| Finding | Evidence in the saved report |
| --- | --- |
| Reported volume declined over the long term, with a large decline in burglary. | Combined annual records fell from **33,747 in 2011 to 19,392 in 2021 (42.5%)**. Burglary fell from **7,914 to 2,306 (70.9%)**. |
| Vehicle offenses broke from the long-term pattern. | Combined vehicle offense records rose from **1,527 in 2019 to 2,746 in 2021 (+79.8%)**. The offense-mix chart shows a further spike around 2023. |
| A recent decline can coexist with a higher multi-year baseline. | The two cities recorded **10,170 larceny/theft reports in 2025**, down **6.0%** from 2024 and **10.0%** from 2023. Buffalo recorded **6,299**, down **6.9%** from 2024 but up **12.4%** from 2020. |
| Vehicle offenses recorded the largest absolute decline among named groups in the YTD snapshot. | The YTD cards show **14,520 versus 16,711 reports**, down **2,191 (13.1%)**. Vehicle offenses fell by **1,183**, and the *Unmapped* offense category added **823** records. Review source labels before interpreting the category shifts. |

## The analysis

### 1. Establish the long-term trend

![Crime Trends dashboard showing the monthly city series and annual offense heatmap](Crime_Trends.jpg)

The snapshot contains **388,861 offense records** and **388,723 reported cases**, with **98.0%** of offense records mapped. The heatmap shows how offense groups contributed to the annual totals. Treat the latest displayed year as partial unless its full reporting window has closed.

### 2. Compare the same offense across different time horizons

![Offense Group Trends dashboard filtered to larceny and theft](Offense_Group_Trends.jpg)

The annual view uses completed calendar years and a shared cutoff across the cities. The Buffalo larceny/theft figures show why the baseline matters. The decline from 2024 looks different against the 2020 baseline.

### 3. Account for the year-to-date change

![Year-over-Year Pulse dashboard showing monthly comparisons and a YTD change breakdown](Year_Over_Year_Pulse.jpg)

The line chart displays the selected months against the same months in the previous year. The KPI cards use the model's shared completed-month cutoff, so the visible **2025** selection on the trend chart does not date the KPI comparison. The breakdown lets a reviewer see which groups contributed to the change and flags records that still need offense classification.

### 4. Drill into geography

![Street Explorer dashboard filtered to Rochester's Goodman patrol section](Street_Explorer.jpg)

The Goodman example shows **45,095 mapped offense records** for the selected reporting area across the available history. The map supports follow-up by area and offense group, while reporting-area counts reflect differences in area size, population, and reporting coverage.

[View the extended reporting-area and offense-mix comparison](Extended_Street_Explorer.jpg)

## Tools and semantic model

![Star schema showing CrimeRecords, four dimensions, and the CrimeMeasures table](Semantic_Model.webp)

**Power Query** retrieves and standardizes records from two public APIs. **Power BI** models offense records in the `CrimeRecords` fact table, with city, month, offense, and patrol dimensions on one-to-many relationships. A dedicated **DAX** measures table holds the record counts, distinct case counts, mapped coverage, and time comparisons. **Azure Maps** supports the geographic drill-down.

Rochester's source covers Part I offenses. Buffalo publishes a broader incident feed. Counts describe records in those feeds, and comparisons are most useful for clearly defined offense groups and matched periods. *Unmapped* in the YTD matrix refers to offense classification. *Mapped Share* describes coordinate coverage.

## Open the report

1. Download and fully extract the project ZIP.
2. Open `Rochester Buffalo Crime.pbip` in Power BI Desktop with both project folders beside it.
3. Select **Refresh** to load the public datasets. If prompted for source credentials, choose **Anonymous**.

## Data sources

1. [Rochester Police Department Part I Crime layer](https://maps.cityofrochester.gov/arcgis/rest/services/RPD/RPD_Part_I_Crime/FeatureServer/3)
2. [OpenData Buffalo Crime Incidents](https://data.buffalony.gov/Public-Safety/Crime-Incidents/d6g9-xbgu)
