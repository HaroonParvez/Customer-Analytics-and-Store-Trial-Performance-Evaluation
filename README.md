
# Retail Customer Analytics & Store Trial Performance Evaluation

## Project Overview

An end-to-end retail analytics project investigating customer purchasing behaviour, category revenue drivers and the effectiveness of an in-store merchandising trial.

Completed as part of the **Quantium Data Analytics Job Simulation on Forage**, the project addresses two commercial objectives: understanding the factors driving sales within the chips category and evaluating whether changes to store layouts could improve retail performance.

Using Python, customer segmentation, correlation analysis and comparative performance benchmarking, the project translates transaction-level data into commercial insights and recommendations for a Category Manager.

---

## Business Objectives

- Identify the customer segments contributing most significantly to category revenue.
- Investigate purchasing behaviour across customer demographics, spending classifications, brands and product pack sizes.
- Identify opportunities for targeted promotions and product placement.
- Select comparable control stores to evaluate a three-month merchandising trial.
- Investigate whether differences in store revenue are associated with customer numbers or purchasing frequency.
- Provide evidence-based recommendations to inform future merchandising and promotional strategies.

---

## Dataset Overview

The analysis uses retail transaction and customer loyalty data covering July 2018 to June 2019.

| Dataset Metric | Value |
|---|---:|
| Raw transaction records | 264,836 |
| Customer records | 72,637 |
| Potential outlier records removed | 540 |
| Cleaned transaction records | 264,296 |
| Customer lifestage categories | 7 |
| Customer spending classifications | 3 |
| Trial stores evaluated | 3 |
| Trial duration | 3 months |

The datasets contain transaction dates, store identifiers, customer loyalty identifiers, product descriptions, purchase quantities, sales revenue and customer demographic classifications.

---

## Tools & Analytical Techniques

### Technologies

- **Python:** Data preparation and analytical implementation.
- **Pandas:** Data cleaning, transformation, merging and aggregation.
- **NumPy:** Numerical analysis.
- **Matplotlib & Seaborn:** Exploratory analysis and data visualisation.
- **Jupyter Notebook:** Analytical development and documentation.
- **PowerPoint:** Stakeholder reporting and presentation of commercial recommendations.

### Analytical Techniques

- Data cleaning and validation
- Feature engineering
- Exploratory data analysis
- Customer segmentation
- Product and category performance analysis
- Time-series sales analysis
- Pearson correlation analysis
- Trial and control store benchmarking
- Revenue driver analysis
- Commercial reporting and data storytelling

---

## Task 1 — Data Preparation & Customer Analytics

### Data Preparation

Cleaned, transformed and integrated 264,836 transaction records with 72,637 customer records to establish a structured dataset for customer and product-level analysis.

Key data preparation steps included:

- Validating dataset completeness and checking for missing values.
- Converting Excel serial dates into datetime format.
- Identifying and removing 2 records with purchase quantities exceeding five units.
- Identifying and removing 538 additional records exceeding the selected sales value threshold of $15.
- Extracting brand names and product pack sizes from unstructured product descriptions.
- Integrating transaction and customer datasets using loyalty card identifiers.
- Validating the merged dataset for missing values.

The resulting dataset contained 264,296 transaction records with no missing values across the 12 available variables.

### Exploratory Data Analysis

The cleaned dataset was used to investigate:

- Monthly category sales and seasonal demand patterns.
- Revenue distribution across product brands.
- Revenue and unit sales across different pack sizes.
- Customer spending across lifestage and spending classifications.
- Potential opportunities for targeted promotions and merchandising.

---

## Task 2 — Retail Strategy & Trial Performance Evaluation

### Business Context

A three-month merchandising trial was conducted between February and April 2019 across three retail stores: 77, 86 and 88.

The objective was to investigate whether changes to store layouts were associated with improved sales performance and changes in customer purchasing behaviour.

### Control Store Selection

Store-level performance metrics were aggregated and Pearson correlation was applied to identify comparable control stores.

The matching process considered four performance indicators:

- Total sales revenue.
- Number of unique purchasing customers.
- Total transaction record volume.
- Average transaction records per customer.

The following control stores were selected:

| Trial Store | Selected Control Store |
|---|---|
| 77 | 163 |
| 86 | 101 |
| 88 | 237 |

The selected store pairs were subsequently compared over the three-month trial period.

### Performance Evaluation

Trial-period revenue, customer counts and purchasing activity were calculated for each trial and control store.

Percentage differences were calculated relative to the corresponding control store, allowing the analysis to investigate not only differences in sales performance but also the customer behaviour associated with those differences.

---

## Results, Key Findings & Commercial Recommendations

### 1. Customer Segmentation & Revenue Drivers

The customer segmentation analysis identified three leading contributors to total category revenue:

- Budget Older Families
- Mainstream Young Singles/Couples
- Mainstream Retirees

