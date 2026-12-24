# Rochester and Buffalo Crime Analytics

A Power BI project by **Daniel Shiferaw** exploring how reported offenses changed across Rochester and Buffalo, New York.

[View the one-page portfolio brief](Daniel_Shiferaw_Crime_Analytics_Portfolio.pdf) · [Download the Power BI project](Rochester_Buffalo_Crime_Application_Package.zip)

## Background

The two cities publish records through separate public APIs and use different offense labels. I built a common reporting model that lets reviewers explore trends by city, time period, and offense group, with a street-level view for records with usable coordinates.

## Questions I wanted to answer

1. How did reported offenses change over one, two, and five years?
2. Which offense groups account for the most reports in a selected period?
3. Where were reported incidents concentrated?

## Tools I used

**Power Query** to retrieve and standardize records, **Power BI and DAX** to model the data and compare time periods, and **Azure Maps** to explore incident locations.

## The analysis

![Crime Trends dashboard excerpt with Rochester and Buffalo monthly counts and a heatmap by offense group](Crime_Trends_Preview.jpg)

*Saved dashboard excerpt. The findings below describe the visible period in this view.*

| Key finding | What the report shows |
| --- | --- |
| Larceny and theft led the visible offense groups | It was the largest group in each of the nine months shown, from August 2018 through April 2019. |
| Counts fell through early 2019, then increased | Across both cities, monthly reports fell from 2,454 in August 2018 to 1,381 in February 2019, then rose to 1,651 in April 2019. |
| The full trend has recurring peaks | Both series show repeated rises and falls across the historical view. The Year-over-Year Pulse page compares equivalent months to help distinguish recurring patterns from changes over time. |

## What I learned

The reporting scope matters as much as the chart. Rochester publishes Part I offenses in its mapped feed, while Buffalo's incident feed includes a broader range of categories. The report uses comparable time windows and offense filters to support closer comparisons.

## Open the report

1. Download and fully extract the project ZIP using **Extract All** in Windows.
2. Open **Rochester Buffalo Crime.pbip** in Power BI Desktop. Keep both project folders beside it.
3. Select **Refresh** to load the public datasets. If prompted for data source credentials, choose **Anonymous**.
4. Start with **Crime Trends**, then explore **Offense Group Trends**, **Year-over-Year Pulse**, and **Street Explorer**.

## Data sources

1. [Rochester Police Department Part I Crime layer](https://maps.cityofrochester.gov/arcgis/rest/services/RPD/RPD_Part_I_Crime/FeatureServer/3)
2. [OpenData Buffalo Crime Incidents](https://data.buffalony.gov/Public-Safety/Crime-Incidents/d6g9-xbgu)
