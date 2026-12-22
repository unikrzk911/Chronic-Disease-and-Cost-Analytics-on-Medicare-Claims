# Tableau instructions — Medicare high-cost dashboards

Step-by-step guide for building the four dashboards that fill report Figures 6–9 (placeholders T01–T04), plus one optional heatmap. Everything comes from the CSV files in `tableau/`, which notebook Steps 14 and 22 wrote. No new analysis is done in Tableau: it only draws the numbers Spark already computed.

Tool: **Tableau Public 2026.3** (Table 1 of the report). Expected time: 3–4 hours.

| Dashboard | Report figure | Image file | CSVs used |
|---|---|---|---|
| 1 Spend concentration | Figure 6 (§3.1) | `Screenshots/T01.png` | `lorenz_curve`, `high_cost_by_n_chronic` |
| 2 High-cost rate by state | Figure 7 (§3.1) | `Screenshots/T02.png` | `segments_state_demographics` |
| 3 Model performance | Figure 8 (§3.2) | `Screenshots/T03.png` | `model_metrics`, `confusion_matrices`, `threshold_curve` |
| 4 Drivers of high cost | Figure 9 (§3.3) | `Screenshots/T04.png` | `model_drivers` |
| 5 Comorbidity heatmap (optional) | Appendix D | `Screenshots/T05.png` | `comorbidity_pairs` |

The report text already quotes the numbers each figure must show. Check every dashboard against the **"Must show"** line in its section.

---

## Part 0 — Before you start

1. Check the 10 CSV files are in `tableau/` (run notebook Steps 14 and 22 if not):
   `lorenz_curve`, `high_cost_by_n_chronic`, `high_cost_by_condition`, `segments_state_demographics`, `comorbidity_pairs`, `model_metrics`, `confusion_matrices`, `model_drivers`, `threshold_curve`, `sensitivity`.
2. Open Tableau Public. Sign in with your free Tableau Public account (needed to save).
3. Field names: Tableau tidies names automatically, so `pct_of_beneficiary_years` shows as **Pct Of Beneficiary Years** and `high_cost_pct` as **High Cost Pct**. This guide uses the tidied names.
4. Percent columns: `high_cost_pct`, `cum_pct_of_spend` and `pct_of_group` already hold **0–100** values (e.g. 51.5 means 51.5%). Do not format them as Percentage, or they show as 5,150%. Use **Number (Custom)** with suffix `%` instead. Only the calculated rates in Part 2 are true 0–1 fractions.

---

## Part 1 — Load the data

Each CSV is its own data source. They are not related to each other, so do **not** join or relate them.

1. Start page → **Connect** → **To a File** → **Text file** → `tableau\lorenz_curve.csv` → Open.
2. On the Data Source page, check the field types in the grid header (the small icon above each column):
   - `#` = number, `Abc` = text. All numeric columns should be `#`.
   - Fix a wrong type by clicking the icon and choosing **Number (decimal)** or **String**.
3. Rename the data source (top-left of the Data Source page, click the name): `lorenz`.
4. Add the next CSV: **Data** menu → **New Data Source** → **Text file** → pick the file → rename it. Repeat for all ten:

| CSV file | Rename data source to | Check on the Data Source page |
|---|---|---|
| `lorenz_curve.csv` | `lorenz` | both columns `#` |
| `high_cost_by_n_chronic.csv` | `by_chronic` | `n_chronic` is `#` |
| `high_cost_by_condition.csv` | `by_condition` | `condition` is `Abc` |
| `segments_state_demographics.csv` | `segments` | `state` → click `Abc` icon → **Geographic Role → State/Province** (icon becomes a globe) |
| `comorbidity_pairs.csv` | `comorbidity` | `condition_a`, `condition_b`, `cost_group` are `Abc` |
| `model_metrics.csv` | `metrics` | — |
| `confusion_matrices.csv` | `confusion` | `rows` is `#` |
| `model_drivers.csv` | `drivers` | `value` is `#` (decimal) |
| `threshold_curve.csv` | `threshold` | all but `model` are `#` |
| `sensitivity.csv` | `sensitivity` | — |

5. Go to a sheet (**Sheet 1** tab at the bottom). All ten sources are listed at the top of the Data pane. Click a source to switch to it before building each sheet.
6. **Evidence for Appendix D:** take a screenshot (Win + Shift + S) of the Data Source page for `segments`, with the geographic role visible. Save it as `Screenshots/T00.png`.

### Readable labels (aliases) — do once per data source

