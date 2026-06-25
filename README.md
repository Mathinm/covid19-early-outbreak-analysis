# COVID-19 Early Case Trend Analysis & Recovery Insights

An exploratory data analysis project examining early-stage COVID-19 patient
data — who got infected, how it spread, recovery trends, regional impact,
and what factors influenced recovery time.

> Built as a Minor Project submission for the **EdiGlobe Machine Learning
> Internship Program**.

---

## 📋 Business Context

**Client (fictional):** HealthGuard Analytics Pvt. Ltd. — a healthcare data
analytics firm partnered with a national public health authority to analyze
early-stage infectious disease case data.

The authority needed data-driven answers to five questions:
1. Who is getting infected? (demographics)
2. How are infections spreading? (transmission patterns)
3. What are the recovery trends?
4. Which regions are most impacted?
5. What factors influence recovery time?

---

## 🗂️ Dataset

`patient_data.csv` — patient-level case records from the early phase of the
2020 Korea COVID-19 outbreak (2020-01-20 to 2020-03-01).

| Field | Description |
|---|---|
| `id` | Patient identifier |
| `sex`, `birth_year`, `country`, `region` | Demographics |
| `group` | Cluster/source group (e.g. Shincheonji Church) |
| `infection_reason`, `infection_order`, `infected_by` | Transmission detail |
| `contact_number` | Number of traced contacts |
| `confirmed_date`, `released_date`, `deceased_date` | Case timeline |
| `state` | Outcome — `isolated`, `released`, or `deceased` |

**Important data-quality note:** Demographic and outcome fields are sparse —
of 4,212 total records, only ~318 carry full demographic detail, and only
28 patients have a recorded recovery (`released_date`). The remaining
records are still `isolated` (active) as of this snapshot. This reflects
how outbreak data is genuinely collected under time pressure, not a data
error, and is treated as a finding in its own right (see Notebook, Step 1).

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Libraries:** pandas, NumPy, Matplotlib, Seaborn, scikit-learn
- **Methods:** Exploratory Data Analysis, descriptive statistics,
  correlation analysis, linear regression (stretch goal)

Install dependencies:
```bash
pip install -r requirements.txt
```

---

## 📓 Notebook Structure

`COVID19_Analysis.ipynb` follows an 8-step workflow:

1. **Load & Inspect Data** — structure, types, missing values, duplicates
2. **Feature Engineering** — `age` (from `birth_year`, referenced to the
   2020 outbreak year — not the current date), `recovery_duration`
   (confirmed → released, in days)
3. **Descriptive Statistics** — demographics, infection characteristics,
   contact distribution
4. **Visualizations** — gender split, age-by-outcome, regional hotspots,
   infection sources, recovery timeline, regional confirmed-vs-released
   comparison
5. **The 5 Core Business Questions** — answered explicitly with computed
   figures
6. **Correlation Analysis** — heatmap of age / contact_number /
   infection_order / recovery_duration
7. **Linear Regression (optional stretch goal)** — predicting
   `recovery_duration`, evaluated with R² and MAE, with diagnostic plots
8. **Executive Summary** — generated programmatically from the live data,
   framed as recommendations for the public health authority

---

## 🔍 Key Findings

- Demographic data is only available for a documented subset of cases —
  gender split is close to even, with ages skewing middle-aged to older.
- A clear shift in infection reason from travel-linked exposure (early
  cases) to contact-based community transmission (later cases).
- Two regions (Gyeongsangbuk-do and Daegu — tied to a single cluster
  source) account for the largest case share outside the capital area.
- With only 28 recovered patients in this early snapshot, recovery-time
  modeling is data-limited: the regression model's R² is low/negative,
  honestly reflecting sample size rather than a meaningful predictive
  relationship. This is reported as a limitation, not glossed over.

Full reasoning and all charts are in the notebook.

---

## ⚠️ Limitations

- This is an **early-outbreak snapshot**, not the full pandemic timeline —
  findings shouldn't be generalized beyond this window.
- Demographic and recovery fields have substantial missingness, which caps
  how confidently this data can support clinical or policy conclusions.
- The optional regression model is included to demonstrate methodology,
  not as a deployable predictive tool — its low R² is expected given the
  sample size and the absence of clinical features (comorbidities,
  treatment data) that more directly drive recovery time.

---

## ▶️ Running the Notebook

```bash
git clone <this-repo-url>
cd <repo-folder>
pip install -r requirements.txt
jupyter notebook COVID19_Analysis.ipynb
```

Run all cells top to bottom — no manual configuration needed, the dataset
(`patient_data.csv`) is included in this repo.
