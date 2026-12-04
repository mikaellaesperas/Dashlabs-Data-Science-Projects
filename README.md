# Healthcare Operations Data Science Portfolio

Two end-to-end data science projects built on **100% synthetic clinic and diagnostic lab data** across **13 synthetic client datasets** (`client_syn_01` through `client_syn_13`). All patient identifiers, clinic labels, orders, and monetary figures are fabricated to mirror real healthcare laboratory operations safely without exposing real patient or financial records.

---

## Project 03: Patient Segmentation

**Objective:** Segment **2,719** deduplicated synthetic patients across **13** clinic datasets into **5** actionable behavioral groups using visit frequency, spending, test/service variety, and discount habits so clinic teams can tailor recall reminders, care follow-ups, and service bundles.

### Methodology & Pipeline
- **Data Sources & Deduplication:** Consolidated four table groups across 13 unique synthetic client datasets—`patients` (`_id`, `age`, `sex`, `civil_status`; 2,719 rows), `orders` (`patient_id`, `total_amount`, `total_discount`, `is_cancelled`; 11,841 rows with 10,973 active and 868 cancelled excluded), `order_items` (`patient_id`, `product_name`; 20,354 rows), and `patient_services` (`patient_id`, `service_name`; 20,354 rows, aligned with unique products).
- **Patient-Level Aggregation:** Rolled transaction and service records up to **one row per patient** (2,719 rows) with five engineered features: `visit_count`, `total_spend`, `avg_spend`, `unique_services`, and `discount_ratio` (`total_discount / total_spend`, safely set to `0.0` where spend is zero). Demographics (`age`, `sex`, `civil_status`) were held out of clustering and used for post-hoc profiling.
- **Scaling & Clustering:** Standardized numeric features with `StandardScaler` so large monetary fields would not dominate visit counts, evaluated K-Means across $K = 3\text{...}8$ (`random_state=42`, `n_init=10`), selected **$K = 5$** for behavioral interpretability, and projected onto 2D PCA components for visualization.

### Results & Cluster Profiles ($K = 5$)
- **Model Fit:** $K = 5$ achieved a **0.363** silhouette score (within $K = 3\text{...}8$ silhouette scores of 0.444 at $K=3$, 0.458 at $K=4$, 0.363 at $K=5$, 0.359 at $K=6$, 0.374 at $K=7$, and 0.321 at $K=8$), with the first two PCA components explaining **74.9%** of total variance.

| Cluster & Behavioral Label | Patients | Avg Visits | Total Spend | Avg Spend | Unique Svcs | Disc. Ratio | Avg Age |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Group 0: Low-Visit / One-Time** | 1,194 | 1.48 | 2,604.10 | 1,710.61 | 2.30 | 0.01 | 41.13 |
| **Group 1: Older Steady Monitors** | 793 | 5.14 | 9,689.74 | 1,957.65 | 5.33 | 0.05 | 51.61 |
| **Group 2: High-Spend / Big-Bill** | 30 | 3.87 | 38,579.45 | 12,315.85 | 4.57 | 0.01 | 45.10 |
| **Group 3: Discount-Heavy Visitors** | 211 | 1.84 | 3,422.99 | 1,818.04 | 2.47 | 0.31 | 43.26 |
| **Group 4: Frequent Multi-Service** | 491 | 9.42 | 19,840.93 | 2,137.15 | 8.95 | 0.05 | 42.44 |

### Key Insights & Next Steps
- **Retention & Repeat Volume:** Group 0 (1,194 patients, 43.91%) is the largest retention opportunity with low visits (1.48 avg), while Group 4 (491 patients or 18.06%; 9.42 visits, 8.95 services) and Group 1 (793 patients or 29.17%; 5.14 visits, 51.61 avg age) anchor recurring utilization.
- **Distinct Billing & Demographic Balance:** Group 2 (30 patients, 1.1%) stands out on PC2 with high per-visit spend (12,315.85 avg) across panels such as Lipid Panel, HbA1c, and Fasting Blood Sugar, while Group 3 (211 patients, 7.76%) shows a 0.31 discount ratio; post-hoc checks confirmed `sex` and `civil_status` are evenly distributed across clusters.
- **Next Steps:** Automate recall campaigns for Groups 0 and 1, build wellness bundles around frequently ordered panels for Groups 2 and 4, add a supervised churn/lapse layer for repeat cohorts, and do early-visit segment assignment using the saved `StandardScaler` and `KMeans` pipeline.

---

## Project 05: Revenue & Discount Anomaly Detection

**Objective:** Provide an **audit-support triage workflow** across **11,841** synthetic clinic orders to surface unusual discount ratios or high order totals for human finance/operations review rather than treating every flag as automatic fraud.

### Methodology & Pipeline
- **Data Sources & Deduplication:** Loaded order tables (`client_syn_01_orders.xlsx` through `client_syn_13_orders.xlsx`), deduplicated overlapping directory paths to **11,841** unique orders, and examined `total_amount`, `total_discount`, `is_cancelled`, `created_at`, `branch_ids`, and `patient_id`.
- **Feature Engineering:** Computed `discount_ratio` (`total_discount / total_amount`, with zero/missing totals safely set to `0.0`) and `log_amount` (`log(1 + total_amount)`) to normalize discount share and compress right-skewed order totals.
- **Dual Anomaly Detectors & Agreement:** Applied a Z-score filter ($|z| > 3$ on `discount_ratio`) alongside an `IsolationForest` model (`contamination=0.025` on `log_amount` and `discount_ratio`), using detector agreement (`flag_both`) as a high-confidence review queue.

### Results & Outlier Highlights
- **Summary Metrics (11,841 Orders):** Baseline mean discount ratio is **5.42%**. Isolation Forest flagged **293** orders (**2.47%**), Z-score ($|z| > 3$) flagged **160** orders (**1.35%**), and **160** orders (**1.35%**) appeared in high-confidence overlap where both methods agreed (capturing all 160 Z-score flags plus 133 additional Isolation Forest outliers driven largely by high order totals).
- **Sample Flagged Receipts:** Overlapping flags included extreme discount ratios around **94.59%–94.87%** (including cancelled order `is_cancelled = 1` in `client_syn_10_orders.xlsx`), whereas Isolation Forest-only flags included high-amount orders such as `83,369.74` (0.00% discount, `client_syn_05_orders.xlsx`), `70,961.04` (0.00% discount, `client_syn_11_orders.xlsx`), and `67,107.14` (1.84% discount, `client_syn_08_orders.xlsx`).

### Key Insights
- **Complementary Coverage & Context:** Z-score isolates extreme discount percentages while Isolation Forest catches large order totals with little or no discount; inspecting context (`is_cancelled`, promotions, or legitimate corporate/bulk packages) prevents false assumptions.
- **Next Steps:** Add point-of-sale prompts or supervisor approval for steep discounts (e.g., >30%), schedule batch exports into a finance review queue enriched with cashier, branch, and promo metadata, and monitor branch/seasonal trends.

---

## Disclaimer
All metrics, cluster profiles, and flagged orders presented above are based entirely on synthetic data created for educational and portfolio demonstration purposes. These results are intended to showcase analytical methodology and do not reflect real-world clinical or financial outcomes.