Condition codes such as `kidney_disease` should read as words. In the Data pane, right-click the field → **Aliases…** → type the label in the right-hand column:

| Value | Alias |
|---|---|
| alzheimers | Alzheimer's |
| heart_failure | Heart failure |
| kidney_disease | Chronic kidney disease |
| cancer | Cancer |
| copd | COPD |
| depression | Depression |
| diabetes | Diabetes |
| ischemic_heart | Ischaemic heart disease |
| osteoporosis | Osteoporosis |
| ra_oa | Rheumatoid / osteoarthritis |
| stroke_tia | Stroke / TIA |

Set them on `by_condition` → **Condition**, and on `comorbidity` → **Condition A** and **Condition B**. Labels for `drivers` → **Feature** use a calculated field instead (Part 5).

### One colour per model, everywhere

Use the same colour for each model on every sheet: the first time **Model** is on Color, click **Color** → **Edit Colors…** → palette **Color Blind**, then assign:
- Logistic Regression → blue
- Random Forest → orange
- Gradient-Boosted Trees → dark grey
- Rule: n_chronic >= 7 → light grey
- Majority class → light grey

Tableau remembers this per data source. Repeat it on each model data source the first time you colour by Model.

---

## Part 2 — Dashboard 1: Spend concentration (Figure 6)

**Must show:** Gini 0.643. The cheapest 50% of patient-years get 10% of spend, and the costliest 10% get 51.5% (the curve is at 48.5 at x = 90). High-cost rate 0.3% with no conditions → 76.8% with all eleven.

### Sheet "Lorenz curve" (data source `lorenz`)

1. Rename the sheet (double-click the tab): `Lorenz curve`.
2. In the Data pane, right-click **Pct Of Beneficiary Years** → **Convert to Dimension**, then **Convert to Continuous**. Do the same for **Cum Pct Of Spend**. This stops Tableau summing the 101 points.
3. Drag **Pct Of Beneficiary Years** to **Columns** and **Cum Pct Of Spend** to **Rows**. In the Marks card, choose **Line**.
4. Equality line: **Analysis → Create Calculated Field…**, name `Equal share`, formula:
   ```
   [Pct Of Beneficiary Years]
   ```
   Drag `Equal share` to **Rows** (next to Cum Pct Of Spend). Right-click its pill → **Dual Axis**. Right-click the right axis → **Synchronize Axis**, then untick **Show Header**.
5. On the `Equal share` Marks card: Line, colour light grey, size small, dashed (Color → Line pattern, if offered). Name it "Equal share" in the legend.
6. Axes: right-click the x-axis → **Edit Axis** → title `Patient-years, cheapest to costliest (%)`, range fixed 0–100. Y-axis title `Cumulative share of reimbursement (%)`, fixed 0–100.
7. Annotation: right-click the curve at x = 90 → **Annotate → Point…** → type `Costliest 10% of patient-years = 51.5% of spend`.
8. Sheet title (double-click the title): `Half of all Medicare reimbursement goes to one patient-year in ten (Gini 0.643)`.

### Sheet "Rate by conditions" (data source `by_chronic`)

1. New sheet: `Rate by conditions`.
2. Right-click **N Chronic** → **Convert to Dimension** (discrete, blue pill). Drag it to **Columns**.
3. Drag **High Cost Pct** to **Rows**. Marks: **Bar**.
4. Drag **High Cost Pct** to **Color** as well. **Edit Colors** → sequential **Blue**.
5. Drag **High Cost Pct** to **Label**. Format the label: right-click the pill on Label → **Format** → Numbers → Custom → 1 decimal, suffix `%`.
6. Reference line for the overall rate: right-click the y-axis → **Add Reference Line** → Value: **Constant 10**, label `Overall 10%`, dashed grey.
7. Axis titles: x `Number of chronic conditions (0–11)`, y `High-cost patient-years (%)`.
8. Tooltip (Marks → Tooltip): add **Summaries** and **Mean Reimb** (format Mean Reimb as Currency, 0 decimals).
9. Title: `The high-cost rate rises with every additional chronic condition`.

### Dashboard 1

1. **Dashboard → New Dashboard**. Rename the tab `D1 Spend concentration`.
2. Left panel → **Size** → **Fixed size** → width **1200**, height **650**.
3. Drag `Lorenz curve` onto the canvas, then `Rate by conditions` to its right (drop on the right edge so they sit side by side).
4. Drag a **Text** object to the top: `Where Medicare money goes — 578,863 beneficiary-years (synthetic DE-SynPUF data)`.
5. Hide the `Equal share` legend if it shows (click the legend → ✕), or keep it small.
6. Check the "Must show" line above.

