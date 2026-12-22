# Thailand Provincial Tourism Analytics
### Tourism Performance, Seasonal Trends & Climate Analysis (2024–2025)

An interactive Tableau dashboard system designed to support tourism performance monitoring and seasonal planning across Thailand's provinces.

The project integrates provincial tourism statistics with rainfall and temperature data to examine tourism revenue, visitor composition, occupancy, and seasonal demand patterns. It provides a nationwide view across 77 provinces, with a focused six-province Andaman Coast case study demonstrating how the analysis can support regional tourism planning.

The project is developed in the context of the Tourism Authority of Thailand's (TAT) 2027 strategic direction, **Value Over Volume**, which emphasizes tourism value and a more balanced distribution of tourism activity between major and emerging destinations.

**[Explore the Interactive Tableau Dashboards](https://public.tableau.com/views/ThailandProvincialTourismIntelligence/Dashboard1-ExecutiveScorecard?:language=en-GB&:display_count=n&:origin=viz_share_link)**

---

## 1. Business Context & Problem

Tourism performance is often evaluated through visitor numbers, but visitor volume alone does not explain how much economic value tourism generates or how that value is distributed across provinces.

Provincial tourism authorities also need to understand seasonal demand changes and differences between destinations. However, tourism statistics and climate observations are maintained in separate datasets, making it difficult to examine these patterns together.

This project brings tourism and climate information into an interactive dashboard system to support two related needs:

- **Tourism performance monitoring:** Understand visitor volume, tourism revenue, occupancy, visitor composition, and provincial performance.
- **Seasonal and climate analysis:** Investigate monthly demand changes, year-over-year patterns, and how rainfall and temperature coincide with tourism activity.

The analysis is positioned within TAT's 2027 *Value Over Volume* strategic direction, including its 60:40 target distribution between major and emerging destinations. The 2024–2025 data serves as a historical baseline for examining provincial performance, rather than an assessment of whether the 2027 targets have been achieved.

## 2. Project Objectives & Analytical Questions

The project aims to provide a broader understanding of provincial tourism performance and seasonal demand through the following questions:

1. **Tourism performance:** How do visitor volume, tourism revenue, occupancy, and revenue per visitor record vary across provinces?
2. **Revenue distribution:** Which provinces contribute most to tourism revenue, and how concentrated is tourism value?
3. **Visitor composition:** How do domestic and international visitors contribute differently to visitor volume and tourism revenue?
4. **Seasonality:** How do tourism patterns change throughout the year, and which months drive year-over-year gains or declines?
5. **Climate patterns:** How do rainfall and temperature patterns coincide with changes in tourism activity?
6. **Provincial comparison:** How do major tourism contributors and emerging destinations differ in visitor composition, revenue contribution, and seasonal patterns?

## 3. Target Audience

The dashboard system is designed for two user groups within Thailand's Provincial Tourism and Sports Offices.

| Audience | Information needs | Relevant dashboards |
|---|---|---|
| **Provincial Tourism & Sports Officers** | Monitor tourism performance, revenue, occupancy, visitor composition, and provincial benchmarks. | Dashboard 1 — Executive Scorecard |
| **Strategy & Planning Group Officers** | Investigate monthly demand changes, seasonal patterns, climate relationships, and provincial differences. | Dashboards 2 and 3 — Seasonality & Climate Analysis and Provincial Seasonality Comparison |

## 4. Data Sources & Analytical Scope

### Data Sources

| Dataset | Source | Main use |
|---|---|---|
| Provincial Tourism Statistics (2024–2025) | Ministry of Tourism and Sports — Government Data Catalog | Visitors, revenue, occupancy, and provincial tourism performance |
| Spatial Rainfall Data (2024–2025) | Open Government Data of Thailand | Monthly rainfall analysis |
| Provincial Temperature Data (2024–2025) | Open Government Data of Thailand | Temperature and seasonal climate analysis |

### Geographic and Temporal Coverage

| Dimension | Coverage |
|---|---|
| Time period | January 2024 – December 2025 |
| Geographic coverage | 77 provinces across Thailand |
| Data frequency | Monthly |
| Total observations | 1,848 province-month records |
| Regional case study | Six Andaman Coast provinces |

### Andaman Coast Case Study

The six-province comparison provides a focused regional example connected to TAT's major-versus-emerging destination strategy.

| Province group | Provinces |
|---|---|
| **TAT Main Contributors** | Phuket, Krabi, Phang Nga |
| **TAT Emerging Provinces** | Trang, Satun, Ranong |

The case study examines differences in tourism revenue, visitor composition, and seasonal patterns among neighboring destinations. It demonstrates the application of the dashboards to regional analysis; the dashboard system itself remains available for exploring other provinces across Thailand.

## 5. Dashboard Overview

The project consists of three interactive Tableau dashboards, progressing from nationwide performance monitoring to more detailed seasonal and provincial comparisons.

### Dashboard 1 — Executive Scorecard
*Tourism Performance Overview*

![Executive Scorecard](./images/Dashboard1_Executive_Scorecard.png)

Provides a nationwide overview of tourism performance and provincial economic contribution.

**Key analytical views**
- Total visitor records, tourism revenue, and occupancy rate.
- Revenue per visitor record.
- Provincial tourism revenue distribution and rankings.
- Year-over-year provincial performance.
- Domestic and international visitor composition.
- Comparison of visitor share and revenue contribution.

**Questions addressed**
- How is tourism performing across Thailand's provinces?
- Which provinces contribute most to tourism revenue?
- Do domestic and international visitors contribute differently to visitor volume and revenue?
- Where are the major provincial performance gaps?

**Purpose:** Support management-level performance monitoring, provincial benchmarking, and identification of revenue concentration.

### Dashboard 2 — Seasonality & Climate Analysis
*Monthly Tourism and Weather Patterns*

![Seasonality and Climate Analysis](./images/Dashboard2_Seasonality_and_Climate_Analysis.png)

Explores monthly tourism patterns alongside environmental conditions for selected provinces.

**Key analytical views**
- Monthly tourism trends.
- Domestic and international visitor patterns.
- Year-over-year monthly comparisons.
- Rainfall and temperature patterns.
- Tourism and climate comparisons.

**Questions addressed**
- Which months experience stronger or weaker tourism demand?
- How do monthly tourism patterns differ between 2024 and 2025?
- How do rainfall and temperature patterns coincide with changes in tourism activity?
- Do major and emerging destinations show different seasonal patterns?

**Purpose:** Help Strategy and Planning officers investigate seasonal demand changes and explore climate-related patterns in provincial tourism activity.

### Dashboard 3 — Provincial Seasonality Comparison
*Comparing Provincial Tourism Patterns*

![Provincial Seasonality Comparison](./images/Dashboard3_Provincial_Seasonality_Comparison.png)

Provides a comparative view of monthly tourism performance across selected provinces, with a focused comparison of Satun, Trang, and Ranong.

**Key analytical views**
- Monthly visitor trends.
- Tourism revenue comparisons.
- Occupancy rate patterns.
- Differences in seasonal peaks, declines, and recovery periods.

**Questions addressed**
- Do neighboring provinces experience similar seasonal patterns?
- Which months contribute to provincial gains or declines?
- How do occupancy patterns differ between destinations?
- Is a seasonal decline shared across the region or specific to an individual province?

**Purpose:** Help planning officers identify province-specific seasonal differences and understand why neighboring destinations may require different tourism planning approaches.

## 6. Key Findings

The following findings are based on the 2024–2025 analysis presented in the project.

### 1. Visitor Growth Did Not Translate into Revenue Growth

In 2025, Thailand's provincial visitor records increased by **1.40%**, while total tourism revenue declined by **0.68%** compared with 2024.

This highlights why tourism performance should be assessed through economic value and visitor composition, rather than visitor volume alone.

### 2. Tourism Revenue Is Concentrated in a Small Number of Provinces

Bangkok, Phuket, and Chonburi together accounted for **62.6% of total tourism revenue** across the two-year analysis, generated from approximately 200.09 million visitor records.

Their combined revenue per visitor record was approximately 2.2 times the national average, illustrating the concentration of tourism value in major destinations.

### 3. Main Contributors and Emerging Provinces Have Different Visitor Profiles

The six-province Andaman Coast comparison reveals a difference in visitor composition:

- Main Contributors — Phuket, Krabi, and Phang Nga — are more dependent on international tourism.
- Emerging Provinces — Trang, Satun, and Ranong — have stronger domestic visitor contributions.

The findings suggest that tourism planning should account for the economic and visitor profiles of individual destinations.

### 4. Seasonal Patterns Differ Even Between Neighboring Provinces

The comparison of Satun, Trang, and Ranong reveals that neighboring destinations do not necessarily experience the same seasonal patterns.

Satun and Trang show broadly similar seasonal shapes, while Ranong has relatively stable occupancy patterns. Trang also experiences a sharper occupancy decline than the other two provinces during some months.

This demonstrates the value of examining provincial patterns individually rather than relying only on regional averages.

## 7. Strategic Implications

The analysis provides a basis for more targeted provincial tourism planning.

Potential applications include:

- **Performance monitoring:** Track tourism revenue, occupancy, and visitor composition alongside visitor volume.
- **Revenue strategy:** Identify opportunities to increase tourism value rather than focusing exclusively on visitor growth.
- **Seasonal planning:** Identify province-specific off-peak periods for targeted promotional activities and events.
- **Visitor-market strategy:** Consider the different roles of domestic and international visitors in each destination.
- **Regional coordination:** Explore connections between major destinations and emerging neighboring provinces.

These are potential planning applications derived from the analysis, not outcomes from tested tourism interventions.

## 8. Data Preparation & Methodology

The project combines tourism and environmental datasets into a monthly provincial dataset for comparative analysis and Tableau visualization.

The analytical process includes:

1. Preparing and consolidating provincial tourism and climate datasets.
2. Reviewing and handling incomplete observations.
3. Comparing year-over-year tourism performance.
4. Calculating and comparing revenue contribution and revenue per visitor record.
5. Examining domestic and international visitor composition.
6. Analyzing monthly tourism and climate patterns.
7. Building interactive dashboards for nationwide monitoring and provincial exploration.

The analysis uses descriptive and comparative methods. Climate relationships are interpreted as observed seasonal associations, not proof that weather directly causes tourism changes.

## 9. Limitations & Future Improvements

- **Historical coverage:** The analysis covers two years of monthly observations, which is useful for recent comparisons but insufficient to establish long-term tourism trends.
- **Visitor records:** Visitor totals represent sums of province-month records, not deduplicated unique tourists.
- **Revenue per visitor record:** This indicator does not measure individual tourist spending or account for length of stay.
- **Climate relationships:** Rainfall and temperature comparisons do not establish direct causation. Holidays, festivals, transport accessibility, and other factors may also influence tourism demand.
- **Incomplete climate observations:** Some temperature observations remain missing and are documented in the prepared dataset.

Potential future improvements include incorporating length-of-stay data, tourist expenditure categories, festival calendars, and additional years of observations to investigate tourism value and seasonal demand in greater depth.

### Understanding the Limits of Tourism Value

Tourism value is multidimensional and can vary depending on each province's economic structure, priorities, and local context. While this project examines tourism performance through visitor records, revenue, occupancy, and seasonal patterns, these indicators do not capture the full picture. Other dimensions such as visitor spending behavior, local economic benefits, employment, environmental impact, and destination sustainability are not covered by the available dataset. Therefore, the findings should be interpreted as an analysis of tourism performance based on available indicators, rather than a comprehensive measurement of tourism value.

## 10. Tools & Technologies

- **Tableau Desktop:** Interactive dashboard development, calculated indicators, filters, and data visualization.
- **Tableau Public:** Publishing and sharing interactive dashboards.
- **Microsoft Excel:** Data preparation, consolidation, and review.

## 11. Repository Structure

```text
thailand-tourism-value-analytics/
├── data/
│   └── Cleaned_Data.xlsx
├── images/
│   ├── Dashboard1_Executive_Scorecard.png
│   ├── Dashboard2_Seasonality_and_Climate_Analysis.png
│   └── Dashboard3_Provincial_Seasonality_Comparison.png
├── slides/
│   └── Thailand Tourism.pdf
├── tableau/
│   └── Thailand_Provincial_Tourism_Intelligence.twb
└── README.md
```

## 12. References

### Tourism and Climate Data

1. **Provincial Tourism Statistics (2024–2025)** — Government Data Catalog of Thailand, Ministry of Tourism and Sports (MOTS).  
   [Access dataset](https://gdcatalog.go.th/dataset/gdpublish-dataset-21-014)

2. **Spatial Rainfall Data (2024–2025)** — Open Government Data of Thailand.  
   [Access dataset](https://data.go.th/en/dataset/spatial-rain)

3. **Provincial Temperature Data (2024–2025)** — Open Government Data of Thailand.  
   [Access dataset](https://data.go.th/en/dataset/temperature3)

### Strategic Reference

4. **TAT 2027 Strategic Direction — Value Over Volume** — Tourism Authority of Thailand (TAT) Newsroom.  
   [Read the strategic announcement](https://www.tatnews.org/2026/11/tat-unveils-2027-value-over-volume-strategy-at-wtm-london/)

---

**Project Context:** Collaborative data visualization project focused on integrating tourism performance and climate information to support provincial tourism monitoring, benchmarking, and seasonal planning.
