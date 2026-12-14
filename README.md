# India Air Quality Intelligence Dashboard (CPCB)

An interactive three-page Power BI analytics solution analyzing Central Pollution Control Board (CPCB) air quality monitoring data across India. The dashboard tracks monitoring coverage, pollutant concentrations, dominant pollutants, and station-level air quality patterns from national benchmarks down to individual stations.

---

## 1. Project Overview

Air pollution monitoring requires both macro-level visibility across states and granular inspection at the city and station levels. This project integrates data preparation in **Microsoft Excel** and **Power Query** with a **Star / Galaxy Schema** data model in **Power BI** to deliver a cohesive, three-page analytical experience:

1. **National Overview** — Monitoring network footprint, state-wise coverage, and national pollutant benchmarks.
2. **Pollutant Analysis** — Cross-pollutant distributions, city-level pollutant mixes, and dominant pollutant concentration patterns.
3. **State & City Deep Dive** — Granular state, city, and individual station inspection powered by drill-through and raw station-grain scatter and tabular views.

---

## 2. Business Objectives

* **Monitor Network Coverage:** Track active monitoring stations, states/UTs covered, and cities in scope across India.
* **Compare Pollutant Severity:** Evaluate national and regional concentration levels across key pollutants (`PM2.5`, `PM10`, `NO2`, `SO2`, `CO`, `OZONE`, `NH3`).
* **Identify Dominant Pollutants:** Highlight which pollutants drive air quality conditions across states, cities, and individual stations.
* **Enable Multi-Level Drill-Down:** Connect national summaries with city-level comparisons and unaggregated station-level readings without distortion from missing values.

---

## 3. Data Sources & Preparation (Excel & Power Query)

### Data Sources
* **CPCB Air Quality Dataset (`aq_db`):** Long-format station monitoring records containing `state`, `city`, `station`, `latitude`, `longitude`, `pollutant_id`, `pollutant_min`, `pollutant_max`, `pollutant_avg`, and `last_update`.
* **Wide Station Table (`Station wide`):** Pivoted station-level dataset with individual pollutant columns (`PM2.5`, `PM10`, `NO2`, `SO2`, `CO`, `OZONE`, `NH3`) and `Dominant Pollutant`.

### Data Preparation Steps
* **Microsoft Excel:**
  * Inspected raw monitoring exports, standardized text casing and whitespace across state, city, and station names, and structured station-level wide tables alongside dominant pollutant classifications.
  * Verified coordinate formatting (`latitude`, `longitude`) and flagged stations lacking valid readings as `"No Data"`.
* **Power Query (Power BI):**
  * Promoted headers, enforced accurate numeric, text, geographic, and date/time data types, and standardized column naming.
  * Handled missing pollutant readings cleanly so blank observations do not skew averages or station counts.
  * Separated lookup dimensions (`Geographic_Details`, `Monitoring_Station`, `Pollutant_Details`) from fact tables (`aq_db`, `Station wide`).

---

## 4. Data Modeling

A **Star / Galaxy Schema Model** was implemented for efficient air quality analysis:

* **Fact Tables:**
  * `aq_db` (long-format pollutant observations)
  * `Station wide` (wide-format station-level readings)
* **Dimension Tables:**
  * `Geographic_Details`, `Monitoring_Station`, `Pollutant_Details`
* **Measures Table:**
  * `measure` (centralized DAX measures such as `Active Monitoring Station`)
* **Relationships:**
  * One-to-Many (`1:*`) relationships established using `city`, `station`, and `pollutant_id` as keys
* **Ensures:**
  * Faster query performance
  * Accurate aggregations without double-counting
  * Scalable, modular design

---

## 5. Dashboard Architecture & Visuals

### Cross-Page Navigation
Users navigate across the three pages—**National Overview**, **Pollutant Analysis**, and **State & City Deep Dive**—using Power BI's built-in report page navigation and drill-through support rather than custom on-canvas navigation buttons, while Page 3 supports drill-through return to the originating view.

---

### Page 1: National Overview

![National Overview Dashboard](main%20project%20images/mp%201.png)