---

## Part 3 — Dashboard 2: High-cost rate by state (Figure 7)

**Must show:** state rates range only from 7.7% (Vermont) to 11.5% (Mississippi). Filters for age band, sex and race. The rates must be **re-computed** from counts, never averaged.

### Calculated fields (data source `segments`)

**Analysis → Create Calculated Field…**:

| Name | Formula | Default format |
|---|---|---|
| `High-cost rate` | `SUM([High Cost Summaries]) / SUM([Summaries])` | right-click → Default Properties → Number Format → **Percentage, 1 decimal** |
| `Mean reimbursement` | `SUM([Total Reimb]) / SUM([Summaries])` | **Currency, 0 decimals** |

Why: each row is a state × age band × sex × race group of different size. Averaging the group rates would give small groups the same weight as big ones. Summing the counts first gives the true rate for whatever the filters leave.

### Sheet "State map"

1. New sheet `State map`, data source `segments`.
2. Double-click **State** (globe icon). Tableau draws a map with Latitude/Longitude. Marks type: **Map** (filled).
3. Drag `High-cost rate` to **Color**. **Edit Colors** → sequential **Blue**, tick **Use Full Color Range**.
4. Bottom-right shows **"1 unknown"**: that is "Other" (SSA code 54), which has no location. Click it → **Filter data** (this removes it from the map only; it is 4,705 of 578,863 rows).
5. Tooltip: `<State>` / High-cost rate `<AGG(High-cost rate)>` / Mean reimbursement `<AGG(Mean reimbursement)>` / Beneficiary-years `<SUM(Summaries)>`.
6. Alaska and Hawaii: use **Map → Map Layers** or pan/zoom so the 48 contiguous states fill the view. Hawaii is one of the lowest states, so mention that if it is cropped.
7. Filters: drag **Age Band**, **Sex** and **Race** to the Filters shelf (select all each time). Right-click each filter pill → **Show Filter**. On each filter card: ▼ → **Multiple Values (dropdown)**, and ▼ → **Apply to Worksheets → All Using This Data Source**.
8. Title: `High-cost rates vary little between states (7.7%–11.5%)`.

### Sheet "Rate by age band"

1. New sheet `Rate by age band`, source `segments`.
2. **Age Band** to Rows, `High-cost rate` to Columns, Bar. Sort the age bands manually: right-click Age Band → **Sort** → Manual → `<65`, `65-74`, `75-84`, `85+`.
3. Label with `High-cost rate`. Colour all bars one grey-blue.
4. Title: `Under-65s (disability entitlement) are costlier than 65–74s`.

### Dashboard 2

1. New dashboard `D2 State`, Fixed **1200 × 650**.
2. `State map` on the left (about ⅔ width), `Rate by age band` on the right.
3. Put the three filter cards and the colour legend in the right column (they appear automatically; drag them under the bar chart).
4. Use as filter: select the `State map` view on the dashboard → its ▼ menu → **Use as Filter**. Clicking a state now filters the age-band chart.
5. Before exporting, set all three filters back to **(All)**: the report figure is the unfiltered view.

---

## Part 4 — Dashboard 3: Model performance (Figure 8)

**Must show:** PR-AUC GBT 0.407, RF 0.403, LR 0.400, rule 0.360, chance ≈ 0.10. The confusion matrices at threshold 0.5 (e.g. GBT 9,098 true positives, 25,918 false positives). The trade-off: at 0.7, GBT precision 36% / recall 60%; at 0.9, precision 61% / recall 13%.

### Sheet "PR-AUC by model" (data source `metrics`)

1. New sheet `PR-AUC by model`.
2. **Model** to Rows, **Pr Auc** to Columns, Bar. Sort descending (toolbar sort button).
3. **Model** to Color (your model colours). **Pr Auc** to Label, format Number, 3 decimals.
4. Reference line on the x-axis: Constant **0.099**, label `Chance (positive rate)`.
5. Title: `All three models beat the rule; GBT is best by a small margin`.

### Sheet "Confusion matrices" (data source `confusion`)

1. New sheet `Confusion matrices`.
2. Exclude the majority class: drag **Model** to Filters → untick `Majority class`.
3. Columns: **Predicted**. Rows: **Model**, then **Actual**.
4. Calculated field `Correct`:
   ```
   [Actual] = [Predicted]
   ```
   Drag `Correct` to **Color**: True → blue, False → orange.
