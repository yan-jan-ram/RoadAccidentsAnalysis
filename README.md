![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Built with](https://img.shields.io/badge/Built%20with-Power%20BI-yellow)
![ETL](https://img.shields.io/badge/ETL-Power%20Query-blue)
![Measures](https://img.shields.io/badge/Measures-DAX-purple)
![Dataset](https://img.shields.io/badge/Dataset-3M%2B%20Records-orange)

# Road Accident Analysis — Casualty, Vehicle & Road Safety Insights

**Short summary:**  
Power BI project analysing road accident patterns, casualty distribution, vehicle involvement, road conditions, geographical trends and year-over-year performance using a dataset containing over 3 million accident records.

Power Query was used for data preparation and transformation, while Power BI handled data modelling, DAX calculations, time intelligence and interactive visualizations.

---

## Business Objective

Help road safety authorities and decision-makers understand:

- Overall accident and casualty trends.
- Casualty distribution across different vehicle categories.
- Road types and conditions associated with casualties.
- Geographical distribution of road accidents.
- Urban versus rural casualty patterns.
- Daytime versus nighttime casualty distribution.
- Year-over-year changes in accidents and casualties.

The analysis supports data-driven decision-making such as:

- Identifying high-risk vehicle categories.
- Monitoring accident severity and casualty trends.
- Understanding geographical accident concentrations.
- Comparing current-year and previous-year performance.
- Identifying road conditions and environments associated with higher casualty counts.

---

## Tech Stack

| Component | Usage |
|---|---|
| Power BI Desktop | Data modelling, dashboards and visualizations |
| Power Query | Data cleaning and transformation |
| DAX | Measures, KPIs and time-intelligence calculations |
| Power BI Maps | Geographical accident distribution |
| GitHub | Documentation and project hosting |

---

## Dataset Overview

The project uses a road accident dataset containing approximately **3,077,973 records**.

The dataset includes accident-level information covering dates, severity, casualties, vehicle categories, road conditions, geographical coordinates and environmental conditions.

### Primary fact table:

```text
Accident Data
```

### Key attributes include:

| Category | Attributes |
|---|---|
| Accident Information | Accident_Index, Accident Date, Accident_Severity |
| Casualty Information | Number_of_Casualties |
| Vehicle Information | Vehicle_Type, Number_of_Vehicles, Vehicle_Group |
| Road Information | Road_Type, Road_Surface_Conditions, Carriageway_Hazards |
| Junction Information | Junction_Control, Junction_Detail |
| Environmental Information | Weather_Conditions, Light_Conditions |
| Geographical Information | Latitude, Longitude, Local_Authority_(District) |
| Time Information | Day_of_Week, Time, Year |

---

## Data Preparation & Modelling

### Data Cleaning

Power Query within Power BI was used for data preparation and transformation.

The dataset was prepared within Power BI before developing the analytical model and dashboards.

### Data Model

The project uses a fact table supported by a dedicated calendar table and a separate measures table.

#### Primary fact table:

```text
Accident Data
```

#### Dimension table:

```text
Calendar
```

#### Measures table:

```text
Measures Table
```

#### Structure

![Data Model](Screenshots/DataModeling.png)

The Calendar table is connected to the Accident Data table through a one-to-many relationship, enabling time-based calculations and year-over-year comparisons.

The Measures Table is maintained separately to organize DAX calculations.

---

## Key Performance Indicators

The dashboard tracks the following KPIs:

| KPI | Description |
|---|---|
| Total CY Casualties | Total casualties in the current year |
| Total CY Accidents | Distinct accident count in the current year |
| CY Fatal Casualties | Casualties classified as fatal |
| CY Serious Casualties | Casualties classified as serious |
| CY Slight Casualties | Casualties classified as slight |
| YoY Accidents | Percentage change in accidents compared with the previous year |
| YoY Casualties | Percentage change in casualties compared with the previous year |

---

## Key Insights & Findings

### 1. Overall Accident Performance

- The dashboard reports approximately **195.7K casualties** in the current year.
- Total current-year accidents stand at approximately **144.4K**.
- Fatal casualties account for approximately **2.9K**.
- Serious casualties account for approximately **27K**.
- Slight casualties represent the largest severity category, with approximately **165.8K**.
- Both accidents and casualties show a decline compared with the previous year.

### 2. Vehicle Type Analysis

- Cars account for approximately **156K casualties**, representing the largest vehicle category.
- Public transport accounts for approximately **22K casualties**.
- Bikes contribute approximately **16K casualties**.
- Other vehicle categories account for approximately **2K casualties**.

### 3. Road Type Analysis

- Single carriageway roads account for approximately **145K casualties**.
- Dual carriageways contribute approximately **32K casualties**.
- Roundabouts account for approximately **13K casualties**.
- One-way streets and slip roads contribute approximately **3K casualties each**.

### 4. Geographical & Urban/Rural Analysis

- Urban areas account for **61.95%** of total casualties.
- Rural areas contribute **38.05%**.
- The geographical map provides a visual representation of accident locations across the United Kingdom.

### 5. Day/Night Analysis

- Daytime accounts for **73.84%** of casualties.
- Nighttime accounts for **26.16%**.
- The distribution highlights a higher proportion of casualties during daylight hours.

### 6. Year-over-Year Performance

- Total accidents decreased by approximately **11.7%** compared with the previous year.
- Total casualties decreased by approximately **11.9%**.
- Fatal casualties recorded the largest percentage decline among the displayed severity KPIs, at approximately **33.3%**.
- Serious casualties decreased by approximately **16.2%**.
- Slight casualties decreased by approximately **10.6%**.

---

## DAX Measures

The project uses DAX measures to calculate current-year and previous-year accident and casualty metrics, along with year-over-year performance indicators.

### 1. Current Year Accidents

Calculates the year-to-date distinct accident count.

```DAX
Current Year Accidents =
TOTALYTD(
    DISTINCTCOUNT('Accident Data'[Accident_Index]),
    'Calendar'[Date]
)
```

### 2. Current Year Casualties

Calculates the year-to-date total number of casualties.

```DAX
Current Year Casualties =
TOTALYTD(
    SUM('Accident Data'[Number_of_Casualties]),
    'Calendar'[Date]
)
```

### 3. Previous Year Accidents

Calculates the previous year's distinct accident count for the corresponding date period.

```DAX
Previous Year Accidents =
CALCULATE(
    DISTINCTCOUNT('Accident Data'[Accident_Index]),
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### 4. Previous Year Casualties

Calculates the previous year's total casualties for the corresponding date period.

```DAX
Previous Year Casualties =
CALCULATE(
    SUM('Accident Data'[Number_of_Casualties]),
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### 5. Year-over-Year Accidents

Calculates the percentage change in accidents compared with the previous year.

```DAX
YoY Accidents =
(
    [Current Year Accidents] - [Previous Year Accidents]
)
/
[Previous Year Accidents]
```

### 6. Year-over-Year Accidents Display

Displays the year-over-year accident percentage with dynamic upward and downward indicators.

```DAX
YoY Accidents Display =
VAR yoy = [YoY Accidents]
RETURN
SWITCH(
    TRUE(),
    yoy > 0,
        UNICHAR(9650) & " " & FORMAT(yoy, "0.0%"),
    yoy < 0,
        UNICHAR(9660) & " " & FORMAT(ABS(yoy), "0.0%"),
    UNICHAR(8212) & " 0.0%"
)
```

### 7. Year-over-Year Casualties

Calculates the percentage change in casualties compared with the previous year.

```DAX
YoY Casualties =
(
    [Current Year Casualties] - [Previous Year Casualties]
)
/
[Previous Year Casualties]
```

### 8. Year-over-Year Casualties Display

Displays the year-over-year casualty percentage with dynamic upward and downward indicators.

```DAX
YoY Casualties Display =
VAR yoy = [YoY Casualties]
RETURN
SWITCH(
    TRUE(),
    yoy > 0,
        UNICHAR(9650) & " " & FORMAT(yoy, "0.0%"),
    yoy < 0,
        UNICHAR(9660) & " " & FORMAT(ABS(yoy), "0.0%"),
    UNICHAR(8212) & " 0.0%"
)
```

---

## Key Dashboards / Screenshots

The Power BI dashboard provides a consolidated view of road accident performance through multiple analytical visualizations.

### 1. Overall Dashboard

![Road Accident Dashboard](Screenshots/Overall.png)

#### Shows key performance indicators:

- Total Current Year Casualties
- Total Current Year Accidents
- Fatal Casualties
- Serious Casualties
- Slight Casualties
- Year-over-Year Performance
- Road Surface and Weather Condition Filters

### 2. Vehicle Type Analysis

![Vehicle Type Casualties](Screenshots/VehicleTypeCasualties.png)

#### Highlights:

- Casualties by Vehicle Type
- Car Casualties
- Bike Casualties
- Public Transport Casualties
- Other Vehicle Casualties

### 3. Road Type Analysis

![Road Type Analysis](Screenshots/RoadType.png)

#### Focus areas:

- Casualties by Road Type
- Single Carriageway
- Dual Carriageway
- Roundabouts
- One-Way Streets
- Slip Roads

### 4. Monthly Trend Analysis

![Monthly Casualty Trend](Screenshots/MonthlyTrend.png)

#### Key analysis:

- Current Year vs Previous Year Casualties
- Monthly Casualty Distribution
- Year-over-Year Comparison
- Monthly Accident Trend Patterns

### 5. Geographical Analysis

![Casualties by Location](Screenshots/Location.png)

#### Insights:

- Geographical Distribution of Casualties
- Accident Locations Across the United Kingdom
- Spatial Accident Patterns
- Location-Based Analysis

### 6. Urban/Rural Analysis

![Urban Rural Analysis](Screenshots/UrbanRural.png)

#### Highlights:

- Urban Casualty Percentage
- Rural Casualty Percentage
- Urban vs Rural Distribution

### 7. Day/Night Analysis

![Day Night Analysis](Screenshots/DayNight.png)

#### Focus areas:

- Daytime Casualty Distribution
- Nighttime Casualty Distribution
- Comparison of Day and Night Casualties

---

## Project Structure

```text
Road-Accident-Analysis
│
├── README.md
│
├── data
│   └── accident_data.csv
│
├── powerbi
│   └── Road-Accident-Analysis.pbix
│
├── screenshots
│   ├── Overall.webp
│   ├── DataModeling.webp
│   ├── VehicleTypeCasualties.webp
│   ├── RoadType.webp
│   ├── MonthlyTrend.webp
│   ├── Location.webp
│   ├── UrbanRural.webp
│   ├── DayNight.webp
│   └── Screenshot (686).png
│
└── docs
    └── project_notes.md
```

---

## Future Improvements

#### Possible extensions:

- Develop accident severity analysis across different road conditions.
- Implement time-based analysis for peak accident hours.
- Analyse accident patterns across different weather conditions.
- Introduce geographical hotspot identification.
- Develop more detailed accident severity KPIs.
- Explore additional factors influencing accident frequency and casualty distribution.

---

#### Author

Janakiram Yandapalli

#### LinkedIn

www.linkedin.com/in/janaki-ram-yandapalli

#### GitHub

https://github.com/yan-jan-ram
