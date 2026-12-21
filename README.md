# Thailand Provincial Tourism Analytics (2024–2025): More Tourists Came. Revenue Still Fell.

[![View Live Dashboard]([https://img.shields.io/badge/Tableau%20Public-View%20Interactive%20Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white](https://public.tableau.com/views/ThailandProvincialTourismIntelligence/Dashboard1-ExecutiveScorecard?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))]

An interactive three-dashboard Tableau case study investigating Thailand's 2024–2025 **volume-versus-value paradox**—where total visitor records rose **+1.40%** while total tourism revenue fell **-0.68%**. Built to support the Tourism Authority of Thailand's (TAT) **2027 Value Over Volume** strategy, the suite moves from a national baseline down to six Andaman Coast provinces to show how weather, visitor mix, and local seasonality shape provincial revenue.

---

## Live Interactive Dashboard

👉 **[Explore the Interactive Dashboards on Tableau Public](https://public.tableau.com/views/ThailandProvincialTourismIntelligence/Dashboard1-ExecutiveScorecard?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

> Use the tabs across the top of the Tableau Public page to switch between **Dashboard 1 (Executive Scorecard)**, **Dashboard 2 (Seasonality & Climate Analysis)**, and **Dashboard 3 (Provincial Seasonality Comparison)**.

---

## Business Problem & Target Users

Tracking arrivals alone hides revenue erosion when high-spending hubs slow down. This toolkit was designed around two real provincial user groups:

| User Group | Primary Dashboard | Core Workflow |
| :--- | :--- | :--- |
| **Provincial Tourism Officer** | Dashboard 1 — *Flag the Gap* | Monitor total visitors, revenue, occupancy, average spend per visitor, and Thai vs. foreign share. |
| **Strategy & Planning Group** | Dashboards 2 & 3 — *Find the Patterns* | Compare monthly rainfall against Thai/foreign demand shifts and benchmark occupancy curves against neighboring provinces. |

---

## Dashboard Suite Overview

### 1. Executive Scorecard (National & Regional Baseline)
Tracks headline KPIs (**712.06M** total visits, **฿5,829B** revenue, **60.60%** average occupancy, **฿8,186** spend/visitor), year-over-year provincial rankings, and Thai vs. foreign revenue and visitor shares.

![Dashboard 1 - Executive Scorecard](./images/dashboard-1-scorecard.png)

### 2. Seasonality & Climate Analysis
Places monthly spatial rainfall (mm) directly beneath monthly Thai vs. foreign demand and 2024 vs. 2025 performance curves for any selected province.

![Dashboard 2 - Seasonality and Climate Analysis](./images/dashboard-2-climate.png)

### 3. Provincial Seasonality Comparison
Benchmarks monthly visitors, revenue, and occupancy rates across selected neighboring provinces side by side to distinguish coast-wide seasonal trends from province-specific dips.

![Dashboard 3 - Provincial Seasonality Comparison](./images/dashboard-3-comparison.png)

---

## Key Findings

* **Revenue Concentration Drives the National Dip:** Thailand's top three hubs—**Bangkok (-4.8%)**, **Phuket (-2.8%)**, and **Chonburi (-1.5%)**—generate **62.6%** of national tourism revenue (**฿3,647B** from **200.09M** visits at **฿18,228/visitor**, 2.2x the national average). When those foreign-led hubs slip, growth in mid-tier peers like Chiang Mai (+5.5%) and Phang Nga (+6.3%) cannot offset the total drop.
* **Andaman Coast Split (TAT Main vs. Emerging):** Across six Andaman provinces (**฿1,505B** revenue, **฿24,931/visitor**—3x the national baseline), Main hubs (Phuket, Krabi, Phang Nga) are heavily foreign-led, while Emerging provinces (Satun, Trang, Ranong) are domestic-led and posted strong YoY growth (**Ranong +15.7%**, **Trang +5.0%**, **Satun +3.2%**).
* **Same Monsoon, Opposite Demand Patterns:** Under similar May–October rainfall (Phuket ~360–500 mm; Ranong >400 mm in June and September), foreign-dependent **Phuket** lagged 2024 from March through September, whereas domestic-led **Ranong** beat 2024 revenue in every single month of 2025.
* **Even Emerging Neighbors Do Not Move Alike:** **Satun** and **Trang** share a similar wave pattern (April peak, November trough, December rebound), but Trang's occupancy plunges much harder (**~70% down to ~47%**). **Ranong**, despite the smallest volume, stays stable all year (**~57–62%** occupancy) and outperforms Trang from June through November.

---

## Strategic Priorities by Province Profile

| Segment | Provinces | Recommended Focus |
| :--- | :--- | :--- |
| **TAT Main Hubs** | Phuket, Krabi, Phang Nga | Protect high foreign spend, monitor rainy-season foreign demand dips, and reduce reliance on a single foreign market. |
| **TAT Emerging** | Satun, Trang, Ranong | Raise spend per visitor (not just volume), target province-specific off-season dips (e.g., Trang's Jun–Nov drop), and build on strong domestic demand while gradually attracting higher-spending visitors. |

---

## Repository Structure

```text
thailand-tourism-value-analytics/
├── data/               # Cleaned datasets / data preparation notes
├── tableau/            # Packaged Tableau workbook (.twbx)
├── slides/             # Case study presentation deck (PDF)
├── images/             # High-resolution PNG exports of Dashboards 1–3
└── README.md           # Project documentation and findings
```

---

## Tools & Data Sources

* **Tools:** Tableau Desktop / Tableau Public *(add Excel, Python, or SQL here if used for preprocessing)*
* **Provincial Tourism Statistics (2024–2025):** [Ministry of Tourism and Sports (MOTS) — GD Catalog](https://gdcatalog.go.th/dataset/gdpublish-dataset-21-014)
* **Spatial Rainfall Data (2024–2025):** [Open Government Data of Thailand (data.go.th)](https://data.go.th/en/dataset/spatial-rain)
* **Provincial Temperature Data (2024–2025):** [Open Government Data of Thailand (data.go.th)](https://data.go.th/en/dataset/temperature3)
* **Strategic Context:** [TAT 2027 "Value Over Volume" Strategy — TAT Newsroom](https://www.tatnews.org/2026/11/tat-unveils-2027-value-over-volume-strategy-at-wtm-london/)

---

## Next Steps & Future Extensions

Combine these dashboards with **length-of-stay metrics**, **local festival calendars**, and **tourist spending categories** to test which provincial off-season campaigns effectively lift hotel occupancy and increase spend per visitor.

---

## Project Context

Developed as a collaborative data visualization case study.