5. Marks type **Square**. Drag **Rows** (the count field) to **Label**. Format: Number, 0 decimals, thousands separator.
6. Sort **Actual** and **Predicted** manually so `High cost` comes first in both.
7. Title: `Confusion matrices on the test set (threshold 0.5)`.

### Sheet "Threshold trade-off" (data source `threshold`)

1. New sheet `Threshold trade-off`.
2. Right-click **Threshold** → **Convert to Dimension**, then **Convert to Continuous**. Drag it to Columns.
3. Drag **Measure Values** to Rows. In the Measure Values card, keep only **Precision** and **Recall** (drag others out; make sure both are SUM).
4. Drag **Measure Names** to **Color** (Precision dark blue, Recall orange). Marks: **Line**.
5. Model choice: drag **Model** to Filters → **Single Value (dropdown)** → **Show Filter**. Default: `Gradient-Boosted Trees`.
6. Reference line on the x-axis: Constant **0.5**, label `Default threshold`.
7. Axes: x `Probability threshold`, y `Share (0–1)`, both fixed 0–1.
8. Title: `Raising the threshold trades recall for precision`.

### Dashboard 3

1. New dashboard `D3 Models`, Fixed **1200 × 700**.
2. Layout: `PR-AUC by model` top-left, `Threshold trade-off` top-right, `Confusion matrices` across the bottom.
3. Show the Model filter of the threshold sheet. Leave it on **Gradient-Boosted Trees** for the export.

---

## Part 5 — Dashboard 4: Drivers of high cost (Figure 9)

**Must show:** LR odds ratios: kidney disease 2.51, COPD 1.67, ESRD 1.60, ischaemic heart 1.47, stroke 1.42, each extra condition 1.37. RF importances: n_chronic 0.27, kidney 0.22, COPD 0.11. GBT: n_chronic 0.56, kidney 0.09, ischaemic heart 0.07.

`model_drivers.csv` holds the LR **coefficient** (log-odds) and the tree **importance** in the same `value` column, so the LR sheet needs a calculation.

### Calculated fields (data source `drivers`)

| Name | Formula |
|---|---|
| `Odds ratio` | `EXP(SUM([Value]))` |
| `Feature label` | see below |

```
CASE [Feature]
WHEN "n_chronic" THEN "Number of chronic conditions"
WHEN "kidney_disease" THEN "Chronic kidney disease"
WHEN "copd" THEN "COPD"
WHEN "esrd" THEN "End-stage renal disease"
WHEN "ischemic_heart" THEN "Ischaemic heart disease"
WHEN "stroke_tia" THEN "Stroke / TIA"
WHEN "heart_failure" THEN "Heart failure"
WHEN "alzheimers" THEN "Alzheimer's"
WHEN "ra_oa" THEN "Rheumatoid / osteoarthritis"
WHEN "part_a_months" THEN "Part A coverage months"
WHEN "part_b_months" THEN "Part B coverage months"
WHEN "part_d_months" THEN "Part D coverage months"
WHEN "hmo_months" THEN "HMO coverage months"
WHEN "age" THEN "Age"
ELSE REPLACE(REPLACE(REPLACE([Feature], "state_vec_", "State: "), "race_vec_", "Race: "), "sex_vec_", "Sex: ")
END
```
(Anything not listed, such as `cancer`, `diabetes`, `depression` and `osteoporosis`, falls through to the ELSE and keeps its own name. Use **Aliases** on `Feature label` to capitalise them if you like.)

### Sheet "LR odds ratios"

1. New sheet `LR odds ratios`.
2. **Model** to Filters → only `Logistic Regression`. Right-click that filter pill → **Add to Context** (it turns grey). This makes the Top-10 filter below work inside LR only.
3. **Feature label** to Rows, `Odds ratio` to Columns, Bar.
4. Top 10: drag **Feature label** to Filters → **Top** tab → **By field** → Top **10** by `Odds ratio`.
5. Sort descending. Label with `Odds ratio` (2 decimals).
6. Reference line at **1** (no effect), label `No effect`. Colour blue.
7. Title: `Logistic Regression: odds ratios (top 10)`.

### Sheets "RF importance" and "GBT importance"

1. New sheet `RF importance`. **Model** filter → only `Random Forest` → **Add to Context**.
2. **Feature label** to Rows, **Value** (SUM) to Columns, Bar. Rename the axis `Feature importance`.
3. Top 10 filter on Feature label by **SUM(Value)**. Sort descending. Label with 3 decimals. Colour orange.
4. Title: `Random Forest: feature importance (top 10)`.
5. Right-click the sheet tab → **Duplicate**. Rename it `GBT importance`, change the Model filter to `Gradient-Boosted Trees` (still in context), colour dark grey, and change the title.

