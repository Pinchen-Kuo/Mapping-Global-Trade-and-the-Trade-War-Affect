# Mapping-Global-Trade-and-the-Trade-War-Affect

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## Project Team

**Boston University | Questrom School of Business**

**QST 843 — Big Data Analytics for Business | Fall 2026**

Contributors: Alex Chen, Tzu-Jen Chen, Pin-Chen Kuo, Yawei Li, Deep Patel

## Presentation Slide
[Mapping Global Trade and the Trade War Affect - slides](https://docs.google.com/presentation/d/1LD90JZ2unVl52zg-YjtDRSX9swV7mlM_/edit?usp=sharing&ouid=108257931665332885048&rtpof=true&sd=true)

## Project Website

[Mapping Global Trade and the Trade War Affect - website](https://dpatel03.github.io/QST_843_Project/)

## Project Overview

How has global trade evolved over the past three decades, and how have US sourcing patterns changed surrounding the US–China trade war?

This project analyzes **269.9 million product-level international trade records from 1995 to 2024** using distributed computing, exploratory data analysis, and unsupervised machine learning.

Leveraging Apache Spark and Google Cloud Platform, we investigate long-term global trade trends, changes in US–China bilateral trade, product-specific supplier reallocation, and the persistence of sourcing shifts. We further apply K-means clustering to historical export profiles to explore whether potential alternative suppliers could have been identified before the tariff escalation.

The project translates large-scale trade data into actionable insights for procurement managers, trade policymakers, investors, and economic analysts.

## Business Objectives

- Examine the evolution of global trade in terms of value, physical volume, product composition, and regional integration.
- Identify where US import dependence on China was concentrated before the tariff escalation.
- Determine which product categories and alternative suppliers experienced the most significant changes between 2017 and 2019.
- Evaluate whether supplier reallocation persisted through 2024.
- Assess whether historical export profiles could support early identification of alternative suppliers.

## Dataset

The project uses the **CEPII BACI International Trade Database**, which reconciles bilateral trade records reported through UN Comtrade.

| Attribute | Description |
|---|---|
| Data Source | CEPII BACI |
| Dataset Version | HS92 V202601 |
| Time Coverage | 1995–2024 |
| Total Records | 269,894,500 |
| Raw Data | 30 annual CSV files |
| Raw Features | 6 columns |
| Processed Features | 13 columns |
| Trade Value | Thousands of current USD (FOB) |
| Trade Quantity | Metric tons |
| Data Granularity | Year × Exporter × Importer × HS6 Product |
| Processed Format | Year-partitioned Parquet |

The dataset is enriched with country and product lookup tables, allowing analysis at multiple levels of the Harmonized System (HS) classification.

**Data Source:** [CEPII BACI International Trade Database](https://www.cepii.fr/CEPII/en/bdd_modele/bdd_modele_item.asp?id=37)

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python, SQL |
| Distributed Computing | Apache Spark, PySpark, Spark SQL |
| Cloud Infrastructure | Google Cloud Platform, Dataproc |
| Cloud Storage | Google Cloud Storage |
| Data Engineering | PySpark DataFrames, Apache Parquet |
| Data Analysis | pandas, Spark SQL |
| Machine Learning | scikit-learn, K-means Clustering, PCA |
| Data Visualization | Matplotlib |
| Development Environment | JupyterLab, Jupyter Notebook |

## Project Workflow

```mermaid
flowchart TD
    A[CEPII BACI: 269.9M Trade Records] --> B[Google Cloud Storage]
    B --> C[PySpark Data Processing]
    C --> D[Data Cleaning and Validation]
    D --> E[Feature Engineering and Lookup Joins]
    E --> F[Year-Partitioned Parquet]
    F --> G[Summary Statistics]
    G --> H[Global Trading Trends]
    H --> I[US-China Trade War Analysis]
    I --> J[Supplier Reallocation and Persistence]
    J --> K[Pre-2018 Export-Mix Screening]
    K --> L[K-means Clustering and PCA]
    L --> M[Business Insights and Recommendations]
```

## Data Engineering and Preprocessing

To efficiently process approximately 270 million trade records, the project implements a distributed data pipeline using PySpark on Google Cloud Dataproc.

Key preprocessing steps include:

- Loading and standardizing 30 annual CSV files.
- Preserving six-digit HS product codes during data type conversion.
- Validating missing fields, product codes, trade values, and reporting years.
- Removing invalid trade flows and domestic self-trade records.
- Retaining records with missing quantity information for value-based analysis.
- Engineering HS2 and HS4 product classifications.
- Enriching records with country names, country codes, and product descriptions through broadcast joins.
- Converting cleaned data into year-partitioned Parquet files.
- Verifying row counts, year coverage, and record uniqueness.

The final cleaned dataset contains **269,894,500 records and 13 features**, with no duplicate records at the year–exporter–importer–HS6 level.

## Analytical Framework

### 1. Global Trading Trends (1995–2024)

Established a long-term benchmark for international trade by examining:

- Global trade value versus physical trade volume.
- Changes in the global trade shares of major product categories.
- Regional trade integration and intra-regional trade patterns.

This section provides the broader economic context for interpreting changes surrounding the US–China trade war.

### 2. US–China Trade Before and During the Trade War

Used 2017 as the pre-tariff baseline and 2019 as the comparison year to investigate:

- The evolution of China and the US as major global trading economies.
- Global trade fluctuations during major economic disruptions.
- Changes in bilateral trade and purchases from other suppliers.
- Product categories contributing most to declining US imports from China.
- Differences between changes in trade value, shipment weight, and value per kilogram.

### 3. US Supplier Reallocation and Long-Term Persistence

Investigated where US sourcing patterns changed following the tariff escalation.

- Compared changes in US and Chinese bilateral import market shares.
- Evaluated whether machinery and electrical equipment contributed disproportionately to China's import decline.
- Tracked US import market shares of China, Mexico, and Vietnam through 2024.
- Ranked suppliers by changes in US import value within HS 84 and HS 85 using Spark SQL.

Market shares were calculated using total imports from all suppliers before filtering selected countries, ensuring consistent denominators.

### 4. Machine Learning: Pre-2018 Export-Mix Screening

Applied unsupervised machine learning to explore whether potential alternative suppliers could have been identified using historical trade information.

**Feature Engineering**

- Aggregated country-level exports from 2015 to 2017.
- Included economies with at least $3 billion in cumulative exports.
- Constructed feature vectors using HS chapter export shares.
- Calculated each economy's export exposure to the US market.

**Model Development**

- Applied K-means clustering with 15 clusters.
- Retained export shares on their original 0–1 scale.
- Measured export-profile similarity using Euclidean distance.
- Evaluated sensitivity across 10–20 clusters and alternative random seeds.
- Applied PCA for dimensionality reduction and visualization.

**Business Screening Criteria**

Potential alternative suppliers were further evaluated based on:

- At least $100 billion in combined machinery and electrical equipment exports during 2015–2017.
- At least 10% of total exports sold to the US.

Only pre-2018 trade data were used as model inputs, avoiding the use of information from the subsequent tariff period.

## Key Findings

### 1. Global trade value outpaced physical trade volume

Global goods trade increased approximately **4.5-fold**, from $5.1 trillion in 1995 to $22.8 trillion in 2024.

Among trade flows with positive reported weight, nominal trade value increased approximately 4.8-fold, while physical tonnage increased only 2.1-fold.

China's share of global exports increased from 4.5% to 15.8%, while the US remained the world's largest importer.

### 2. Global trade totals masked substantial bilateral changes

Global goods trade declined by only 2.9% in 2019, compared with much larger declines during previous global economic disruptions.

However, between 2017 and 2019:

| Trade Indicator | Change |
|---|---:|
| US imports from China | -10.5% |
| US imports from China (absolute value) | -$53.4B |
| US imports from other suppliers | +9.7% |

These results highlight the importance of examining bilateral and product-level trade flows rather than relying solely on global trade totals.

### 3. Machinery and electrical equipment drove most of China's decline

Machinery (HS 84) and electrical equipment (HS 85) accounted for:

- **50.4%** of US imports from China in 2017.
- **70.2%** of the subsequent net decline.
- Approximately **$37.5 billion** of the total $53.4 billion reduction.

These two product categories represent important areas for supplier-risk assessments and sourcing diversification.

### 4. Declining import value did not necessarily indicate declining physical volume

Between 2017 and 2019, combined US imports from China across HS 84 and HS 85 experienced:

| Metric | Change |
|---|---:|
| Import Value | -14.7% |
| Shipment Weight | +3.2% |
| Value per Kilogram | Approximately -17% |

The divergence suggests that changes in prices and product composition may contribute to declining trade values, even when physical shipment weight does not decline.

### 5. Supplier reallocation was product-specific

Mexico and Vietnam emerged as major alternative suppliers, with gains concentrated in different product categories.

| Product Category | Change in US Imports from China | Alternative Supplier | Change in US Imports |
|---|---:|---|---:|
| HS 84 — Machinery | -$16.43B | Mexico | +$12.32B |
| HS 85 — Electrical Equipment | -$21.06B | Vietnam | +$9.36B |

The findings suggest that sourcing diversification strategies should be tailored to individual product categories rather than applied uniformly across industries.

### 6. Sourcing shifts persisted beyond the initial tariff period

| Supplier | 2017 US Import Share | 2024 US Import Share |
|---|---:|---:|
| China | 21.90% | 14.14% |
| Mexico | 13.90% | 15.48% |
| Vietnam | 2.10% | 4.43% |

By 2024, Mexico had surpassed China in US import market share, while Vietnam had more than doubled its 2017 share.

North America was also the only one of the three mapped regions to experience an increase in intra-regional trade share, rising from 41.4% in 1995 to 46.7% in 2024. However, most of this increase occurred before the tariff period.

### 7. Historical export profiles can support alternative supplier screening

The pre-2018 clustering analysis identified South Korea and Vietnam as economies with export profiles similar to China's.

Vietnam had the second-closest export profile to China after South Korea, and approximately 20% of its exports were already destined for the US.

However, Mexico clustered with Germany, Japan, and the US rather than China.

This demonstrates that export-profile similarity can serve as an initial supplier-screening tool but should be combined with product-level trade data and other sourcing considerations.

## Business Recommendations

| Stakeholder | Recommendation |
|---|---|
| Procurement Managers | Prioritize supplier reviews in machinery and electrical equipment. Consider Mexico for machinery and Vietnam and South Korea for electrical equipment, followed by HS6-level assessments. |
| Trade Policymakers | Evaluate trade policy outcomes at the product-category level using both trade value and physical shipment weight. |
| Investors and Economic Analysts | Distinguish changes in nominal trade value from changes in physical trade volume and product composition. |
| Supply Chain Strategists | Combine historical export-profile similarity with actual trade performance, supplier capacity, and product-specific sourcing requirements. |

## Big Data Challenges and Solutions

| Challenge | Solution |
|---|---|
| Processing 269.9 million records | Distributed computing with Apache Spark |
| Repeated scans of annual CSV files | Explicit data type conversion and year-partitioned Parquet |
| Large-scale lookup joins | Broadcast joins to minimize unnecessary data shuffling |
| Incomplete or stale processed datasets | Row-count and year-coverage validation before reusing stored data |
| Missing shipment weight | Retained records for value analysis and used matched positive-weight records for unit-value comparisons |
| Highly skewed trade values | Approximate percentiles and aggregation-based analysis |
| Driver memory limitations | Aggregated large datasets in Spark before collecting summarized results |
| Accurate market share calculations | Applied window functions across all suppliers before filtering selected countries |

A particularly important data engineering challenge involved an interrupted Parquet write that resulted in an incomplete processed dataset.

To prevent incomplete data from silently affecting analytical results, the pipeline was revised to validate both the total record count and the coverage of all 30 years before reusing the cleaned dataset.

## Limitations and Future Work

### Limitations

- Trade values are expressed in current USD and exclude import duties.
- The analysis is descriptive and does not establish causal effects of tariffs.
- HS2 product categories may conceal differences among individual products.
- Shipment weight does not directly represent the number of units purchased.
- Trade flows do not identify individual order transfers or available manufacturing capacity.
- Clustering results depend on feature selection and model parameters.

### Future Work

- Extend supplier comparisons to the HS6 product level.
- Incorporate product-specific tariff rates to distinguish tariff exposure from other economic drivers.
- Integrate supplier capacity data to improve sourcing assessments.
- Extend the analysis as additional annual trade data become available.

## Getting Started

### Requirements

- Google Cloud Platform
- Google Cloud Storage
- Dataproc with a PySpark notebook environment
- Python
- pandas
- Matplotlib
- scikit-learn

### Execution

1. Download the BACI HS92 V202601 dataset and corresponding country and product lookup files.
2. Upload the source files to Google Cloud Storage.
3. Configure a Dataproc cluster with a PySpark notebook environment.
4. Update the project paths and bucket configuration in the notebook.
5. Execute the data preparation and validation sections.
6. Run the exploratory analysis and machine learning sections.

Due to the size of the dataset, a distributed computing environment is recommended.

**Main Notebook:** [Mapping Global Trade and the Trade War](./QST4-Mapping-Global-Trade-and-The-Trade-War-Affect.ipynb)

## My Contributions

As part of the project team, I focused on **US supplier reallocation and long-term sourcing trends**, connecting large-scale trade analysis with supply chain and procurement decisions.

My contributions included:

- Analyzing changes in US import market shares across major suppliers.
- Investigating product-specific sourcing shifts in machinery and electrical equipment.
- Developing a data-driven approach to alternative supplier comparisons.
- Evaluating the persistence of sourcing shifts through 2024.
- Creating comparative visualizations using PySpark, pandas, and Matplotlib.
- Translating analytical findings into actionable sourcing and procurement insights.
- Presenting supplier reallocation and long-term persistence in the final project presentation.

## Data Attribution and References

- CEPII. *BACI: International Trade Database at the Product-Level*, HS92 version V202601.
- Gaulier, G. and Zignago, S. (2010). *BACI: International Trade Database at the Product-Level. The 1994–2007 Version.* CEPII Working Paper No. 2010-23.
- [UN Comtrade Database](https://comtradeplus.un.org/)
- [World Customs Organization — Harmonized System](https://www.wcoomd.org/en/topics/nomenclature/overview/what-is-the-harmonized-system.aspx)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/sql-programming-guide.html)
- [pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [scikit-learn Documentation](https://scikit-learn.org/stable/)
- Bown, C. P. (2021). *The US–China Trade War and Phase One Agreement.* Peterson Institute for International Economics Working Paper 21-2.

The BACI dataset is published under the Etalab Open License 2.0. Data attribution and version information are provided in accordance with the dataset's terms of use.

## Generative AI Disclosure

Generative AI tools were used throughout the project to support development and documentation.

- **Claude:** Research brainstorming, code debugging, notebook integration, and final rubric review.
- **Cursor:** Data dictionary revisions, Spark SQL improvements, and chart labeling following TA feedback.
- **ChatGPT (Codex):** Revisions to global trade aggregation, supplier reallocation analysis, and shipment weight comparisons.
