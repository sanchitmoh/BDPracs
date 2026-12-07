# BDPracs

Power BI Business Intelligence & Big Data Practicals documentation:
1. [Banking Fraud Detection Dashboard (Power BI)](#part-1-banking-fraud-detection-dashboard-power-bi)
2. [Customer Segmentation Dashboard (Power BI)](#part-2-customer-segmentation-dashboard-power-bi)
3. [Interactive Retail Sales Analytics Dashboard (Power BI)](#part-3-interactive-retail-sales-analytics-dashboard-power-bi)
4. [Financial Analytics Dashboard (Power BI)](#part-4-financial-analytics-dashboard-power-bi)
5. [Executive Performance Dashboard (Power BI)](#part-5-executive-performance-dashboard-power-bi)

---

## Part 1: Banking Fraud Detection Dashboard (Power BI)

An interactive Power BI Business Intelligence dashboard built on `fraud_analysis_report.csv` to analyze banking transaction patterns, uncover fraud risk factors, and evaluate fraud detection system performance (confusion matrix, precision, recall, and accuracy).

---

### 1. Project Objectives

- **Monitor transaction volume and fraud exposure** using headline KPI cards (total transactions, fraud count, fraud rate, and financial impact).
- **Identify behavioral and contextual fraud drivers** across merchant categories, transaction hours, transaction amounts, foreign activity, location mismatches, and device trust scores.
- **Evaluate detection system effectiveness** by comparing actual fraud labels (`is_fraud`) against system alerts (`flagged_fraud`).
- **Demonstrate why accuracy alone is misleading** on imbalanced fraud datasets.

---

### 2. Dataset Overview & Schema

The dataset (`fraud_analysis_report.csv`) contains **10,000 transactions**, **11 columns**, and **0 missing values**:

- **Total Transactions:** `10,000`
- **Legitimate Transactions (`is_fraud = 0`):** `9,849`
- **Actual Fraud Transactions (`is_fraud = 1`):** `151` (`1.51%` fraud rate)
- **Flagged Transactions (`flagged_fraud = 1`):** `100`
- **Total Transaction Amount:** `1,759,498.49` (currency unspecified)
- **Actual Fraud Amount:** `32,643.63`
- **Merchant Categories:** `Electronics`, `Travel`, `Grocery`, `Food`, `Clothing`

| Column | Power Query Data Type | Description |
| --- | --- | --- |
| `transaction_id` | Whole Number | Unique identifier for each transaction |
| `amount` | Decimal Number | Monetary value of the transaction |
| `transaction_hour` | Whole Number | Hour of the day (`0`–`23`) when the transaction occurred |
| `merchant_category` | Text | Merchant sector (`Electronics`, `Travel`, `Grocery`, `Food`, `Clothing`) |
| `foreign_transaction` | Whole Number | Binary flag (`1` = foreign transaction, `0` = domestic) |
| `location_mismatch` | Whole Number | Binary flag (`1` = location mismatch detected, `0` = no mismatch) |
| `device_trust_score` | Whole Number | Trust score assigned to the device used |
| `velocity_last_24h` | Whole Number | Number of transactions in the last 24 hours |
| `cardholder_age` | Whole Number | Age of the cardholder |
| `is_fraud` | Whole Number | Ground-truth label (`1` = actual fraud, `0` = legitimate) |
| `flagged_fraud` | Whole Number | Detection system output (`1` = flagged, `0` = not flagged) |

---

### 3. Step-by-Step Guide to Build the Dashboard

#### Step 1: Import the CSV into Power BI Desktop

1. Open **Power BI Desktop**.
2. Go to **Home → Get Data → Text/CSV**.
3. Select `fraud_analysis_report.csv` and click **Open**.
4. In the preview window, click **Transform Data** (instead of **Load**) to open the **Power Query Editor**.

> **Why Transform Data first?** Always inspect column data types and check for anomalies before loading into the data model. Numerical IDs, decimals, and binary flags must have the right types so aggregations and DAX filters behave properly.

---

#### Step 2: Check and Clean Data in Power Query

1. Verify the row/column profile (**10,000 rows**, **11 columns**, **0 missing/null values**).
2. Confirm every column matches the **Power Query Data Type** listed in Section 2 (especially `amount` as **Decimal Number** and all integer/flag columns as **Whole Number**).
3. **Do not remove or filter out rows where `is_fraud = 1` or `flagged_fraud = 1`.** Even though fraud cases are rare (`1.51%`), they are the core target of the analysis—removing them as "outliers" would invalidate the entire dashboard.
4. Click **Home → Close & Apply** to load the table into Power BI.

---

#### Step 3: Create Core KPI DAX Measures

1. Switch to **Report View** (or **Table View**).
2. In the top ribbon, click **Home → New measure** (or **Modeling → New measure**, or right-click `fraud_analysis_report` in the **Data** pane → **New measure**).
3. In the DAX formula bar that opens at the top, paste the measure formula and press **Enter** to save it.
4. *(Replace `'fraud_analysis_report'` if Power BI assigned a different table name.)*

1. **Total Transactions**
   ```dax
   Total Transactions = COUNTROWS('fraud_analysis_report')
   ```
   - *Formatting:* Select the measure in the **Data** pane → **Measure tools → Format → Whole number** → enable the comma separator (`,`).
   - *Explanation:* Counts every row in the dataset (`10,000`).

2. **Actual Fraud Transactions**
   ```dax
   Actual Fraud Transactions =
   CALCULATE(
       COUNTROWS('fraud_analysis_report'),
       'fraud_analysis_report'[is_fraud] = 1
   )
   ```
   - *Formatting:* **Whole number** with comma separator.
   - *Explanation:* Uses `CALCULATE` to modify filter context and count only confirmed fraud transactions (`151`).

3. **Legitimate Transactions**
   ```dax
   Legitimate Transactions =
   CALCULATE(
       COUNTROWS('fraud_analysis_report'),
       'fraud_analysis_report'[is_fraud] = 0
   )
   ```
   - *Formatting:* **Whole number** with comma separator.
   - *Explanation:* Counts confirmed legitimate transactions (`9,849`).

4. **Fraud Rate**
   ```dax
   Fraud Rate = DIVIDE([Actual Fraud Transactions], [Total Transactions], 0)
   ```
   - *Formatting:* Select `Fraud Rate` → **Measure tools → Format → Percentage (`%`)** → set decimal places to **`2`**.
   - *Explanation:* `DIVIDE` safely calculates the percentage of fraudulent transactions (`1.51%`) and returns `0` if the denominator is zero (preventing divide-by-zero errors when slicers return empty subsets).

5. **Flagged Transactions**
   ```dax
   Flagged Transactions =
   CALCULATE(
       COUNTROWS('fraud_analysis_report'),
       'fraud_analysis_report'[flagged_fraud] = 1
   )
   ```
   - *Formatting:* **Whole number** with comma separator.
   - *Explanation:* Counts how many transactions the detection system flagged as suspicious (`100`).

6. **Total Transaction Amount**
   ```dax
   Total Transaction Amount = SUM('fraud_analysis_report'[amount])
   ```
   - *Formatting:* **Decimal number**, set to **`2`** decimal places with comma separator (avoid currency symbol unless currency is confirmed).
   - *Explanation:* Sums the monetary value across all transactions (`1,759,498.49`).

7. **Actual Fraud Amount**
   ```dax
   Actual Fraud Amount =
   CALCULATE(
       SUM('fraud_analysis_report'[amount]),
       'fraud_analysis_report'[is_fraud] = 1
   )
   ```
   - *Formatting:* **Decimal number**, **`2`** decimal places with comma separator.
   - *Explanation:* Quantifies total financial exposure from confirmed fraud (`32,643.63`).

---

#### Step 4: Build the Top KPI Cards

1. Switch to **Report View** (top icon on the left sidebar) and click an empty area on the canvas.
2. In the **Visualizations** pane, click the **Card** icon (the rectangle showing `123`).
3. From the **Data** pane, drag `Total Transactions` into the **Fields** well of the Card visual.
4. Format the card: click the **Format your visual** (paintbrush) icon → **Visual**:
   - **Callout value:** Adjust font size (e.g., `24–28 pt`), set **Display units** to **None** (for `10,000`, `151`, `100`) or **Thousands/Millions** (for large amounts).
   - **Category label:** Keep **On** (or turn **Off** and enable **General → Title → On** for custom card titles like `Total Transactions`).
   - **General → Effects → Visual border / Shadow:** Turn **On** with rounded corners (`8 px`) for clean card separation.
5. Repeat Steps 2–4 to create cards for **Actual Fraud Transactions**, **Fraud Rate**, **Flagged Transactions**, **Total Transaction Amount**, and **Actual Fraud Amount**, and align them evenly across the top row (**Format → Align → Distribute horizontally**).

Expected unfiltered headline values:
- **Total Transactions:** `10,000`
- **Actual Fraud Transactions:** `151`
- **Fraud Rate:** `1.51%`
- **Flagged Transactions:** `100`
- **Total Transaction Amount:** `1.76M` (`1,759,498.49`)
- **Actual Fraud Amount:** `32.64K` (`32,643.63`)

---

#### Step 5: Build the Fraud Analysis Visualizations

> **General Chart-Building Workflow:** Always click an **empty space** on the report canvas before selecting a new chart icon in the **Visualizations** pane (clicking a chart icon while an existing chart is selected will convert the existing chart instead of creating a new one).

1. **Visual 1: Fraud vs. Legitimate Transactions (Donut Chart)**
   - **Purpose:** Show the class imbalance between legitimate (`0`) and fraudulent (`1`) transactions.
   - **Step-by-step Setup:**
     1. Click an empty spot on the canvas and select the **Donut chart** icon in **Visualizations**.
     2. Drag `fraud_analysis_report[is_fraud]` into the **Legend** well.
     3. Drag `fraud_analysis_report[transaction_id]` into the **Values** well → click the small downward arrow next to `transaction_id` → select **Count** (or **Count (Distinct)**).
     4. Open **Format your visual (paintbrush) → Visual**:
        - Turn **Data labels → On** and set **Label contents** to **Data value, percent of total**.
        - Under **Slices**, assign **Blue/Green** to `0` (Legitimate) and **Red** to `1` (Fraud).
     5. Go to **General → Title** → set text to `Fraud vs Legitimate Transactions`.
   - **Interpretation:** Highlights that fraud accounts for only `1.51%` (`151` of `10,000`), visually demonstrating dataset imbalance.

2. **Visual 2: Fraud Transactions by Merchant Category (Clustered Bar Chart)**
   - **Purpose:** Identify which merchant sectors experience the highest fraud volume.
   - **Step-by-step Setup:**
     1. Click an empty spot and select **Clustered bar chart**.
     2. Drag `merchant_category` into **Y-axis**.
     3. Drag `transaction_id` into **X-axis** → click the field dropdown → set aggregation to **Count**.
     4. Apply a visual-level filter for fraud only:
        - Open the **Filters** pane (to the left of **Visualizations**).
        - Drag `is_fraud` into **Filters on this visual**.
        - Set **Filter type** to **Basic filtering** and check only **`1`**.
     5. Click the visual's **`...` (More options)** menu → **Sort axis → Count of transaction_id → Sort descending**.
     6. Under **Format your visual → Visual**, turn **Data labels → On** and set **Bars → Color** to Red.
     7. Under **General → Title**, rename to `Fraud Transactions by Merchant Category`.
   - **Interpretation:** Reveals fraud concentrations across `Electronics`, `Travel`, `Grocery`, `Food`, and `Clothing` to help prioritize category-level controls.

3. **Visual 3: Fraud Distribution by Hour (Clustered Column Chart)**
   - **Purpose:** Pinpoint peak hours (`0`–`23`) of fraudulent activity.
   - **Step-by-step Setup:**
     1. Click an empty spot and select **Clustered column chart**.
     2. Drag `transaction_hour` into **X-axis**.
     3. Drag `transaction_id` into **Y-axis** → click the dropdown → set aggregation to **Count**.
     4. In the **Filters** pane, drag `is_fraud` into **Filters on this visual** → **Basic filtering** → check **`1`**.
     5. In **Format your visual → Visual → X-axis**, change **Type** to **Categorical** (if Power BI displays continuous spacing) and sort ascending by `transaction_hour` (`... → Sort axis → transaction_hour → Sort ascending`) so hours run cleanly `0` to `23`.
     6. Turn **Data labels → On** and rename the title to `Fraud Distribution by Hour`.
   - **Interpretation:** Shows whether fraud spikes during late-night or off-peak hours when cardholders are less likely to notice immediate alerts.

4. **Visual 4: Foreign vs. Domestic Fraud (Stacked Column Chart)**
   - **Purpose:** Evaluate whether cross-border transactions carry a higher fraud share.
   - **Step-by-step Setup:**
     1. Click an empty spot and select **Stacked column chart** (or **100% Stacked column chart** to compare proportions directly).
     2. Drag `foreign_transaction` (`0` = Domestic, `1` = Foreign) into **X-axis**.
     3. Drag `transaction_id` into **Y-axis** → set aggregation to **Count**.
     4. Drag `is_fraud` into **Legend**.
     5. In **Format your visual → Visual → Columns**, color `0` Blue/Green and `1` Red, turn **Data labels → On**, and set title to `Foreign vs Domestic Fraud`.
   - **Interpretation:** Compares fraudulent vs. legitimate counts across domestic and foreign transactions.

5. **Visual 5: Device Trust Score vs. Transaction Amount (Scatter Chart)**
   - **Purpose:** Detect unusual clusters of low device trust scores and high transaction amounts.
   - **Step-by-step Setup:**
     1. Click an empty spot and select **Scatter chart**.
     2. Drag `device_trust_score` into **X-axis**.
     3. Drag `amount` into **Y-axis**.
     4. Drag `is_fraud` into **Legend**.
     5. Drag `transaction_id` into **Values** (or **Details**, depending on your Power BI version) so each transaction plots as an individual point instead of being averaged.
     6. If Power BI still summarizes X/Y values, click the dropdowns on `device_trust_score` and `amount` and select **Don't summarize**.
     7. Color `is_fraud = 1` Red and `0` Blue/Green, and set title to `Device Trust Score vs Transaction Amount`.
   - **Interpretation:** Fraudulent transactions often cluster in lower device trust ranges or exhibit distinct amount patterns compared to legitimate traffic.

6. **Visual 6: Location Mismatch Analysis (Clustered Column Chart)**
   - **Purpose:** Measure how strongly billing/IP/terminal location mismatches correlate with fraud.
   - **Step-by-step Setup:**
     1. Click an empty spot and select **Clustered column chart**.
     2. Drag `location_mismatch` (`0` = No mismatch, `1` = Mismatch) into **X-axis**.
     3. Drag `transaction_id` into **Y-axis** → set aggregation to **Count**.
     4. Drag `is_fraud` into **Legend**.
     5. Turn **Data labels → On** and set title to `Location Mismatch vs Fraud`.
   - **Interpretation:** Helps assess whether `location_mismatch = 1` is a reliable fraud indicator.

7. **Visual 7: Fraud by Transaction Amount (Clustered Column Chart with Bins)**
   - **Purpose:** Understand how fraud is distributed across transaction size brackets.
   - **Step-by-step Setup:**
     1. In the **Data** pane, right-click `amount` → select **New group**.
     2. In the **Groups** dialog:
        - Set **Group type** to **Bin**.
        - Set **Bin Type** to **Size of bins** and enter **Bin size = `100`**.
        - Click **OK** (Power BI creates a new field `amount (bins)`).
     3. Click an empty spot on the canvas and select **Clustered column chart**.
     4. Drag `amount (bins)` into **X-axis**.
     5. Drag `transaction_id` into **Y-axis** → set aggregation to **Count**.
     6. Drag `is_fraud` into **Legend** (or filter `is_fraud = 1` in **Filters on this visual** if you want to inspect fraud-only amount brackets clearly).
     7. Sort ascending by `amount (bins)` and set title to `Fraud Distribution by Amount Bins`.
   - **Interpretation:** Grouping continuous amounts into bins prevents overcrowded axes and clarifies whether fraud concentrates in low-value testing or high-value purchases.

---

#### Step 6: Evaluate Fraud Detection Performance (Confusion Matrix & Metrics)

Comparing actual labels (`is_fraud`) with system flags (`flagged_fraud`) lets us measure how well the current detection rules/model perform.

**Confusion Matrix DAX Measures** *(create each via **Modeling → New measure**, format as **Whole number**)*:

```dax
True Positives =
CALCULATE(
    COUNTROWS('fraud_analysis_report'),
    'fraud_analysis_report'[is_fraud] = 1,
    'fraud_analysis_report'[flagged_fraud] = 1
)
```

```dax
False Positives =
CALCULATE(
    COUNTROWS('fraud_analysis_report'),
    'fraud_analysis_report'[is_fraud] = 0,
    'fraud_analysis_report'[flagged_fraud] = 1
)
```

```dax
False Negatives =
CALCULATE(
    COUNTROWS('fraud_analysis_report'),
    'fraud_analysis_report'[is_fraud] = 1,
    'fraud_analysis_report'[flagged_fraud] = 0
)
```

```dax
True Negatives =
CALCULATE(
    COUNTROWS('fraud_analysis_report'),
    'fraud_analysis_report'[is_fraud] = 0,
    'fraud_analysis_report'[flagged_fraud] = 0
)
```

**Evaluation Metrics** *(after creating each, select it → **Measure tools → Format → Percentage** with `2` decimal places)*:

```dax
Precision = DIVIDE([True Positives], [True Positives] + [False Positives], 0)
```
*Meaning:* Out of all transactions flagged by the system, what percentage were actually fraud?

```dax
Recall = DIVIDE([True Positives], [True Positives] + [False Negatives], 0)
```
*Meaning:* Out of all actual fraud cases, what percentage did the system successfully catch?

```dax
Accuracy = DIVIDE([True Positives] + [True Negatives], [Total Transactions], 0)
```
*Meaning:* Overall proportion of correct predictions (both fraud and legitimate).

**Actual Detection Performance Results:**

| Metric | Value | Meaning |
| --- | --- | --- |
| **True Positives (TP)** | `6` | Actual fraud correctly flagged |
| **False Positives (FP)** | `94` | Legitimate transactions wrongly flagged (false alarms) |
| **False Negatives (FN)** | `145` | Actual fraud missed by the system |
| **True Negatives (TN)** | `9,755` | Legitimate transactions correctly ignored |
| **Precision** | `6.00%` | Only `6` of `100` flagged alerts were real fraud |
| **Recall** | `3.97%` | Only `6` of `151` actual fraud cases were caught |
| **Accuracy** | `97.61%` | High due to class imbalance, not detection quality |

**How to Build the Confusion Matrix & Metric Cards:**
1. Click an empty spot and select the **Matrix** visual from **Visualizations**.
2. Drag `is_fraud` into **Rows**.
3. Drag `flagged_fraud` into **Columns**.
4. Drag `transaction_id` into **Values** → click its dropdown → select **Count**.
5. Format the Matrix: under **Format your visual → Visual → Grid / Row & Column subtotals**, keep **Row & Column grand totals On** so `151`, `100`, and `10,000` totals appear cleanly, and increase font size under **Values** for readability.
6. Add three small **Card** visuals next to the Matrix for `Precision` (`6.00%`), `Recall` (`3.97%`), and `Accuracy` (`97.61%`).

> **Key Analytical Takeaway (The Accuracy Paradox):**
> Even though **Accuracy is 97.61%**, the system catches only **6 out of 151** fraud cases (`3.97%` recall) and generates **94 false alarms** (`6.00%` precision). Because `98.49%` of transactions are legitimate, a naive model that flags almost nothing can still achieve ~98% accuracy. Therefore, **Precision**, **Recall**, and the **Confusion Matrix**—not Accuracy—must drive fraud model evaluation.

---

#### Step 7: Add Slicers for Interactivity

Add five **Slicer** visuals so stakeholders can filter all KPI cards, charts, and the confusion matrix dynamically:

1. Click an empty area on the canvas and select the **Slicer** icon (funnel/filter icon) in **Visualizations**.
2. Drag the target column into the **Field** well.
3. Configure the slicer style under **Format your visual → Visual → Slicer settings → Options → Style**:

| Slicer Label | Column | Recommended Style |
| --- | --- | --- |
| Merchant Category | `merchant_category` | **Dropdown** or **Tile** |
| Transaction Hour | `transaction_hour` | **Between** (range slider `0`–`23`) |
| Foreign Transaction | `foreign_transaction` | **Tile** (`0`, `1`) |
| Location Mismatch | `location_mismatch` | **Tile** (`0`, `1`) |
| Actual Fraud | `is_fraud` | **Tile** (`0`, `1`) |

4. *(Optional)* Enable **Selection → Show "Select all" option → On** so users can reset multi-selections quickly.
5. **Verify Interactions:** Select `Travel` in Merchant Category and `1` in Location Mismatch, and confirm all KPI cards, charts, and the confusion matrix recalculate. If any visual does not update, select the slicer → **Format → Edit interactions** → ensure the **Filter** icon (not **None**) is active above each visual.

---

#### Step 8: Arrange and Format the Final Dashboard

Recommended visual layout:

```text
+-------------------------------------------------------------------------+
|                  BANKING FRAUD DETECTION DASHBOARD                      |
+------------+-------------+-------------+-------------+------------------+
| 10,000     | 151         | 1.51%       | 100         | 32.64K / 1.76M   |
| Total Txns | Actual Fraud| Fraud Rate  | Flagged     | Fraud / Total Amt|
+------------+-------------+-------------+-------------+------------------+
| Slicers: Merchant Category | Hour | Foreign Txn | Location Mismatch     |
+--------------------------+-----------------------+----------------------+
| Fraud vs Legitimate      | Fraud by Merchant     | Fraud by Hour        |
| (Donut Chart)            | (Clustered Bar)       | (Clustered Column)   |
+--------------------------+-----------------------+----------------------+
| Foreign vs Domestic      | Device Trust vs Amt   | Confusion Matrix &   |
| (Stacked Column)         | (Scatter Chart)       | Precision/Recall KPIs|
+--------------------------+-----------------------+----------------------+
```

**Design & Formatting Tips:**
- Use a clean light (`#FFFFFF` / `#F8FAFC`) or dark navy (`#0F172A`) canvas.
- Apply consistent semantic colors: **Red** for fraud (`is_fraud = 1`), **Blue/Green** for legitimate (`is_fraud = 0`), and **Amber** for flagged alerts.
- Keep KPI cards aligned in a single top row with clear titles and formatted units.

---

#### Step 9: Save and Export

1. Click **File → Save As** and save as `Banking_Fraud_Detection_Dashboard.pbix` (or `FraudDetection.pbix`).
2. To share a static report for submission, click **File → Export → Export to PDF**.

---

### 4. Key Insights & Limitations (Report / Viva Summary)

#### Key Insights
1. **Low Fraud Prevalence:** Out of `10,000` transactions, `151` are fraudulent (`1.51%`), totaling `32,643.63` out of `1,759,498.49`.
2. **Severe Under-Detection:** The current system flagged `100` transactions, catching only `6` actual fraud cases (`3.97%` recall) while missing `145` fraudulent transactions.
3. **High False Alarm Rate:** `94` of the `100` flagged transactions were legitimate (`6.00%` precision), creating unnecessary customer friction and manual review overhead.
4. **Accuracy is Misleading:** A `97.61%` accuracy masks poor fraud capture because legitimate transactions dominate the dataset.

#### Dataset Limitations
- **No Transaction Date Column:** The dataset only provides `transaction_hour` (`0`–`23`), so hourly patterns can be analyzed, but daily, weekly, or monthly fraud trends cannot be plotted.
- **Unspecified Currency:** The `amount` column has no currency metadata; avoid hardcoding currency symbols (e.g., `$`, `₹`, `£`) unless confirmed by the data source.

---

### 5. Recommended Build Checklist

- [ ] Import `fraud_analysis_report.csv` via Power Query and validate all 11 data types (keep all fraud/flagged rows).
- [ ] Create the 7 core KPI DAX measures and place KPI cards at the top.
- [ ] Build the 7 behavioral/exploratory visuals (including binned `amount` groups).
- [ ] Create `True Positives`, `False Positives`, `False Negatives`, `True Negatives`, `Precision`, `Recall`, and `Accuracy` measures.
- [ ] Add the Confusion Matrix visual and Precision/Recall callouts.
- [ ] Add slicers, apply consistent color coding, save `.pbix`, and export to PDF.

---

## Part 2: Customer Segmentation Dashboard (Power BI)

An interactive Power BI Business Intelligence dashboard built on `customer_segments.csv` to visualize RFM (Recency, Frequency, Monetary) customer segments, compare segment value, and identify high-value or at-risk customers.

> **Note:** `customer_segments.csv` already contains precomputed RFM scores (`R_Score`, `F_Score`, `M_Score`, `RFM_Score`) and `Segment` labels from `CustomerSegmentation.ipynb`. You do **not** need to recalculate RFM scores in Power BI.

---

### 1. Project Objectives

- **Profile the customer base** by tracking distinct identified customers, average spend, and average purchase frequency.
- **Compare customer segments** (`Champions`, `Loyal Customers`, `Potential Customers`, `At Risk`) by headcount and average/total monetary contribution.
- **Explore behavioral relationships** between purchase frequency and monetary value at the individual customer level.
- **Enable drill-down targeting** via an interactive details table and RFM slicers so marketing teams can act on specific segments.

---

### 2. Dataset Overview & Schema

The dataset (`customer_segments.csv`) contains **4,038 records**, **10 columns**, and **0 missing values**.

- **Total Records:** `4,038` (`4,037` identified customers + `1` unknown customer aggregate record with `Customer ID = -1`)
- **Customer Segments:** `4` (`At Risk`, `Potential Customers`, `Loyal Customers`, `Champions`)
- **Identified Customers (`Customer ID <> -1`):** `4,037`
- **Overall Average Monetary (`Customer ID <> -1`):** `1,901.91`
- **Overall Average Frequency (`Customer ID <> -1`):** `4.10`
- **Total Monetary Value (`Customer ID <> -1`):** `7,678,029.04`

| Segment | Total Records (Raw) | Identified Customers (`<> -1`) | Avg Monetary (`<> -1`) |
| --- | --- | --- | --- |
| At Risk | `1,209` | `1,209` | `259.79` |
| Potential Customers | `1,001` | `1,001` | `682.88` |
| Loyal Customers | `983` | `983` | `1,408.66` |
| Champions | `845` | `844` | `6,274.48` |
| **Total** | **4,038** | **4,037** | **1,901.91** |

| Column | Power Query Data Type | Description |
| --- | --- | --- |
| `Customer ID` | Whole Number | Unique customer identifier (`-1` represents unknown/unassigned transactions) |
| `LastPurchase` | Date/Time | Timestamp of the customer's most recent purchase |
| `Frequency` | Whole Number | Total number of distinct purchases/invoices |
| `Monetary` | Decimal Number | Total monetary spend by the customer |
| `Recency` | Whole Number | Days elapsed since the customer's last purchase (lower = more recent) |
| `R_Score` | Whole Number | Recency score (`1`–`5`, higher = more recent) |
| `F_Score` | Whole Number | Frequency score (`1`–`5`, higher = more frequent) |
| `M_Score` | Whole Number | Monetary score (`1`–`5`, higher = higher spend) |
| `RFM_Score` | Whole Number | Combined RFM score (`R_Score + F_Score + M_Score`) |
| `Segment` | Text | Assigned RFM customer segment |

> **Why exclude `Customer ID = -1`?**
> In `customer_segments.csv`, `Customer ID = -1` aggregates anonymous/missing-ID retail transactions (`Frequency = 1,570`, `Monetary = 1,149,028.70`, assigned to `Champions`). Keeping `-1` in customer-level metrics would falsely inflate `Champions` headcount (`845` instead of `844`) and severely skew average spend and frequency.

---

### 3. Step-by-Step Guide to Build the Dashboard

#### Step 1: Import `customer_segments.csv` into Power BI Desktop

1. Open **Power BI Desktop**.
2. Click **Home → Get Data → Text/CSV**.
3. Select `customer_segments.csv` and click **Open**.
4. Click **Transform Data** to open **Power Query Editor**.
5. Verify all column names and set the **Power Query Data Type** for each column as shown in Section 2 (converting `Customer ID` from decimal `-1.0` / `12346.0` to **Whole Number**).
6. Click **Home → Close & Apply**.

---

#### Step 2: Rename the Table

In the **Data** pane on the right:

1. Right-click the imported `customer_segments` table.
2. Select **Rename** and change it to `CustomerSegments`.

All DAX formulas below reference `CustomerSegments`.

---

#### Step 3: Create KPI DAX Measures

1. In **Report View**, right-click `CustomerSegments` in the **Data** pane → **New measure** (or go to **Modeling → New measure**).
2. Paste each DAX formula into the formula bar, press **Enter**, and apply formatting from the **Measure tools** ribbon.
3. Each measure uses `CALCULATE` with `CustomerSegments[Customer ID] <> -1` so the unknown-customer bucket is consistently excluded from customer-level KPIs without deleting raw source rows.

1. **Distinct Customers**
   ```dax
   Distinct Customers =
   CALCULATE(
       DISTINCTCOUNT(CustomerSegments[Customer ID]),
       CustomerSegments[Customer ID] <> -1
   )
   ```
   - *Formatting:* **Whole number** with comma separator.
   - *Explanation:* Counts unique identified customers (`4,037`).

2. **Average Monetary**
   ```dax
   Average Monetary =
   CALCULATE(
       AVERAGE(CustomerSegments[Monetary]),
       CustomerSegments[Customer ID] <> -1
   )
   ```
   - *Formatting:* **Decimal number** (or Currency `£`), **`2`** decimal places with comma separator.
   - *Explanation:* Calculates mean customer spend (`1,901.91`), avoiding distortion from the `1.15M` anonymous `-1` record.

3. **Average Frequency**
   ```dax
   Average Frequency =
   CALCULATE(
       AVERAGE(CustomerSegments[Frequency]),
       CustomerSegments[Customer ID] <> -1
   )
   ```
   - *Formatting:* **Decimal number**, **`2`** decimal places.
   - *Explanation:* Calculates mean purchase count per customer (`4.10`).

4. **Customer Count**
   ```dax
   Customer Count =
   CALCULATE(
       COUNTROWS(CustomerSegments),
       CustomerSegments[Customer ID] <> -1
   )
   ```
   - *Formatting:* **Whole number** with comma separator.
   - *Explanation:* Counts customer rows per segment while excluding `-1` (`Champions = 844` instead of `845`).

5. **Total Monetary**
   ```dax
   Total Monetary =
   CALCULATE(
       SUM(CustomerSegments[Monetary]),
       CustomerSegments[Customer ID] <> -1
   )
   ```
   - *Formatting:* **Decimal number** (or Currency `£`), **`2`** decimal places with comma separator.
   - *Explanation:* Computes total revenue across identified customers (`7,678,029.04`).

---

#### Step 4: Create the Top KPI Cards

1. Click an empty spot on the **Report View** canvas.
2. In **Visualizations**, select the **Card** visual.
3. Drag `Distinct Customers` into **Fields**.
4. Format under **Format your visual (paintbrush)**:
   - **Visual → Callout value:** Set **Display units** to **None** (for `4,037` and `4.10`) or **Auto/None** with `2` decimal places (for `1,901.91`).
   - **General → Title:** Turn **On** and name the card clearly (or use the built-in **Category label**).
5. Repeat to create three aligned KPI cards across the top:

| Card Title | Measure | Expected Unfiltered Value |
| --- | --- | --- |
| Total Customers | `Distinct Customers` | `4,037` |
| Average Monetary | `Average Monetary` | `1,901.91` |
| Average Frequency | `Average Frequency` | `4.10` |

---

#### Step 5: Create the Donut Chart — Customer Distribution by Segment

- **Purpose:** Show how identified customers are distributed across the four RFM segments.
- **Step-by-step Setup:**
  1. Click an empty area on the canvas and select the **Donut chart** icon in **Visualizations**.
  2. Drag `CustomerSegments[Segment]` into **Legend**.
  3. Drag `[Customer Count]` into **Values**.
  4. Open **Format your visual → Visual**:
     - Turn **Data labels → On** and set **Label contents** to **Data value, percent of total**.
     - Customize **Slices** colors so each segment is visually distinct (e.g., Green/Gold for `Champions`, Blue for `Loyal Customers`, Amber for `Potential Customers`, Red/Coral for `At Risk`).
  5. Go to **General → Title** and set text to `Customer Distribution by Segment`.
- **Expected Counts (excluding `Customer ID = -1`):**
  - `At Risk`: `1,209` (`29.95%`)
  - `Potential Customers`: `1,001` (`24.80%`)
  - `Loyal Customers`: `983` (`24.35%`)
  - `Champions`: `844` (`20.91%`) *(instead of `845` raw)*

---

#### Step 6: Create the Bar Chart — Average Monetary by Customer Segment

- **Purpose:** Compare per-customer spending power across segments.
- **Step-by-step Setup:**
  1. Click an empty area on the canvas and select **Clustered bar chart**.
  2. Drag `CustomerSegments[Segment]` into **Y-axis**.
  3. Drag `[Average Monetary]` into **X-axis**.
  4. Click the visual's **`...` (More options)** → **Sort axis → Average Monetary → Sort descending** so `Champions` appears at the top.
  5. Open **Format your visual → Visual → Data labels → On** so exact averages (`6,274.48`, `1,408.66`, `682.88`, `259.79`) display next to each bar.
  6. Under **General → Title**, rename the chart to `Average Monetary by Customer Segment`.
- **Why Average Monetary instead of Total Monetary?**
  Because segments have different customer counts (`1,209` in `At Risk` vs. `844` in `Champions`), `Average Monetary` gives an apples-to-apples comparison of value per customer (`6,274.48` for `Champions` vs. `259.79` for `At Risk`). You can optionally add a companion chart using `Total Monetary` to view total segment revenue.

---

#### Step 7: Create the Scatter Plot — Frequency vs. Monetary

- **Purpose:** Visualize the relationship between purchase frequency and total spend per customer.
- **Step-by-step Setup:**
  1. Click an empty area on the canvas and select **Scatter chart**.
  2. Drag `CustomerSegments[Frequency]` into **X-axis**.
  3. Drag `CustomerSegments[Monetary]` into **Y-axis**.
  4. Drag `CustomerSegments[Customer ID]` into **Values** (or **Details**, depending on your Power BI version).
  5. Drag `CustomerSegments[Segment]` into **Legend**.
  6. **Ensure individual customers are plotted (not aggregated):** Click the dropdown arrow on `Frequency` in **X-axis** and `Monetary` in **Y-axis** and verify both are set to **Don't summarize** (or keep `Customer ID` in **Values**/**Details** so each point is one customer).
  7. **Exclude `Customer ID = -1` via Filters pane:**
     - Open the **Filters** pane and drag `Customer ID` into **Filters on this visual** (or **Filters on all pages** to apply globally).
     - Change **Filter type** to **Advanced filtering**.
     - Under **Show items when the value**, choose **is not**, enter **`-1`**, and click **Apply filter**.
  8. Under **General → Title**, set title to `Frequency vs Monetary by Customer Segment`.
- **Interpretation:**
  - Moving right = higher purchase frequency.
  - Moving up = higher total monetary spend.
  - Upper-right points represent top `Champions` who buy frequently and spend heavily.

---

#### Step 8: Create the Customer Details Table

- **Purpose:** Provide an actionable, customer-level lookup table for targeted outreach.
- **Step-by-step Setup:**
  1. Click an empty area on the canvas and select the **Table** visual.
  2. Drag these columns into **Columns** in order: `Customer ID`, `Recency`, `Frequency`, `Monetary`, and `Segment`.
  3. Click the dropdown on `Customer ID`, `Recency`, `Frequency`, and `Monetary` in the **Columns** well and ensure they are set appropriately (for `Customer ID`, set **Don't summarize** so IDs aren't summed).
  4. In the **Filters** pane, drag `Customer ID` into **Filters on this visual** → **Advanced filtering** → **is not** **`-1`** → **Apply filter**.
  5. Click the `Monetary` column header inside the Table visual (or **`...` → Sort by → Monetary → Sort descending**) so the highest-spending identified customers appear at the top.
  6. Under **Format your visual → General → Title**, set text to `Customer Segmentation Details`.
- **Interpretation:** Allows teams to immediately spot top spenders and inspect how recently high-value or at-risk customers last purchased.

---

#### Step 9: Add Interactive Slicers

Add four **Slicer** visuals so users can dynamically filter segments and RFM thresholds:

1. Click an empty area on the canvas and select the **Slicer** icon in **Visualizations**.
2. Drag the column into **Field**.
3. Open **Format your visual → Visual → Slicer settings → Options → Style** and choose the style below:

| Slicer | Field | Recommended Style | Additional Setting |
| --- | --- | --- | --- |
| Segment | `CustomerSegments[Segment]` | **Dropdown** | Enable **Multi-select with CTRL** or **Show "Select all"** |
| Recency | `CustomerSegments[Recency]` | **Between** | Enables min–max slider (days since last purchase) |
| Frequency | `CustomerSegments[Frequency]` | **Between** | Enables min–max slider (purchase count) |
| Monetary | `CustomerSegments[Monetary]` | **Between** | Enables min–max slider (total spend) |

4. *(Global `-1` Exclusion Tip)* If you add `Customer ID is not -1` under **Filters on all pages** in the **Filters** pane, even the numeric slicers (`Recency`, `Frequency`, `Monetary`) will stay scoped cleanly to the `4,037` identified customers.

**Understanding the Slicers:**
- **Recency:** Lower values = more recent purchases.
- **Frequency:** Higher values = more repeat orders.
- **Monetary:** Higher values = greater cumulative spend.

---

#### Step 10: Arrange the Final Dashboard

Recommended report layout:

```text
+-------------------------------------------------------------------------+
|                    CUSTOMER SEGMENTATION DASHBOARD                      |
+-----------------------+-----------------------+-------------------------+
| 4,037                 | 1,901.91              | 4.10                    |
| Total Customers       | Average Monetary      | Average Frequency       |
+-----------------------+-----------------------+-------------------------+
| Slicers: Segment (Dropdown) | Recency | Frequency | Monetary (Between)  |
+------------------------------------+------------------------------------+
| Customer Distribution by Segment   | Average Monetary by Segment        |
| (Donut Chart)                      | (Clustered Bar Chart)              |
+------------------------------------+------------------------------------+
| Frequency vs Monetary              | Customer Segmentation Details      |
| (Scatter Chart)                    | (Sorted Table)                     |
+------------------------------------+------------------------------------+
```

**Save & Export:**
- Save the Power BI file as `Customer_Segmentation_Dashboard.pbix`.
- Export a static report via **File → Export → Export to PDF** if needed for submission.

---

### 4. Key Insights & Recommendations (Report / Viva Summary)

1. **Identified Customer Base:** Excluding the unknown `Customer ID = -1` aggregate yields **4,037** identified customers with an average spend of **1,901.91** and average purchase frequency of **4.10**.
2. **Largest Segment (`At Risk`):** `At Risk` is the largest group with **1,209** customers (`29.95%`), but has the lowest average spend (**259.79**). These customers are prime candidates for win-back and re-engagement campaigns.
3. **Highest-Value Segment (`Champions`):** Although `Champions` is the smallest segment (**844** customers, `20.91%`), it delivers by far the highest average spend (**6,274.48**)—over `24x` the average spend of `At Risk`. Retention and VIP perks are critical here.
4. **Growth Opportunities (`Loyal Customers` & `Potential Customers`):** `Loyal Customers` (**983** customers, avg **1,408.66**) can be nurtured with loyalty tiers and exclusive offers, while `Potential Customers` (**1,001** customers, avg **682.88**) can be nudged toward repeat purchases via personalized promotions.
5. **Analytical Caveat:** Segment labels describe historical RFM behavior (`LastPurchase`, `Frequency`, `Monetary`) and help prioritize marketing strategy, rather than guaranteeing the success rate of a specific campaign.

---

### 5. Recommended Build Checklist

- [ ] Import `customer_segments.csv` via Power Query, validate all 10 data types, and rename the table to `CustomerSegments`.
- [ ] Create all 5 DAX measures (`Distinct Customers`, `Average Monetary`, `Average Frequency`, `Customer Count`, `Total Monetary`) excluding `Customer ID = -1`.
- [ ] Build the 3 top KPI cards (`4,037` Total Customers, `1,901.91` Avg Monetary, `4.10` Avg Frequency).
- [ ] Create the Donut Chart (`Customer Distribution by Segment`) and Clustered Bar Chart (`Average Monetary by Customer Segment`).
- [ ] Create the Scatter Chart (`Frequency` vs `Monetary`, with `-1` excluded) and the sorted `Customer Segmentation Details` table.
- [ ] Add the 4 slicers (`Segment`, `Recency`, `Frequency`, `Monetary`), arrange the layout, and save as `Customer_Segmentation_Dashboard.pbix`.

---

## Part 3: Interactive Retail Sales Analytics Dashboard (Power BI)

An interactive Microsoft Power BI Desktop report built on `cleaned_retail_data.csv` (Online Retail II dataset) featuring a dedicated Date Table, revenue/profit/growth KPIs, interactive slicers, drill-down date hierarchies, and a product-level drill-through page.

---

### 1. Project Objectives & Dashboard Components

- **Revenue, Profit & Growth KPI Cards:** Monitor top-line revenue, estimated profit, and month-over-month (MoM) revenue growth.
- **Monthly Revenue Trend:** Track seasonality, peak sales months, and slowdowns over time.
- **Top-Performing Products & Country Sales:** Identify highest-earning products and core geographical markets.
- **Interactive Slicers, Drill-Down & Drill-Through:** Slice by Country/Year/Month, drill from Year down to Day inside visuals, and drill through to a dedicated `Product Details` report page.

---

### 2. Dataset Overview & Power BI Desktop Workspace

#### Power BI Desktop Interface Overview
1. Download and install **Microsoft Power BI Desktop** from the official Microsoft Power BI Desktop download page, then open a **Blank Report**.
2. Key workspace views:
   - **Report View:** Design dashboards, KPI cards, charts, and slicers.
   - **Table View:** Inspect imported tables, calculated columns, and row values.
   - **Model View:** Create and manage relationships between tables (`DateTable` and `Retail`).
   - **Visualizations Pane:** Choose chart types and configure formatting/drill controls.
   - **Data Pane:** Browse tables, columns, hierarchies, and DAX measures.

#### Dataset Profile (`cleaned_retail_data.csv`)
- **Raw CSV Size:** `1,028,761` rows, `11` columns, `0` missing values, covering `2009-12-01` to `2011-12-09`.
- **Included Return/Cancellation Rows in Raw CSV:** `19,104` cancelled invoices (`Invoice` starting with `C`), `19,863` rows with `Quantity <= 0`, and `1,744` rows with `Price <= 0`.
- **Filtered Sales Dataset (after Step 3.2 cleaning):** `1,007,913` valid sales rows, `40,077` distinct orders, `5,878` identified customers (`Customer ID <> "-1"`), and `20,476,260.45` in total sales revenue.

| Column | Power Query Data Type | Description |
| --- | --- | --- |
| `Invoice` | Text | Invoice number (prefix `C` indicates cancellation) |
| `StockCode` | Text | Product item code |
| `Description` | Text | Product name/description |
| `Quantity` | Whole Number | Units purchased per line item |
| `InvoiceDate` | Date/Time | Transaction timestamp (`DD-MM-YYYY HH:MM`) |
| `Price` | Decimal Number | Unit price |
| `Customer ID` | Text | Customer identifier (`-1` for unassigned/guest orders) |
| `Country` | Text | Customer country |
| `TotalAmount` | Decimal Number | Line-item revenue (`Quantity * Price`) |
| `Year` | Whole Number | Pre-extracted calendar year |
| `Month` | Whole Number | Pre-extracted calendar month number |

---

### 3. Step-by-Step Guide to Build the Dashboard

#### Step 1: Import `cleaned_retail_data.csv` & Clean Data in Power Query

1. Open Power BI Desktop and select **Home → Get Data → Text/CSV**.
2. Select `cleaned_retail_data.csv` and click **Transform Data** to open **Power Query Editor**.
3. Rename the table to `Retail` (if needed so all DAX formulas below match).
4. Verify the column data types listed in Section 2.
   > **Locale Tip for `InvoiceDate`:** `cleaned_retail_data.csv` stores dates in `DD-MM-YYYY HH:MM` format (e.g., `01-12-2009 07:45`). If your Windows/Power BI locale defaults to US (`MM-DD-YYYY`), right-click `InvoiceDate` → **Change Type → Using Locale...** → select **Date/Time** and **English (United Kingdom)** to prevent date parsing errors.
5. **Filter invalid transactions** so the sales dashboard reflects completed positive sales only:
   - Filter `Quantity` **greater than `0`**.
   - Filter `Price` **greater than `0`**.
   - Filter `Invoice` **does not begin with `C`** (excludes cancelled orders).
   - Confirm `TotalAmount` matches `Quantity * Price`.
   *(Note: If starting from the original two-sheet `online_retail_II.xlsx` workbook instead of `cleaned_retail_data.csv`, import both sheets and append them in Power Query before filtering.)*
6. Click **Home → Close & Apply**.

---

#### Step 2: Create a Dedicated `DateTable` & Relationship

A proper Date Table enables Power BI time-intelligence functions (`DATEADD`), chronological month sorting, and drill-down hierarchies.

1. **Create a date-only column on `Retail`:**
   Go to **Table View → New Column** and enter:
   ```dax
   InvoiceDateOnly = DATE( YEAR(Retail[InvoiceDate]), MONTH(Retail[InvoiceDate]), DAY(Retail[InvoiceDate]) )
   ```
   *Explanation:* Strips the time component from `InvoiceDate` so many-to-one matching with `DateTable[Date]` succeeds cleanly.

2. **Create `DateTable`:**
   Go to **Modeling → New Table** and enter:
   ```dax
   DateTable =
   ADDCOLUMNS(
       CALENDAR( MIN(Retail[InvoiceDateOnly]), MAX(Retail[InvoiceDateOnly]) ),
       "Year", YEAR([Date]),
       "Month", FORMAT([Date], "MMMM"),
       "MonthNumber", MONTH([Date]),
       "Quarter", "Q" & FORMAT([Date], "Q"),
       "MonthYear", FORMAT([Date], "MMM YYYY")
   )
   ```

3. **Fix alphabetical month sorting:**
   - Select `DateTable[Month]` → **Column Tools → Sort by Column → `MonthNumber`**.
   - Create a chronological sort key column on `DateTable`:
     ```dax
     MonthYearSort = YEAR(DateTable[Date]) * 100 + MONTH(DateTable[Date])
     ```
   - Select `DateTable[MonthYear]` → **Column Tools → Sort by Column → `MonthYearSort`**.

4. **Create the model relationship & mark as Date Table:**
   - Open **Model View** and drag `DateTable[Date]` → `Retail[InvoiceDateOnly]`.
   - Configure:
     - **Cardinality:** One-to-many (`1:*`, `DateTable` on One side, `Retail` on Many side)
     - **Cross-filter direction:** Single
     - **Make this relationship active:** Checked
   - Select `DateTable` → **Table Tools → Mark as date table → Date**.

---

#### Step 3: Create KPI DAX Measures (Revenue, Profit & Growth)

1. In **Report View**, click **Modeling → New measure** (or right-click `Retail` in the **Data** pane → **New measure**).
2. Paste each DAX formula into the formula bar and press **Enter** to save it.
3. Apply number formatting right after creating each measure via the **Measure tools** tab at the top.

1. **Total Revenue**
   ```dax
   Total Revenue = SUM(Retail[TotalAmount])
   ```
   - *Formatting:* Select `Total Revenue` → **Measure tools → Format → Currency (`£ English (United Kingdom)`)** → **`2`** decimal places.
   - *Explanation:* Sums all positive sales line amounts (`20,476,260.45` on the filtered sales table).

2. **Estimated Profit**
   ```dax
   Estimated Profit = [Total Revenue] * 0.20
   ```
   - *Formatting:* **Currency (`£`)**, **`2`** decimal places.
   - *Explanation:* Because `cleaned_retail_data.csv` does not include actual cost or expense columns, this classroom KPI assumes **60% COGS** and **20% Operating Expenses**, leaving **20% Estimated Profit** (`4,095,252.09`).

3. **Profit Margin**
   ```dax
   Profit Margin = DIVIDE( [Estimated Profit], [Total Revenue], 0 )
   ```
   - *Formatting:* **Measure tools → Format → Percentage (`%`)**, **`2`** decimal places.
   - *Explanation:* Ratio of estimated profit to revenue (`20.00%`).

4. **Previous Month Revenue**
   ```dax
   Previous Month Revenue =
   CALCULATE(
       [Total Revenue],
       DATEADD( DateTable[Date], -1, MONTH )
   )
   ```
   - *Formatting:* **Currency (`£`)**, **`2`** decimal places.
   - *Explanation:* Shifts the `DateTable[Date]` filter context back by 1 month using `DATEADD` so current performance can be compared to the prior month.

5. **Revenue Growth**
   ```dax
   Revenue Growth =
   DIVIDE(
       [Total Revenue] - [Previous Month Revenue],
       [Previous Month Revenue],
       0
   )
   ```
   - *Formatting:* **Measure tools → Format → Percentage (`%`)**, **`2`** decimal places.
   - *Explanation:* Calculates Month-over-Month (MoM) growth rate (for example, `£10,000` in Jan to `£12,000` in Feb = `+20.00%`).

6. **Total Customers**
   ```dax
   Total Customers =
   CALCULATE(
       DISTINCTCOUNT(Retail[Customer ID]),
       Retail[Customer ID] <> "-1"
   )
   ```
   - *Formatting:* **Whole number** with comma separator.
   - *Explanation:* Counts unique identified customers (`5,878` after filtering out `"-1"` guest/unassigned records).

#### Build & Format KPI Cards
1. Click an empty spot on the **Report View** canvas and select the **Card** visual in **Visualizations**.
2. Drag `Total Revenue` into the **Fields** well.
3. Open **Format your visual (paintbrush) → Visual**:
   - **Callout value:** Currency (`£`) with **Display units** set to **Millions (`M`)** or **Thousands (`K`)** and **Decimal places = `2`**.
   - **Category label:** **On** (or **General → Title → On** for a custom heading).
4. Repeat Steps 1–3 for **Estimated Profit** and **Revenue Growth** (using Percentage formatting for Growth), and distribute the three cards evenly across the top row.

---

#### Step 4: Build the Core Analytical Visuals

1. **Visual 1: Monthly Revenue Trend (Line Chart)**
   - **Purpose:** Reveal Q4 seasonal surges (Oct–Nov peaks in both 2010 and 2011) and slower early-year months.
   - **Step-by-step Setup:**
     1. Click an empty area on the canvas and select the **Line chart** icon.
     2. Drag `DateTable[MonthYear]` into **X-axis**.
     3. Drag `[Total Revenue]` into **Y-axis**.
     4. Fix chronological order: click **`...` (More options)** on the chart → **Sort axis → `MonthYear` → Sort ascending** (since `MonthYear` is already sorted by `MonthYearSort`, months appear `Dec 2009` → `Dec 2011`).
     5. In **Format your visual → Visual**, turn **Markers → On** (and optionally **Data labels → On**) and set **X-axis → Type** to **Categorical** if needed so every month label appears clearly.
     6. Under **General → Title**, rename to `Monthly Revenue Trend`.

2. **Visual 2: Top 10 Products (Clustered Bar Chart)**
   - **Purpose:** Surface top revenue-generating products (`Manual`, `REGENCY CAKESTAND 3 TIER`, `DOTCOM POSTAGE`, `WHITE HANGING HEART T-LIGHT HOLDER`, `PAPER CRAFT , LITTLE BIRDIE`).
   - **Step-by-step Setup:**
     1. Click an empty area and select **Clustered bar chart**.
     2. Drag `Retail[Description]` into **Y-axis**.
     3. Drag `[Total Revenue]` into **X-axis**.
     4. **Apply Top 10 Visual Filter:**
        - Open the **Filters** pane → expand `Description` under **Filters on this visual**.
        - Change **Filter type** from *Basic filtering* to **Top N**.
        - Set **Show items** to **Top** and enter **`10`**.
        - Drag `[Total Revenue]` from the **Data** pane into the **By value** box.
        - Click **Apply filter**.
     5. Click **`...` → Sort axis → `Total Revenue` → Sort descending**.
     6. Under **Format your visual → Visual**, turn **Data labels → On** and rename the title to `Top 10 Products by Revenue`.

3. **Visual 3: Country-wise Revenue (Clustered Column Chart)**
   - **Purpose:** Identify strongest geographical markets (led overwhelmingly by `United Kingdom`, followed by `EIRE`, `Netherlands`, `Germany`, and `France`).
   - **Step-by-step Setup:**
     1. Click an empty area and select **Clustered column chart**.
     2. Drag `Retail[Country]` into **X-axis**.
     3. Drag `[Total Revenue]` into **Y-axis**.
     4. In the **Filters** pane under **Filters on this visual**, expand `Country` → set **Filter type** to **Top N** → **Top `10`** → **By value:** `[Total Revenue]` → **Apply filter**.
     5. Sort descending by `[Total Revenue]` (`... → Sort axis → Total Revenue → Sort descending`).
     6. Turn **Data labels → On** and set title to `Top 10 Countries by Revenue`.

4. **Visual 4: Revenue Composition by Country (Donut Chart)**
   - **Purpose:** Show how heavily total revenue is concentrated across top countries. *(For behavioral customer segmentation, pair with `Segment` from `customer_segments.csv` in Part 2.)*
   - **Step-by-step Setup:**
     1. Click an empty area and select **Donut chart**.
     2. Drag `Retail[Country]` into **Legend**.
     3. Drag `[Total Revenue]` into **Values**.
     4. In **Filters on this visual**, expand `Country` → set **Filter type** to **Top N** → **Top `5`** → **By value:** `[Total Revenue]` → **Apply filter** (keeps the donut readable instead of showing 30+ tiny slices).
     5. Under **Format your visual → Visual**, turn **Data labels → On** (`Data value, percent of total`) and rename the title to `Revenue Share (Top 5 Countries)`.

---

#### Step 5: Add Interactive Filters & Slicers

1. Click an empty spot on the canvas and select **Slicer** in **Visualizations**.
2. Create three separate slicers and configure each style under **Format your visual → Visual → Slicer settings → Options → Style**:
   - **Country Slicer:** Drag `Retail[Country]` into **Field** → set style to **Dropdown** → enable **Search** (`...` menu on slicer → **Search**) so users can type country names quickly.
   - **Year Slicer:** Drag `DateTable[Year]` into **Field** → set style to **Tile** (shows clean buttons for `2009`, `2010`, `2011`).
   - **Month Slicer:** Drag `DateTable[Month]` into **Field** → set style to **Dropdown** or **Vertical list** (already sorted chronologically `January`–`December` via `MonthNumber`).
3. **Test Slicers:** Select `Country = France`, `Year = 2011`, `Month = December` and confirm all KPI cards and charts dynamically recalculate.
4. **Configure / Troubleshoot Visual Interactions:**
   - Select any slicer → top ribbon **Format → Edit interactions**.
   - Small icons appear at the top-right of every other visual: **Filter** (funnel) vs. **None** (circle-slash).
   - Ensure **Filter** is selected on all KPI cards and charts that should react to the slicer. Click **Edit interactions** again when done to exit edit mode.

---

#### Step 6: Perform Drill-Down Analysis (`Sales Date Hierarchy`)

Drill-down lets users explore progressively finer granularity **within the same chart** (`Year → Quarter → Month → Day`).

1. In the **Data** pane, right-click `DateTable[Year]` → **Create hierarchy** → rename to `Sales Date Hierarchy`.
2. Drag `Quarter`, `Month`, and `Date` into `Sales Date Hierarchy` in order: `Year → Quarter → Month → Date`.
3. Create or update a column chart with **X-axis:** `Sales Date Hierarchy` and **Y-axis:** `[Total Revenue]`.
4. Use the top-left visual drill controls:
   - **Drill down (single downward arrow):** Click a specific bar (e.g., `2011`) to inspect only its Quarters, then click a Quarter to view Months, then Days.
   - **Go to next level (double downward arrow):** Moves the entire chart down one level across all years combined.
   - **Expand all down one level (forked downward arrow):** Shows combined labels (e.g., `2011 Q1`, `2011 Q2`).
   - **Drill up (upward arrow):** Returns up one hierarchy level.

---

#### Step 7: Perform Drill-Through Analysis (`Product Details` Page)

Unlike drill-down (same visual), **drill-through** jumps to a dedicated detail page filtered to the selected item.

1. Click `+` at the bottom of Power BI to add a new page and rename it `Product Details`.
2. In the **Visualizations** pane, scroll to **Drill-through** and drag `Retail[Description]` into **Add drill-through fields here**.
3. Create product-level measures:
   ```dax
   Product Revenue = [Total Revenue]
   Total Units Sold = SUM(Retail[Quantity])
   Total Orders = DISTINCTCOUNT(Retail[Invoice])
   ```
4. Add visuals to `Product Details`:
   - **3 KPI Cards:** `Product Revenue`, `Total Units Sold`, `Total Orders`
   - **Line Chart:** `DateTable[Date]` (or `MonthYear`) vs `[Total Revenue]`
   - **Table:** `Invoice`, `InvoiceDate`, `Quantity`, `Price`, `TotalAmount`
5. Add a navigation button: **Insert → Buttons → Back** at the top of `Product Details` so users can return to the main dashboard in one click.
6. **Test:** On the main dashboard, right-click any bar in **Top 10 Products** → **Drill through → Product Details**.

---

#### Step 8: Final Layout, Save & Practical Checklist

```text
+-------------------------------------------------------------------------+
|                    RETAIL SALES ANALYTICS DASHBOARD                     |
+-----------------------+-----------------------+-------------------------+
| Total Revenue         | Estimated Profit      | Revenue Growth          |
| £20.48M               | £4.10M                | MoM %                   |
+-----------------------+-----------------------+-------------------------+
| Slicers: Country (Dropdown)  |  Year  |  Month                          |
+------------------------------------+------------------------------------+
| Monthly Revenue Trend              | Top 10 Products by Revenue         |
| (Line Chart)                       | (Clustered Bar Chart)              |
+------------------------------------+------------------------------------+
| Country-wise Revenue (Top 10)      | Country Revenue Share              |
| (Clustered Column Chart)           | (Donut Chart)                      |
+------------------------------------+------------------------------------+
```

- Save as `Retail_Sales_Dashboard.pbix` (**File → Save As**).
- Capture screenshots of the main dashboard, KPI cards, active slicers, drill-down chart, and `Product Details` drill-through page.

**Completion Checklist:**
- [ ] Import `cleaned_retail_data.csv` and verify/filter data types (`Quantity > 0`, `Price > 0`, exclude `C` invoices)
- [ ] Build `DateTable`, `MonthYearSort`, and `1:*` relationship
- [ ] Create `Total Revenue`, `Estimated Profit`, and `Revenue Growth` KPI cards
- [ ] Build Monthly Revenue, Top 10 Products, Country Revenue, and Donut visuals
- [ ] Add `Country`, `Year`, and `Month` slicers and verify interactions
- [ ] Create `Sales Date Hierarchy` for drill-down analysis
- [ ] Build `Product Details` drill-through page with `Back` button
- [ ] Save `Retail_Sales_Dashboard.pbix` and capture report screenshots

---

### 4. Viva Questions & Answers (Retail Power BI)

| Question | Answer |
| --- | --- |
| What is Power BI? | Microsoft's business intelligence and interactive data visualization platform. |
| What is a KPI? | A Key Performance Indicator used to track critical business metrics (e.g., Revenue, Profit, Growth). |
| What is DAX? | Data Analysis Expressions—the formula language used in Power BI for measures and calculated columns. |
| What is a slicer? | An on-canvas interactive filter that dynamically updates connected visuals. |
| What is drill-down? | Exploring progressively deeper hierarchy levels (`Year → Quarter → Month → Day`) within the same visual. |
| What is drill-through? | Navigating from a summary visual to a dedicated detail page pre-filtered to the selected item. |
| What is Power Query? | Power BI's ETL tool for importing, cleaning, filtering, and shaping source data before loading. |
| What is a relationship? | A logical link (`1:*` or `1:1`) connecting tables via matching keys (`DateTable[Date]` → `Retail[InvoiceDateOnly]`). |
| What is a PBIX file? | The native Power BI Desktop report project file format. |
| Report vs. Dashboard? | Power BI Desktop builds multi-page **reports** (`.pbix`); a Power BI Service **dashboard** is a single-page canvas of pinned visuals in the cloud service (requiring appropriate licensing/workspace capacity to publish/share). |

---

## Part 4: Financial Analytics Dashboard (Power BI)

**Objective:** Build a Financial Analytics Dashboard using `cleaned_retail_data.csv` to analyze **Revenue, Estimated Cost, Estimated Profit, and Profit Margin**.

> **Important Classroom Assumption Disclaimer:**
> `cleaned_retail_data.csv` contains revenue (`TotalAmount`) but **no actual cost or operating expense columns**. The cost and profit figures below are **illustrative classroom estimates** (`60%` COGS, `20%` Operating Expenses, `20%` Profit). Always label the report as **Estimated Financial Performance**.

---

### Step 1: Import `cleaned_retail_data.csv` & Reuse `DateTable`

1. Open **Power BI Desktop** (or add a new page in your Part 3 `.pbix` file to reuse the cleaned `Retail` table and `DateTable`).
2. If starting a fresh `.pbix`:
   - Import `cleaned_retail_data.csv` via **Home → Get Data → Text/CSV → Transform Data**.
   - Rename the table to `Retail`, filter `Quantity > 0`, `Price > 0`, and `Invoice` not starting with `C` (plus UK locale for `InvoiceDate` if needed), then **Close & Apply**.
   - Create `InvoiceDateOnly`, `DateTable`, `MonthYearSort`, the `1:*` relationship (`DateTable[Date]` → `Retail[InvoiceDateOnly]`), and mark `DateTable` as Date Table exactly as shown in **Part 3, Step 2**.

---

### Step 2: Create Financial DAX Measures

1. In **Report View**, right-click `Retail` in the **Data** pane → **New measure** (or click **Modeling → New measure**).
2. Create all six measures below one by one, pressing **Enter** and setting the format under **Measure tools** for each:

1. **Revenue**
   ```dax
   Revenue = SUM(Retail[TotalAmount])
   ```
   - *Format:* **Currency (`£`)**, `2` decimal places.
   - *Filtered baseline:* `20,476,260.45`.

2. **Estimated Cost of Goods Sold (`COGS`)**
   ```dax
   COGS = [Revenue] * 0.60
   ```
   - *Format:* **Currency (`£`)**, `2` decimal places.
   - *Filtered baseline (60% of revenue):* `12,285,756.27`.

3. **Estimated Operating Expenses**
   ```dax
   Operating Expenses = [Revenue] * 0.20
   ```
   - *Format:* **Currency (`£`)**, `2` decimal places.
   - *Filtered baseline (20% of revenue):* `4,095,252.09`.

4. **Estimated Profit**
   ```dax
   Profit = [Revenue] - [COGS] - [Operating Expenses]
   ```
   - *Format:* **Currency (`£`)**, `2` decimal places.
   - *Filtered baseline (remaining 20% of revenue):* `4,095,252.09`.

5. **Profit Margin**
   ```dax
   Profit Margin = DIVIDE( [Profit], [Revenue], 0 )
   ```
   - *Format:* **Measure tools → Format → Percentage (`%`)**, `2` decimal places.
   - *Filtered baseline:* `20.00%`.

6. **Cost Percentage**
   ```dax
   Cost Percentage = DIVIDE( [COGS] + [Operating Expenses], [Revenue], 0 )
   ```
   - *Format:* **Percentage (`%`)**, `2` decimal places.
   - *Filtered baseline:* `80.00%`.

---

### Step 3: Build the Financial Dashboard Visuals

1. **Top Row — 4 Financial KPI Cards (`Revenue`, `Profit`, `COGS`, `Profit Margin`):**
   - Click an empty spot → select **Card** in **Visualizations** → drag `[Revenue]` into **Fields**.
   - Format under **Format your visual → Visual → Callout value**: set **Display units** to **Millions (`M`)** and **Decimal places = `2`**, then enable **General → Title → On** (e.g., `Estimated Revenue`).
   - Repeat for `[Profit]` (`£4.10M`), `[COGS]` (`£12.29M`), and `[Profit Margin]` (`20.00%`), aligning all four cards evenly across the top.

2. **Monthly Revenue and Profit Trend (Dual-Series Line Chart):**
   - Click an empty spot → select **Line chart**.
   - Drag `DateTable[MonthYear]` into **X-axis**.
   - Drag **both** `[Revenue]` and `[Profit]` into **Y-axis** so two lines render on the same timeline.
   - Sort ascending by `MonthYear` (`... → Sort axis → MonthYear → Sort ascending`).
   - Under **Format your visual → Visual**: turn **Legend → On** (top center), **Markers → On**, and color `[Revenue]` Blue and `[Profit]` Green.
   - Rename title to `Monthly Revenue vs Estimated Profit`.

3. **Cost & Profit Composition (Pie Chart):**
   - Click an empty spot → select **Pie chart**.
   - Leave **Legend** empty and drag `[COGS]`, `[Operating Expenses]`, and `[Profit]` directly into **Values** (Power BI automatically creates slices for each measure: `60%`, `20%`, `20%`).
   - Under **Format your visual → Visual**: turn **Data labels → On** and set **Label contents** to **Category, percent of total**.
   - Rename title to `Estimated Revenue & Cost Composition`.

4. **Revenue by Country (Clustered Bar Chart):**
   - Click an empty spot → select **Clustered bar chart**.
   - Drag `Retail[Country]` into **Y-axis** and `[Revenue]` into **X-axis**.
   - In the **Filters** pane → **Filters on this visual** → expand `Country` → set **Filter type** to **Top N** → **Top `10`** → **By value:** `[Revenue]` → **Apply filter**.
   - Sort descending by `[Revenue]`, turn **Data labels → On**, and rename title to `Top 10 Countries by Revenue`.

5. **Monthly Financial Summary (Table Visual):**
   - Click an empty spot → select **Table**.
   - Drag `DateTable[MonthYear]`, `[Revenue]`, `[COGS]`, `[Operating Expenses]`, and `[Profit]` into **Columns** in that order.
   - Sort ascending by `MonthYear` (click the `MonthYear` column header) so the table reads chronologically from `Dec 2009` to `Dec 2011`.
   - Under **Format your visual → Visual → Style presets**, choose **Minimal** or **Bold header**, and verify **Totals → On** at the bottom.
   - Rename title to `Monthly Financial Statement (Estimated)`.

---

### Step 4: Add Interactive Filters (Slicers)

Add four **Slicer** visuals above or alongside the charts:

1. **Year Slicer:** Click **Slicer** → drag `DateTable[Year]` → **Format → Slicer settings → Style → Tile**.
2. **Month Slicer:** Click **Slicer** → drag `DateTable[Month]` → **Style → Dropdown** (already sorted `January`–`December` via `MonthNumber`).
3. **Country Slicer:** Click **Slicer** → drag `Retail[Country]` → **Style → Dropdown** → click **`...` → Search** to enable search inside the dropdown.
4. **Product Slicer:** Click **Slicer** → drag `Retail[Description]` → **Style → Dropdown** → enable **`...` → Search** (essential because there are thousands of unique product descriptions).

- Test selecting `Year = 2011` and `Country = United Kingdom` to verify all 4 KPI cards, the dual-line chart, pie chart, bar chart, and monthly table update together.

---

### Step 5: Add Financial Insights Text Box & Save

1. Click **Insert → Text box** in the top ribbon and place it in the bottom/side panel titled **Estimated Financial Insights**.
2. Summarize these verified answers from `cleaned_retail_data.csv`:
   1. **Highest Revenue Month:** **November 2011 (`Nov 2011`)** at **`1,503,866.78`** (filtered sales), closely followed by **November 2010 (`Nov 2010`)** at **`1,464,293.14`**—strong Q4 holiday demand.
   2. **Top Contributing Country:** **United Kingdom** at **`17,410,196.12`** (~**`85.03%`** of filtered revenue), ahead of **EIRE** (`658,767.31`), **Netherlands** (`554,038.09`), **Germany** (`425,019.71`), and **France** (`350,456.09`).
   3. **Percentage Consumed by Estimated Costs:** **`80.00%`** (`60%` COGS + `20%` Operating Expenses), leaving **`20.00%`** estimated profit margin.
   4. **Estimated Profit Trend:** Profit **follows seasonal Q4 cycles rather than a steady upward/downward line**—rising sharply every **September–November** and dipping in **January–April**.
      > *Data Completeness Caveat:* **December 2011** appears lower (`432,719.06` net) because `cleaned_retail_data.csv` ends on **2011-12-09** (only 9 days of data).

- **Expected Output:** Save the report (or page) as `Financial_Analytics_Dashboard.pbix` (or as a dedicated page inside `Retail_Sales_Dashboard.pbix`) and clearly label all profit/cost visuals as **Estimated**.

---

## Part 5: Executive Performance Dashboard (Power BI)

**Objective:** Create a high-level executive summary dashboard using `cleaned_retail_data.csv` to answer five leadership questions at a glance:
1. How much revenue did the business generate?
2. How much profit did it make?
3. Is the business growing or declining?
4. Which products and countries perform best?
5. What areas require management attention?

---

### Step 1: Import & Prepare `cleaned_retail_data.csv`

1. Open **Power BI Desktop** (or add a new **Executive Summary** page to the `Retail` + `DateTable` model from Parts 3–4).
2. If starting fresh:
   - Click **Home → Get Data → Text/CSV** → select `cleaned_retail_data.csv` → **Transform Data**.
   - Rename table to `Retail`, verify data types (set `Customer ID` to **Text**, `InvoiceDate` to **Date/Time** using UK locale if needed, `TotalAmount` to **Decimal Number**, `Quantity` to **Whole Number**).
   - Filter `Quantity > 0`, `Price > 0`, and `Invoice` not starting with `C`, then click **Close & Apply**.
   - Build `InvoiceDateOnly`, `DateTable`, `MonthYearSort`, and the `1:*` relationship as in **Part 3, Step 2**.

---

### Step 2: Create Executive KPI DAX Measures

Go to **Modeling → New measure** (or right-click `Retail` → **New measure**), paste each formula, press **Enter**, and apply formatting under **Measure tools**:

1. **Total Revenue**
   ```dax
   Total Revenue = SUM(Retail[TotalAmount])
   ```
   - *Format:* **Currency (`£`)**, `2` decimal places (`20,476,260.45`).

2. **Total Orders**
   ```dax
   Total Orders = DISTINCTCOUNT(Retail[Invoice])
   ```
   - *Format:* **Whole number** with comma separator (`40,077` unique sales invoices).

3. **Total Customers**
   ```dax
   Total Customers =
   CALCULATE(
       DISTINCTCOUNT(Retail[Customer ID]),
       Retail[Customer ID] <> "-1"
   )
   ```
   - *Format:* **Whole number** with comma separator (`5,878` identified customers; ensure `Customer ID` is **Text**, or use `<> -1` if numeric).

4. **Estimated Profit**
   ```dax
   Estimated Profit = [Total Revenue] * 0.20
   ```
   - *Format:* **Currency (`£`)**, `2` decimal places (`4,095,252.09`, assuming `20%` classroom margin).

5. **Profit Margin**
   ```dax
   Profit Margin = DIVIDE( [Estimated Profit], [Total Revenue], 0 )
   ```
   - *Format:* **Percentage (`%`)**, `2` decimal places (`20.00%`).

---

### Step 3: Build the Executive Dashboard Visuals

1. **Top KPI Banner — 4 Executive KPI Cards:**
   - Create four **Card** visuals side-by-side for **`Total Revenue`** (`£20.48M`), **`Estimated Profit`** (`£4.10M`), **`Total Orders`** (`40,077`), and **`Total Customers`** (`5,878`).
   - Optionally add a 5th card or subtitle badge for **`Profit Margin`** (`20.00%`).
   - Format callout values (`24–28 pt`), set consistent background/borders (`Format → General → Effects`), and add clear titles.

2. **Revenue Growth / Decline Trend (Line Chart):**
   - Click an empty spot → select **Line chart**.
   - Drag `DateTable[MonthYear]` into **X-axis** and `[Total Revenue]` into **Y-axis**.
   - Sort ascending by `MonthYear`, turn **Markers → On**, and add a subtle **Analytics pane → Trend line** (magnifying glass icon in Visualizations → **Trend line → On**) so executives immediately see overall trajectory alongside Q4 spikes.
   - Rename title to `Monthly Revenue Trend`.

3. **Top Performing Products (Clustered Bar Chart):**
   - Click an empty spot → select **Clustered bar chart**.
   - Drag `Retail[Description]` into **Y-axis** and `[Total Revenue]` into **X-axis**.
   - In the **Filters** pane → **Filters on this visual** → expand `Description` → set **Filter type** to **Top N** → **Top `10`** → **By value:** `[Total Revenue]` → **Apply filter**.
   - *(Optional Hygiene Filter)* To focus strictly on physical merchandise, also drag `Description` (or `StockCode`) into **Filters on this visual** → **Basic filtering** / **Advanced filtering** and exclude `Manual` and `DOTCOM POSTAGE`.
   - Sort descending by `[Total Revenue]`, enable **Data labels → On**, and title it `Top 10 Products by Revenue`.

4. **Geographical Market Performance (Filled Map or Bar Chart):**
   - *To use a Map:* In **Data** pane, select `Retail[Country]` → **Column tools → Data category → Country**. Then click an empty spot → select **Map** (bubble map) or **Filled map** → drag `Retail[Country]` to **Location** and `[Total Revenue]` to **Bubble size** (Map) or **Color saturation** (Filled map). *(Note: Power BI Map visuals require internet access and Bing/Azure Maps enabled in **File → Options → Security/Global → Map and Filled Map visuals**; if offline, use a **Clustered bar chart** sorted descending by `[Total Revenue]` instead.)*
   - Title it `Geographical Revenue Performance`.

5. **Country Revenue Composition (Donut Chart):**
   - Click an empty spot → select **Donut chart**.
   - Drag `Retail[Country]` into **Legend** and `[Total Revenue]` into **Values**.
   - In **Filters on this visual**, apply a **Top N** filter (`Top 5` by `[Total Revenue]`) so the UK vs. top European markets compare cleanly.
   - Turn **Data labels → On** (`Category, percent of total`) and title it `Revenue Share (Top 5 Countries)`.

---

### Step 4: Add Executive Slicers

Add four **Slicer** visuals across the top/left control bar:

| Slicer | Field | Recommended Style & Tips |
| --- | --- | --- |
| **Year** | `DateTable[Year]` | **Tile** (`2009`, `2010`, `2011`) for one-click annual switching |
| **Month** | `DateTable[Month]` | **Dropdown** (sorted `January`–`December` via `MonthNumber`) |
| **Country** | `Retail[Country]` | **Dropdown** with **`...` → Search** enabled |
| **Product Description** | `Retail[Description]` | **Dropdown** with **`...` → Search** enabled |

- Confirm **Format → Edit interactions** is set to **Filter** for every KPI card and chart so executives can isolate any period, country, or product instantly.

---

### Step 5: Add Management Insights & Answers to the 5 Executive Questions

Insert a **Text box** (**Insert → Text box**) on the dashboard summarizing these verified findings from `cleaned_retail_data.csv`:

1. **How much revenue did the business generate?**
   Positive sales transactions (`1,007,913` line items across `40,077` orders and `5,878` customers) generated **`20,476,260.45`** (`18,855,533.70` net if `19,104` cancelled/return invoices are included).
2. **How much profit did it make?**
   Under the classroom `20%` margin assumption, estimated profit is **`4,095,252.09`** (`20.00%` profit margin).
3. **Is the business growing or declining?**
   Revenue exhibits strong **Q4 seasonality** rather than steady linear growth—peaking in **Nov 2010** (`1,464,293.14`) and **Nov 2011** (`1,503,866.78`, `+2.7%` YoY peak growth), while dipping in **Feb 2011** (`497,026.41` net) and **Apr 2011** (`492,367.84` net). *(Reminder: Dec 2011 appears low only because records stop on `2011-12-09`.)*
4. **Which products and countries perform best?**
   - **Top Country:** **United Kingdom** (`17,410,196.12`, ~`85.03%` of revenue), followed by **EIRE** (`658,767.31`), **Netherlands** (`554,038.09`), **Germany** (`425,019.71`), and **France** (`350,456.09`).
   - **Top Merchandise Products:** `REGENCY CAKESTAND 3 TIER` (`330,590.32`), `WHITE HANGING HEART T-LIGHT HOLDER` (`260,990.22`), and `PAPER CRAFT , LITTLE BIRDIE` (`168,469.60`).
5. **What areas require management attention?**
   - **Geographic Concentration Risk:** With ~`85%` of revenue tied to the UK, expanding high-potential European markets (`EIRE`, `Netherlands`, `Germany`, `France`) reduces single-market dependency.
   - **Data Hygiene in Product Reporting:** Non-merchandise line items—`Manual` (`339,241.29`) and `DOTCOM POSTAGE` (`309,854.11`)—rank among the top revenue "products" and should be separated from physical SKU performance in executive product reviews.
   - **Cancellations & Guest Checkout Tracking:** `19,104` cancelled invoices (`~1.62M` gross-to-net impact) and anonymous `Customer ID = -1` orders limit retention tracking and warrant operational review.
   - **Seasonal Inventory & Post-Holiday Dip:** Prepare stock ahead of September–November surges and run Q1/Q2 promotional campaigns to smooth post-holiday revenue troughs.
