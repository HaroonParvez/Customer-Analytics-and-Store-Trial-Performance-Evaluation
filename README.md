
# Retail Customer Analytics & Store Trial Performance Evaluation

## Project Overview

An end-to-end retail analytics project investigating customer purchasing behaviour, category sales performance and the effectiveness of an in-store merchandising trial.

Completed as part of the **Quantium Data Analytics Job Simulation on Forage**, this project applies Python-based data analysis to a commercial retail scenario, translating transaction-level data into actionable recommendations for a Category Manager.

The analysis combines customer segmentation, exploratory data analysis, correlation-based store matching and comparative performance evaluation to identify revenue drivers and inform merchandising, promotional and store layout strategies.

---

## Business Objectives

- Identify the customer segments contributing most significantly to category revenue.
- Understand purchasing behaviour across customer demographics, spending classifications and product pack sizes.
- Investigate seasonal sales patterns to identify promotional opportunities.
- Evaluate the performance of an in-store merchandising trial across three retail locations.
- Determine whether differences in sales performance are associated with customer numbers or purchasing frequency.
- Deliver evidence-based commercial recommendations to support future retail strategy.

---

## Dataset Overview

The project utilises retail transaction and customer loyalty datasets covering a 12-month period from July 2018 to June 2019.

| Metric | Value |
|---|---:|
| Raw transaction records | 264,836 |
| Customer records | 72,637 |
| Cleaned transaction records | 264,296 |
| Potential outlier records removed | 540 |
| Customer lifestage categories | 7 |
| Customer spending classifications | 3 |
| Trial stores evaluated | 3 |
| Trial duration | 3 months |

The datasets contain transaction dates, store identifiers, customer loyalty identifiers, product information, quantities purchased, sales revenue and customer demographic classifications.

---

## Tools & Technical Skills

| Tool | Application |
|---|---|
| Python | Data processing and analytical implementation |
| Pandas | Data cleaning, transformation, merging and aggregation |
| NumPy | Numerical analysis |
| Matplotlib | Data visualisation and performance comparisons |
| Seaborn | Exploratory analysis and customer segmentation visualisations |
| Jupyter Notebook | Analytical development and documentation |
| PowerPoint | Stakeholder reporting and commercial recommendations |

### Analytical Techniques

- Data cleaning and validation
- Feature engineering
- Exploratory data analysis (EDA)
- Customer segmentation
- Time-series sales analysis
- Pearson correlation analysis
- Trial and control store benchmarking
- Revenue driver analysis
- Business reporting and data storytelling

---

## Project Methodology

### Task 1 — Data Preparation & Customer Analytics

Prepared and integrated 264,836 transaction records with 72,637 customer records to establish a structured dataset for customer and product-level analysis.

Key analytical steps included:

- Validating data completeness and correcting date formats.
- Deriving product brand and pack size features from product descriptions.
- Investigating and filtering extreme purchase quantities and transaction values.
- Merging transaction and customer datasets using loyalty card identifiers.
- Aggregating revenue across customer segments, brands and pack sizes.
- Investigating monthly sales trends and seasonal purchasing behaviour.

Following cleaning, 264,296 transaction records were retained, representing 99.80% of the original transaction dataset, with no missing values identified in the merged dataset.

### Task 2 — Store Trial Performance Evaluation

Evaluated a three-month in-store merchandising trial conducted between February and April 2019 across stores 77, 86 and 88.

Pearson correlation was applied to aggregated store performance metrics to identify potential control stores for comparative analysis.

The evaluation focused on four key performance indicators:

- Total sales revenue
- Number of unique purchasing customers
- Transaction record volume
- Average transaction records per customer

Trial-period performance was compared against the selected control stores to investigate differences in revenue and purchasing behaviour.

### Task 3 — Stakeholder Reporting

Consolidated the analytical findings into a business-focused presentation designed for a Category Manager.

The presentation translated customer segmentation and store performance findings into recommendations concerning product placement, promotional targeting, seasonal demand and future merchandising trials.

---

## Key Findings

### 1. Customer Segmentation & Revenue Drivers

Three customer segments emerged as leading contributors to category revenue:

- Budget Older Families
- Mainstream Young Singles/Couples
- Mainstream Retirees

The analysis identified these segments as priority audiences for further investigation and targeted promotional strategies.

The findings also highlighted the importance of distinguishing total segment revenue from individual customer spending behaviour, as larger customer populations can contribute substantial revenue without necessarily exhibiting higher spending per customer.

### 2. Product Pack Size Preferences

The analysis identified larger pack sizes as an important area of category demand.

The customer analysis suggested potential merchandising opportunities across two groups:

- Larger packs of 150g and above for budget-conscious older families.
- Mid-sized packs of approximately 110–170g for mainstream middle-aged singles and couples.

These findings provide a basis for testing more targeted product placement and promotional strategies rather than applying uniform promotions across all customer segments.

### 3. Seasonal Sales Performance