* **KPI Cards:** `Active Monitoring Stations`, `Cities in Scope`, `States / UTs Covered`, `Top Dominant Pollutant`
* **Visuals & Slicers:**
  * **Geographic Map — Monitoring Station Distribution:** Plots monitoring stations by `latitude` and `longitude` to highlight spatial density across Indian states and urban hubs.
  * **Bar Chart — Monitoring Stations by State:** Ranks states by active station count to show monitoring infrastructure concentration.
  * **Column / Bar Chart — Average Pollutant Concentration by Pollutant Type:** Compares overall mean concentrations across `PM2.5`, `PM10`, `NO2`, `SO2`, `CO`, `OZONE`, and `NH3`.
  * **Slicers (`State`, `Pollutant`):** Filters national KPIs and geographic distribution dynamically.

---

### Page 2: Pollutant Analysis

![Pollutant Analysis Dashboard](main%20project%20images/mp%202.png)

* **KPI Cards:** `Average PM2.5`, `Average PM10`, `Dominant Pollutant Share`, `Pollutants Tracked`
* **Visuals & Slicers:**
  * **100% Stacked Bar Chart — Dominant Pollutant Mix by City:** Displays the percentage breakdown of monitoring stations led by each `Dominant Pollutant` across cities (with `"No Data"` filtered out at the visual level).
  * **Clustered Bar / Column Chart — City-Level Pollutant Comparison:** Compares average pollutant concentrations across cities using `Average` aggregation for multi-station comparability.
  * **Donut / Breakdown Visual — Overall Dominant Pollutant Distribution:** Summarizes the share of stations dominated by each pollutant category across the network.
  * **Drill-Through & Slicers (`State`, `City`, `Dominant Pollutant`):** Enables users to slice pollutant patterns and drill through directly into **State & City Deep Dive**.

---

### Page 3: State & City Deep Dive

![State and City Deep Dive Dashboard](main%20project%20images/mp%203.png)

* **KPI Cards:** `Selected State / City Stations`, `Station Max PM2.5`, `Station Max PM10`, `Top Dominant Pollutant`
* **Visuals & Slicers:**
  * **Scatter / Dot Plot — Station PM2.5 vs. PM10:** Plots raw, unaggregated (`Don't summarize`) station-level `PM10` (X-axis) against `PM2.5` (Y-axis), color-coded by `Dominant Pollutant` with `station` and `city` tooltips.
  * **Detailed Station Matrix / Table:** Lists individual monitoring stations with raw pollutant readings (`PM2.5`, `PM10`, `NO2`, `SO2`, `CO`, `OZONE`, `NH3`) and `Dominant Pollutant` without summarization.
  * **State & City Comparison Bars:** Breaks down local pollutant concentrations across stations within the selected state or city.
  * **Slicers (`State`, `City`, `Dominant Pollutant`) & Drill-Through Filter:** Supports targeted local exploration and seamless return to the originating page.

---

## 6. Key Insights

* **Particulate Matter Dominance:** `PM2.5` and `PM10` consistently represent the primary dominant pollutants across major urban and industrial monitoring stations.
* **Strong PM2.5–PM10 Correlation:** Station-level scatter analysis reveals a clear positive relationship between `PM10` and `PM2.5` concentrations, helping isolate stations experiencing severe particulate spikes.
* **Uneven Geographic Coverage:** Monitoring stations are heavily concentrated in major metropolitan regions and industrial states, while smaller states and Tier-2/Tier-3 cities have sparser station density.
* **Importance of Aggregation Discipline:** Keeping station-level visuals unaggregated (`Don't summarize`) while using `Average` for city comparisons prevents multi-station totals from inflating pollution severity.

---

## 7. Tools & Technologies

* **Microsoft Excel:** Initial data cleaning, standardization, and wide-format station structuring.
* **Power Query (M):** Data type enforcement, missing value handling, and dimension/fact table shaping.
* **Power BI Desktop:** Star/Galaxy schema modeling, DAX measures, multi-page report design, and drill-through navigation.

---

## 8. Conclusion

The India Air Quality Intelligence Dashboard demonstrates how data-driven insights can enhance understanding of air pollution patterns across national, pollutant, and station-level dimensions.

Key takeaways:
* Particulate matter (`PM2.5` and `PM10`) consistently drives elevated pollution levels and dominance across major urban centers.
* Multi-page navigation and drill-through workflows connect high-level national coverage with granular state, city, and station-level readings.
* Strict data hygiene, proper aggregation rules, and clean modeling prevent distortion from missing or unaggregated station values.

This project highlights the power of Excel and Power BI in transforming raw environmental monitoring data into clear, actionable insights, enabling informed air quality assessment and decision-making.
