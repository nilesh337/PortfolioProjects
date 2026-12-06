# The Fresher Crunch

**Did the 2023-24 fall in placement at top engineering colleges line up with the slowdown in IT fresher hiring?**

An analysis of 25 top-ranked Indian engineering colleges, 10 IT companies, and market signals from 2019-20 to 2023-24.

* 🔗 **Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/views/college_yearly_summary/Dashboard7)
* 📄 **Presentation Slides:** *Coming soon*

---

## Table of Contents

* [Summary](#summary)
* [Data](#data)
* [Method](#method)
* [Limitations](#limitations)
* [Files](#files)
* [Author](#author)

---

## Summary

* **Overall Placement Drop:** Placement rose from **71.2%** (batch 2019-20) to **81.5%** (batch 2022-23), then fell to **73.9%** (batch 2023-24)—a **7.6-point fall**, or **4.5 points** without three colleges I could not re-check.
* **Broad Impact Across Colleges:** Every college type fell. State/Govt fell most (**-10.9 points**), and **21 of 25** colleges lost ground.
* **IT Headcount vs. Fresher Hiring:** Six large IT companies' combined headcount fell **3.7%** in FY2023-24, the only shrinking year. In **8 of 9** cases where a company cut fresher hiring, its total headcount was still growing.
* **Timing Alignment:** The best-placed batch (2022-23) was due to join in the weakest hiring year (FY2023-24). The data shows timing and association, not cause.

---

## Data

| Source | Used for | Evidence level |
| :--- | :--- | :--- |
| **NIRF Engineering data** (2022 and 2025 reports) | Placement, higher studies, salary for 25 colleges | Moderate |
| **Company annual reports and statements** | Headcount (10 companies), fresher hires (29 of 50 company-years) | Moderate |
| **Naukri JobSpeak, Xpheno (via news), DPIIT, Inc42** | Sector hiring, startup jobs and layoffs | Limited to moderate |

---

## Method

* **Weighted Aggregation:** Group figures add up counts first and then divide (`placed % = placed ÷ graduating students`).
* **Cohort-to-Fiscal-Year Matching:** Each graduating batch is matched to the fiscal year it joins work (batch 2023-24 joins FY2024-25). A second view matches by the year offers are made.
* **Outlier & Sensitivity Testing:** Three colleges with swings above 25 points (KIIT, Andhra, Aligarh) are tested with and without; low-confidence company rows are tagged and kept out of headline results.
* **Verification:** Figures were extracted with AI assistance, checked for internal consistency, and three key figures were confirmed against news reports.

---

## Limitations

* **Sample Scope:** Top-ranked sample, all B.Tech branches together: results are a best case, and not specific to IT.
* **Report Coverage:** Two NIRF reports; the 2022-23 to 2023-24 comparison comes from one.
* **Unverified Outliers:** Three colleges were not re-checked against source PDFs.
* **Partial Fresher Data:** Headcount is company-wide; fresher figures exist for 29 of 50 company-years.
* **Secondary Market Signals:** Market figures are news reports of industry data; read direction, not exact size.
* **Correlation Only:** Five data points cannot show cause.

---

## Files

* [`data/`](./data) — Cleaned tables used in the analysis
* [`notebooks/`](./notebooks) — Python analysis notebooks
* [`slides/`](./slides) — Presentation deck (PDF)

---

## Dashboard Preview
<img width="682" height="818" alt="Screenshot 2026-12-06 120849" src="https://github.com/user-attachments/assets/d4825b49-687c-4f4b-a545-3b85230885eb" />

---

## Author

**Nilesh Das** · [Connect on LinkedIn](https://www.linkedin.com/in/nilesh-das-2446b1222?utm_source=share_via&utm_content=profile&utm_medium=member_android)
