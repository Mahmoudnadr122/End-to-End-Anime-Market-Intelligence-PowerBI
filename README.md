# 🌌 AnimeVerse: End-to-End Business Intelligence & Content Analytics
---

[![Architecture diagram of mahmoudnadr122/end-to-end-anime-market-intelligence-powerbi](https://gitdiagram.com/mahmoudnadr122/end-to-end-anime-market-intelligence-powerbi/diagram.png)](https://gitdiagram.com/mahmoudnadr122/end-to-end-anime-market-intelligence-powerbi?utm_source=readme&utm_medium=picture)

[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/mahmoudnadr122/end-to-end-anime-market-intelligence-powerbi?utm_source=readme&utm_medium=badge)

## 📖 Table of Contents 

1. [Chapter 1: Business Goals & Executive Problem Statement](#-chapter-1-business-goals--executive-problem-statement)
2. [Chapter 2: Dataset Overview & Architecture](#-chapter-2-dataset-overview--architecture)
3. [Chapter 3: Data Preprocessing, Cleaning & Feature Engineering (Power Query)](#-chapter-3-data-preprocessing-cleaning--feature-engineering-power-query)
4. [Chapter 4: Enterprise Data Modeling (Star Schema)](#-chapter-4-enterprise-data-modeling-star-schema)
5. [Chapter 5: Analytical Engine & DAX Measures](#-chapter-5-analytical-engine--dax-measures)
6. [Chapter 6: Visual Storytelling, Key Insights & Recommendations](#-chapter-6-visual-storytelling-key-insights--recommendations)
7. [Chapter 7: UI/UX Design System & Color Palette](#-chapter-7-uiux-design-system--color-palette)
8. [Chapter 8: Contact & Portfolio Information](#-chapter-8-contact--portfolio-information)

---

## 🎯 Chapter 1: Business Goals & Executive Problem Statement

In the rapidly expanding global streaming and animation industry, content acquisition teams, production studios, and platform strategists face a critical challenge: **balancing mass audience reach against critical content quality.** 

The **AnimeVerse BI Solution** transforms raw catalog metadata from **10,000+ anime titles** into an interactive, executive-ready decision-support system in **Power BI**.

### Core Business Objectives:
* **Evaluate Adaptation ROI:** Determine which source materials (e.g., *Manga, Light Novels, Originals, Games*) generate the highest audience engagement and critical acclaim.
* **Decouple Popularity from Quality:** Analyze whether massive vote volume guarantees high viewer ratings or if niche titles outperform mainstream hits.
* **Optimize Catalog Mix:** Understand content distribution across age ratings (`PG-13`, `R-17+`, `G`) and runtime formats (`Standard TV`, `Movie`, `Short`) to guide licensing strategies.
* **Lifecycle & Volume Assessment:** Compare episode volume and score consistency between `Currently Airing` and `Finished Airing` series.

---

## 🗂️ Chapter 2: Dataset Overview & Architecture

* **Source File:** `anime.csv`
* **Scale:** 10,000 anime entries spanning multiple decades, studios, and distribution formats.
* **Key Attributes:**
  * **Identifiers & Titles:** `Anime_Id`, `Title`
  * **Performance Metrics:** `Score` (User Rating 1–10), `Votes` (Community Engagement), `Popularity` (Ranking), `Episodes`
  * **Categorical Metadata:** `Source` (Origin material), `Rating` (Age classification), `Status` (Airing lifecycle), `Studios`, `Duration`

---

## 🧹 Chapter 3: Data Preprocessing, Cleaning & Feature Engineering (Power Query)

To ensure high data integrity and optimal memory compression before loading into the analytical engine, a structured ETL pipeline was built in **Power Query (M Language)**:

1. **Text Standardization & Hygiene:**
   * Applied `Text.Trim` and `Text.Clean` across all categorical and title columns to eliminate hidden control characters, leading/trailing spaces, and inconsistent casing.
2. **Missing & Ambiguous Value Handling:**
   * Standardized null, blank, and unverified metadata fields into explicit `"Unknown"` categories across `Source`, `Rating`, and `Studios` to prevent silent data loss in visual aggregations.
3. **Data Type Optimization:**
   * Enforced strict typing (`Int64` for IDs, Votes, and Episodes; `Decimal/Fixed Decimal` for Scores; `Text` for dimension attributes) to maximize VertiPaq compression.
4. **Feature Engineering (M-Code):**
   * **Duration Categorization (`Duration Category`):** Engineered business-friendly runtime segments (`Short`, `Standard TV`, `Movie`, `Other`, `Unknown`) from raw minute strings to enable format-level matrix analysis.
   * **Surrogate Key Generation (`_Id`):** Created clean integer surrogate keys for every dimension table to replace heavy text-based joins.

---

## 🏗️ Chapter 4: Enterprise Data Modeling (Star Schema)

Rather than relying on a flat, single-table structure, the model was architected following **Kimball Star Schema** best practices:

```text
                  +----------------+
                  |   Dim_Studio   |
                  |  (Studio_Id)   |
                  +-------+--------+
                          | 1
                          |
                          | *
+----------------+  1   * +----------------+  *   1  +----------------+
|   Dim_Source   +--------+   Fact_Anime   +---------+   Dim_Rating   |
|  (Source_Id)   |        |  (Core Metrics)|         |  (Rating_Id)   |
+----------------+        +-------+--------+         +----------------+
                                  | *
                                  |
                                  | 1
                          +-------+--------+
                          |   Dim_Status   |
                          |  (Status_Id)   |
                          +----------------+
```

* **Fact Table (`Fact_Anime`):** Stores quantitative metrics (`Score`, `Votes`, `Episodes`, `Duration Mins`) and foreign keys (`Source_Id`, `Rating_Id`, `Status_Id`, `Studio_Id`).
* **Dimension Tables (`Dim_Source`, `Dim_Rating`, `Dim_Status`, `Dim_Studio`):** Normalized lookup tables connected via **One-to-Many (`1:*`)** single-direction relationships for fast slicing and predictable filter propagation.

---

## 📐 Chapter 5: Analytical Engine & DAX Measures

Custom **DAX (Data Analysis Expressions)** measures were engineered to power dynamic KPIs, ratio analyses, and benchmark comparisons:

```dax
// 1. Total Community Engagement
Total Votes = SUM('Fact_Anime'[Votes])

// 2. Catalog Volume
Anime Count = COUNTROWS('Fact_Anime')

// 3. Critical Quality Benchmark
Avg Score = AVERAGE('Fact_Anime'[Score])

// 4. Engagement Efficiency per Title
Avg Votes per Anime = DIVIDE([Total Votes], [Anime Count], 0)

// 5. Series Length & Runtime Metrics
Avg Episodes = AVERAGE('Fact_Anime'[Episodes])
Avg Duration (Mins) = AVERAGE('Fact_Anime'[Duration_Mins])

// 6. Total Content Consumption Footprint
Total Watch Hours = 
SUMX(
    'Fact_Anime',
    DIVIDE('Fact_Anime'[Episodes] * 'Fact_Anime'[Duration_Mins], 60, 0)
)

// 7. Catalog Share % (Matrix Distribution)
Catalog Share % = 
DIVIDE(
    [Anime Count],
    CALCULATE([Anime Count], ALL('Fact_Anime')),
    0
)
```

---

## 📊 Chapter 6: Visual Storytelling, Key Insights & Recommendations

### 1. Source Material Performance (`Line & Clustered Column Chart`)
* **Title:** *Source Material Performance: Manga Leads in Both Reach & Ratings*
* **Key Insight:** **Manga** adaptations dominate total community engagement (**>0.4B votes**) while maintaining the highest average rating (**~7.50**), followed by **Light Novels** and **Original** productions. Niche sources like *Web Novels* achieve strong average scores despite smaller catalog volume.
* **Business Action:** Prioritize proven *Manga* and *Light Novel* IP acquisitions for flagship releases while scouting high-scoring *Web Novels* for high-ROI mid-budget productions.

### 2. Popularity vs. Critical Quality (`Scatter Quadrant Analysis - Top 200 Titles`)
* **Title:** *Popularity vs. Rating Performance Across Top-Voted Anime*
* **Key Insight:** High audience vote volume does not automatically guarantee top-tier critical ratings above the **~8.05 benchmark**. Several mainstream titles attract nearly **1.9M–4M+ votes** while scoring below the top-200 average, whereas select titles achieve **>8.80 scores** across varying vote tiers.
* **Business Action:** Separate marketing KPIs (*Reach/Votes*) from content quality KPIs (*Score*) when evaluating renewal decisions.

### 3. Content Concentration Matrix (`Rating × Duration Format`)
* **Title:** *Catalog Concentration: PG-13 Standard TV Leads All Segments*
* **Key Insight:** **Standard TV** formats account for **67%** of the catalog and **PG-13** titles represent **64%**, with their intersection (**PG-13 Standard TV**) alone capturing **43%** of all anime productions.
* **Business Action:** While `PG-13 Standard TV` is the core industry engine, targeted investment in `R-17+` and `Movie` formats offers strong differentiation in less saturated segments.

### 4. Airing Lifecycle Impact (`Status Breakdown`)
* **Title:** *Series Length vs. Audience Rating by Airing Status*
* **Key Insight:** `Currently Airing` series average significantly higher episode counts (**80+ episodes**, driven by long-running franchises) while sustaining user ratings comparable to `Finished Airing` series.

---

## 🎨 Chapter 7: UI/UX Design System & Color Palette

Designed with a modern **"AnimeVerse Dark Mode"** aesthetic to reduce eye strain and highlight data contrasts:

| Role | Color Name | Hex Code | Usage |
| :--- | :--- | :--- | :--- |
| **Canvas Background** | Deep Obsidian Navy | `#090A16` | Main dashboard background |
| **Card / Visual Surface** | Midnight Indigo | `#14172B` | KPI cards, charts, and filter panels |
| **Subtle Border / Grid** | Slate Navy | `#252A47` | Card dividers and subtle gridlines |
| **Primary Accent** | Electric Cyan | `#19C5DF` | Primary bars, highlights, and KPI indicators |
| **Secondary Accent** | Neon Magenta / Pink | `#F46BB0` | Trend lines, benchmarks, and callouts |
| **Tertiary Accent** | Royal Violet | `#885CF6` | Category comparisons and secondary series |
| **Primary Typography** | Crisp Ice White | `#F8FAFC` | Titles, KPI values, and table text |
| **Muted Typography** | Cool Slate Gray | `#94A3B8` | Subtitles, axis labels, and footnotes |

---

## 📬 Chapter 8: Contact & Portfolio Information

Thank you for exploring the **AnimeVerse Business Intelligence Project**! Feel free to connect, share feedback, or discuss data analytics opportunities:

* **Author:** Mahmoud El-Sharqawi *(Update with your preferred display name)*
* **Role:** Data Analyst | Power BI Developer
* **LinkedIn:** [linkedin.com/in/mahmoud-el-sharqawi](https://www.linkedin.com/in/mahmoud-el-sharqawi)
* **GitHub:** [github.com/yourusername](https://github.com/Mahmoudnadr122)
* **Email:** mahmoudnadr122@gmail.com
* **Tools Used:** `Microsoft Power BI` • `Power Query (M)` • `DAX` • `Star Schema Data Modeling`