Category sales remained relatively stable throughout the year, with a noticeable increase in demand leading up to Christmas.

This presents an opportunity to align promotional campaigns, product availability and merchandising decisions with periods of elevated seasonal demand.

### 4. Trial Store Performance

The following results compare aggregate performance between trial stores and their selected control stores during February–April 2019.

| Trial Store | Control Store | Trial Sales | Control Sales | Sales Difference |
|---|---|---:|---:|---:|
| 77 | 163 | $777.00 | $649.10 | +19.70% |
| 86 | 101 | $2,788.20 | $2,325.20 | +19.91% |
| 88 | 237 | $4,286.80 | $3,817.60 | +12.29% |

All three trial stores recorded higher aggregate sales than their selected control stores during the trial period.

However, differences in aggregate revenue alone do not establish that the merchandising intervention caused the observed performance differences.

### 5. Drivers of Store Performance

| Trial Store | Customer Count Difference | Average Transaction Records per Customer Difference |
|---|---:|---:|
| 77 | +12.73% | +5.03% |
| 86 | +16.85% | +4.86% |
| 88 | -0.38% | +13.46% |

The comparative analysis revealed different purchasing behaviour across trial locations:

**Store 77 — Customer Volume**

Sales were 19.70% higher than the selected control store, alongside a 12.73% higher customer count. Differences in customer volume appear to be an important contributor to the observed sales performance.

**Store 86 — Further Investigation**

Although aggregate sales were 19.91% higher than the selected control store, further baseline-adjusted analysis is required to determine whether this reflects the intervention or underlying differences between the stores.

**Store 88 — Purchasing Activity**

Sales were 12.29% higher despite a marginally lower customer count of 0.38%. Average transaction records per customer were 13.46% higher, suggesting that purchasing activity rather than customer volume may explain part of the observed revenue difference.

These results demonstrate the importance of evaluating the underlying components of revenue rather than relying exclusively on aggregate sales comparisons.

---

## Commercial Recommendations

| Recommendation | Analytical Rationale | Intended Business Impact |
|---|---|---|
| Prioritise high-revenue customer segments | Budget older families, mainstream young singles/couples and mainstream retirees were leading revenue contributors | Improve promotional relevance and marketing efficiency |
| Test targeted pack size promotions | Potential differences in pack size preferences across customer demographics | Improve product visibility and promotional effectiveness |
| Align merchandising with seasonal demand | Sales increased in the period leading up to Christmas | Capture seasonal revenue opportunities and support stock planning |
| Tailor merchandising strategies by store | Customer volume and purchasing activity differed across trial locations | Improve the effectiveness of location-specific retail strategies |
| Conduct further controlled trials | Aggregate sales differences require baseline adjustment and statistical validation | Reduce uncertainty and support evidence-based rollout decisions |

---

## Business Value

This project demonstrates how retail transaction data can support commercial decision-making beyond descriptive sales reporting.

By combining customer segmentation with store-level performance evaluation, the analysis identifies opportunities to:

- Improve customer targeting and promotional relevance.
- Align product assortment with purchasing behaviour.
- Support seasonal demand and inventory planning.
- Understand the underlying drivers of store revenue.
- Evaluate merchandising initiatives before wider implementation.

The project provides a framework for translating large-scale transaction data into commercially relevant insights and measurable business hypotheses.

---

## Analytical Limitations

- Trial-period percentage differences represent comparisons against selected control stores, rather than confirmed incremental revenue attributable to the intervention.
- Control store matching uses correlation across aggregated performance metrics. Matching based exclusively on pre-trial monthly performance would provide a more robust comparison.
- Formal hypothesis testing and confidence intervals would be required to establish statistical significance.
- Transaction frequency is approximated using transaction record counts rather than distinct transaction identifiers.
- Customer-specific pack size preferences require further cross-segment validation.
- Extreme transaction values were excluded during cleaning; alternative thresholds could be investigated through sensitivity analysis.

These limitations provide opportunities to strengthen the methodology in future iterations.

---

## Repository Structure

| Task | Description |
|---|---|
| [Task 1 — Data Cleaning and Exploration](Task%201%20-%20Data%20Cleaning%20and%20Exploration) | Data preparation, feature engineering, customer segmentation and exploratory analysis |
| [Task 2 — Retail Strategy and Analytics](Task%202%20-%20Retail%20Strategy%20and%20Analytics) | Control store selection, KPI benchmarking and trial performance evaluation |
| [Task 3 — Retail Analytics Presentation](Task%203%20-%20Retail%20Analytics%20Presentation) | Executive reporting, visualisations and commercial recommendations |

Each task contains its own supporting documentation and analytical deliverables.

---

## Project Context

Completed independently as part of the Quantium Data Analytics Job Simulation on Forage.

The project represents a simulated commercial analytics engagement. Recommendations describe potential business opportunities rather than verified outcomes from an implemented commercial strategy.