New Families contributed comparatively lower total sales across spending classifications.

The findings highlight the importance of distinguishing between total segment revenue and individual customer spending behaviour. A customer segment may generate substantial revenue because of its population size rather than higher spending per customer.

**Commercial Recommendations:**

- Prioritise the leading revenue-generating customer segments when developing promotional campaigns.
- Evaluate customer counts, average spending and purchasing frequency to distinguish large customer segments from high-value individual customers.
- Investigate the relatively low revenue contribution of New Families before allocating additional promotional resources to this segment.

### 2. Product Pack Size & Purchasing Behaviour

The product analysis investigated sales revenue and quantities purchased across different pack sizes.

The customer analysis and final presentation identified potential opportunities involving:

| Customer Segment | Proposed Pack Size Focus |
|---|---|
| Budget Older Families | Larger packs of 150g and above |
| Mainstream Midage Singles/Couples | Mid-sized packs of 110–170g |

These patterns suggest opportunities to differentiate promotional strategies according to customer purchasing preferences rather than applying uniform promotions across all customer groups.

Further customer-by-pack-size analysis would be required to validate these segment-specific preferences.

**Commercial Recommendations:**

- Test larger-pack promotions targeted towards budget-conscious families.
- Investigate mid-sized pack promotions for mainstream middle-aged customers.
- Evaluate promotional performance using sales revenue, units sold and customer participation.
- Use customer purchasing behaviour to inform product placement and assortment decisions.

### 3. Seasonal Category Performance

Category sales remained relatively stable throughout the year, with a noticeable increase in demand leading up to Christmas.

This indicates that the category maintains year-round demand while presenting additional promotional opportunities during seasonal peaks.

**Commercial Recommendations:**

- Align promotional campaigns and product availability with periods of elevated seasonal demand.
- Use historical sales patterns to support Christmas demand planning.
- Monitor promotional performance against historical sales benchmarks to evaluate effectiveness.

### 4. Trial Store Sales Performance

Aggregate sales performance was compared between each trial store and its selected control store during February–April 2019.

| Trial Store | Control Store | Trial Revenue | Control Revenue | Revenue Difference |
|---|---|---:|---:|---:|
| 77 | 163 | $777.00 | $649.10 | +19.70% |
| 86 | 101 | $2,788.20 | $2,325.20 | +19.91% |
| 88 | 237 | $4,286.80 | $3,817.60 | +12.29% |

All three trial stores generated higher aggregate revenue than their respective control stores during the trial period.

However, these differences alone do not establish that the merchandising intervention caused the higher revenue. Pre-trial performance differences and other external factors must also be considered.

The analysis therefore investigates customer behaviour alongside aggregate revenue to better understand the performance of each trial location.

### 5. Customer Behaviour & Store Performance Drivers

The following table summarises differences in customer counts and average transaction records per customer during the trial period.

| Trial Store | Control Store | Trial Customers | Control Customers | Customer Difference | Purchasing Activity Difference |
|---|---|---:|---:|---:|---:|
| 77 | 163 | 124 | 110 | +12.73% | +5.03% |
| 86 | 101 | 215 | 184 | +16.85% | +4.86% |
| 88 | 237 | 261 | 262 | -0.38% | +13.46% |

Purchasing activity is measured using average transaction records per customer.

#### Store 77 — Customer Volume

- Revenue was 19.70% higher than the selected control store.
- Unique customer numbers were 12.73% higher.
- Average transaction records per customer were 5.03% higher.

The results suggest that higher customer volume was an important contributor to the observed revenue difference, alongside a smaller difference in purchasing activity per customer.

**Commercial Recommendations:**

- Investigate whether the merchandising layout improved product visibility and attracted more purchasing customers.
- Monitor unique customer counts and category sales in subsequent trials.
- Consider testing the same layout in stores with similar customer profiles.

#### Store 86 — Further Investigation Required

- Revenue was 19.91% higher than the selected control store.
- Unique customer numbers were 16.85% higher.
- Average transaction records per customer were 4.86% higher.

Despite these positive aggregate differences, the original project presentation identified Store 86 as requiring further investigation due to the absence of a clearly established trial effect.

The aggregate results do not independently establish whether the intervention improved performance or whether the differences reflect existing characteristics of the stores.

**Commercial Recommendations:**

- Confirm whether the merchandising trial was implemented consistently at Store 86.
- Investigate differences in historical sales, customer activity and store characteristics.
- Compare pre-trial and trial-period performance before determining whether the intervention was effective.
- Avoid making rollout decisions based solely on aggregate revenue differences.

#### Store 88 — Purchasing Activity

- Revenue was 12.29% higher than the selected control store.
- Unique customer numbers were 0.38% lower.
- Average transaction records per customer were 13.46% higher.

Unlike Store 77, the higher revenue at Store 88 was not accompanied by a larger customer base.