### Dashboard 4

1. New dashboard `D4 Drivers`, Fixed **1200 × 600**.
2. The three sheets side by side: LR, RF, GBT.
3. Text object on top: `All three algorithms agree: multimorbidity and kidney disease drive high cost`.

---

## Part 6 (optional) — Dashboard 5: Comorbidity heatmap (Appendix D)

Use this if you have time; §3.1 quotes "COPD with stroke is seven times more common among high-cost patient-years" without a figure.

1. New sheet `Comorbidity`, source `comorbidity`.
2. Columns: **Cost Group**, then **Condition A**. Rows: **Condition B**. Marks: **Square**.
3. **Pct Of Group** (AVG) to **Color** (sequential Blue) and to **Label** (1 decimal, suffix `%`).
4. Sort **Cost Group** so `High cost` is on the left.
5. Title: `Share of patient-years with both conditions: high-cost vs rest (%)`.
6. Dashboard `D5 Comorbidity`, Fixed 1200 × 700.

---

## Part 7 — Polish (all dashboards)

- Every chart has a title that states the finding, not just the variable.
- Axis titles with units (%, $, count). Thousands separators on counts.
- No 3-D, no pie charts, no red/green pairs (colour-blind safe).
- Tooltips: remove fields that mean nothing to a reader (e.g. `Number of Records`).
- Small grey footnote text object on each dashboard: `Source: author's analysis of MedicalClaimsSynthetic1M (synthetic CMS DE-SynPUF), PySpark.`

---

## Part 8 — Save and export

1. **Save the workbook.**
   - If **File → Save As…** offers *Tableau Packaged Workbook (.twbx)*, save it as `tableau\MedicareHighCost.twbx` (this keeps the CSV data inside).
   - Otherwise use **File → Save to Tableau Public As…**, name `MedicareHighCost`. This publishes it publicly; the data is synthetic, so that is fine. Do **not** put the Tableau Public link in the report (the brief allows no links except the dataset).
2. **Export each dashboard as an image:** open the dashboard tab → **Dashboard → Export Image…** → save as:
   - `D1` → `Screenshots\T01.png`
   - `D2` → `Screenshots\T02.png`
   - `D3` → `Screenshots\T03.png`
   - `D4` → `Screenshots\T04.png`
   - `D5` (optional) → `Screenshots\T05.png`

   If Export Image is not available in your version, use Win + Shift + S around the dashboard area and save under the same names.
3. **Evidence with user ID** (for Appendix D): one full-window screenshot of Tableau with a dashboard open **and** the Windows taskbar or a File Explorer window at `D:\...\tableau` showing the user folder. Save it as `Screenshots\T06.png`.

---

## Part 9 — Notes for Appendix D

Appendix D asks for each dashboard's data source, sheets, calculated fields and filters. Fill this in as you build (copy it into the report later):

| Dashboard | Data source(s) | Sheets | Calculated fields | Filters / interaction |
|---|---|---|---|---|
| D1 | lorenz, by_chronic | Lorenz curve, Rate by conditions | Equal share | — |
| D2 | segments | State map, Rate by age band | High-cost rate, Mean reimbursement | Age band, sex, race (all sheets of the source); map used as filter; "Other" excluded from map |
| D3 | metrics, confusion, threshold | PR-AUC by model, Confusion matrices, Threshold trade-off | Correct | Majority class excluded; model dropdown on threshold sheet |
| D4 | drivers | LR odds ratios, RF importance, GBT importance | Odds ratio, Feature label | Model (context) + Top 10 |
| D5 | comorbidity | Comorbidity | — | — |

When the images are saved, ask Claude to place T01–T04 in Figures 6–9 and to write Appendix D and the Tableau step of Appendix A.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| A line chart shows one point or a single bar | The x field is aggregated: right-click it → Dimension → Continuous. |
| Percent shows 5,150% | The column is already 0–100: use Number (Custom) with a `%` suffix, not Percentage. |
| Map shows dots or nothing | `State` needs Geographic Role → State/Province; marks type Map. |
| "1 unknown" on the map | That is the "Other" state code 54; Filter data. |
| Top 10 shows the top 10 across all models | Put the Model filter in context (right-click → Add to Context). |
| Filters on D2 only change one sheet | Filter card ▼ → Apply to Worksheets → All Using This Data Source. |
| Numbers differ from the report | The report quotes the notebook. Re-check the aggregation (SUM vs AVG) and that no filter is left on. |
