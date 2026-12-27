# Primary Education Inequality Analysis — Parigi Moutong

> **EDA & Civic** · `CIVIC ANALYTICS`

Multi-source data science study integrating Dapodik, BPS PODES, and Rapor Pendidikan across 23 sub-districts (2023–2025) to detect teacher shortages and instability.

## Key Metrics
- **23 Kec.** — Sub-Districts Audited
- **4.85 vs 9.75** — Teacher/School Ratio Gap

## Tech Stack
`Data Integration` · `Feature Eng.` · `Trend Analysis` · `Storytelling`

## Problem Statement
Disparities in teacher allocation across Parigi Moutong's 23 sub-districts created 'education deserts' alongside overstaffed zones, undermining equitable access to primary schooling.

## Pipeline & Architecture
```text
Dapodik + BPS PODES + Rapor Pendidikan -> Join (Kecamatan, Period) -> Engineer Teacher/School Ratio & Std Dev Stability -> 5-Period Strategic Classification
```

## Methodology & Key Decisions
1. Merged three institutional datasets across five academic semesters (2023/2024 Ganjil through 2025/2026 Ganjil) and transformed wide tables into long format.
2. Computed per-sub-district mean teacher-to-school ratios and temporal standard deviation to separate structural shortages from staffing volatility.
3. Identified gender workforce composition (71.9% female teachers) to inform remote-area placement safety and accessibility policy.

## Results & Impact
Flagged chronic crisis areas (Sidoan 4.85, Bolano 5.73), surplus candidates for redeployment (Torue 9.75, Parigi 9.15), and unstable districts (Palasa, Taopa, Torue).

## Presentation Slides
- Download / view deck: [`Parigi_Moutong_Education_Inequality_DS.pptx`](Parigi_Moutong_Education_Inequality_DS.pptx)

---

Part of **[Rahma Aulia Azzahra Laeho's Data Science & ML Portfolio](https://github.com/Day07ra/portfolio)** · S1 Sains Data, Universitas Teknologi Yogyakarta (GPA 4.00)