Instead, the results suggest that greater purchasing activity among existing customers was an important contributor to the observed revenue difference.

**Commercial Recommendations:**

- Investigate whether the merchandising layout encouraged additional purchases from existing customers.
- Monitor purchase frequency, units purchased and average transaction value in subsequent trials.
- Test similar merchandising strategies in stores where increasing customer spending is a commercial priority.

### 6. Implications for Future Merchandising Trials

The analysis highlights that differences in store revenue can be associated with different underlying customer behaviours.

| Store | Observed Performance Driver | Commercial Focus |
|---|---|---|
| 77 | Higher customer volume | Customer reach and product visibility |
| 86 | Higher aggregate revenue, but trial effect unconfirmed | Trial implementation and further validation |
| 88 | Higher purchasing activity per customer | Customer engagement and repeat purchasing |

These findings suggest that merchandising strategies should be evaluated using multiple performance indicators rather than total sales alone.

**Commercial Recommendations:**

- Establish a consistent set of KPIs covering revenue, customer numbers, purchase frequency and average transaction value.
- Select control stores using historical performance before the intervention begins.
- Adjust for existing differences between trial and control stores.
- Validate observed performance differences statistically before recommending a wider rollout.
- Expand successful merchandising strategies gradually, monitoring performance across different store and customer profiles.

---

## Task 3 — Stakeholder Reporting

The final stage consolidated the customer analytics and trial performance findings into a commercial presentation designed for a Category Manager.

The presentation covered:

- Executive summary of key analytical findings.
- Category revenue and seasonal sales performance.
- Customer demographics and purchasing behaviour.
- Control store selection and trial evaluation.
- Differences in store-level performance drivers.
- Recommendations for promotional targeting and future merchandising trials.

The objective was to communicate complex analytical findings clearly to non-technical stakeholders and support evidence-based commercial decisions.

---

## Business Value

The project demonstrates how customer and transaction-level data can be used to investigate commercial performance and support retail decision-making.

| Business Area | Analytical Contribution |
|---|---|
| Customer Targeting | Identified leading revenue-generating customer segments |
| Product Assortment | Investigated product and pack size performance |
| Promotional Planning | Identified customer-specific and seasonal promotional opportunities |
| Retail Experimentation | Evaluated three trial stores against selected control stores |
| Performance Monitoring | Investigated customer volume and purchasing activity as revenue drivers |
| Merchandising Strategy | Developed recommendations for future trials and potential rollout decisions |

The analysis moves beyond descriptive sales reporting by investigating the customer behaviours associated with revenue performance and identifying measurable opportunities for further commercial testing.

---

## Analytical Limitations & Future Improvements

- **Control store selection:** The matching procedure uses aggregated store metrics across the available dataset rather than exclusively pre-trial performance. Future analysis should match stores using historical monthly sales and customer activity.

- **Correlation methodology:** Pearson correlation was calculated across aggregate metrics with different units and magnitudes. Matching comparable historical time series would provide a more reliable measure of store similarity.

- **Statistical significance:** Formal hypothesis testing and confidence intervals were not calculated. Observed revenue differences should therefore not be interpreted as statistically significant trial effects.

- **Causal attribution:** Aggregate trial-period comparisons do not isolate the impact of the merchandising intervention from existing differences between stores.

- **Purchasing frequency:** Transaction record counts were used as a proxy for purchasing activity. Future analysis should use distinct transaction identifiers to measure actual purchase frequency.

- **Outlier treatment:** Records exceeding selected quantity and sales thresholds were removed. Sensitivity analysis would help establish whether alternative thresholds materially affect the findings.

- **Customer segmentation:** Further analysis of spending per customer, segment size and pack size preferences would strengthen customer-specific promotional recommendations.

A future iteration could incorporate baseline-adjusted comparisons, difference-in-differences analysis and statistical testing to establish a more robust estimate of merchandising trial effectiveness.

---

## Repository Structure

| Task | Description |
|---|---|
| [Task 1 — Data Cleaning and Exploration](Task%201%20-%20Data%20Cleaning%20and%20Exploration) | Data preparation, feature engineering, customer segmentation and exploratory analysis |
| [Task 2 — Retail Strategy and Analytics](Task%202%20-%20Retail%20Strategy%20and%20Analytics) | Control store selection, performance benchmarking and trial evaluation |
| [Task 3 — Retail Analytics Presentation](Task%203%20-%20Retail%20Analytics%20Presentation) | Executive reporting, commercial insights and strategic recommendations |

Each task contains its own supporting documentation and analytical deliverables.

---

## Project Context

Completed as part of the **Quantium Data Analytics Job Simulation on Forage**.

This project represents a simulated commercial analytics engagement. The recommendations identify potential business opportunities and future actions rather than verified financial improvements resulting from an implemented commercial strategy.
