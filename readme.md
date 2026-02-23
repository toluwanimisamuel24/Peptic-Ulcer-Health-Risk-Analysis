# Peptic Ulcer Health Risk Analysis Project

## Project Overview

This project analyzes peptic ulcer disease progression using a real-world dataset of **500 patients** diagnosed between 2015 and 2025. The analysis is structured around the **four clinical stages** of peptic ulcer development:

- **Stage 1**: Erosion (superficial mucosal damage)  
- **Stage 2**: Acute Ulcer (true ulcer formation)  
- **Stage 3**: Chronic Ulcer (persistent, deeper ulcer with scarring)  
- **Stage 4**: Complicated Ulcer (bleeding, perforation, penetration, or obstruction)

**Dataset**: `Ulcer Dataset.csv` (500 anonymized patient records)  
**Variables include**: age, sex, BMI, H. pylori status, ulcer history, medication type & duration, smoking/alcohol, pain severity & pattern, GI/bleeding symptoms, ulcer size & depth, hemoglobin, stool occult blood, stage, treatment category, hospitalization, outcome (healed/persistent), date of diagnosis.

**Tools Used**:
- Microsoft Power BI (dashboards & visualizations)

**Objective**: Identify progression patterns, key risk factors, medication associations, and temporal trends to support preventive strategies — especially relevant in resource-limited healthcare settings such as Nigeria.

**Analyst**: Raji Toluwanimi Samuel  
**Location**: Abuja, Nigeria  
**Date**: February 2026

## Methodology

1. Imported `Ulcer Dataset.csv` into Power BI  
2. Filtered views by `Ulcer_stage`  
3. Calculated KPIs:
   - Total patients
   - Average age, BMI, ulcer size (mm), pain severity (1–10)
   - Trends over time (patients, BMI, pain severity)
4. Created visuals:
   - Pie chart → Ulcer history distribution
   - Line chart → Age group distribution
   - Horizontal bar → Ulcer depth prevalence
   - Stacked bar → Medication type × Outcome (healed vs persistent)
   - Bar chart → Pain pattern distribution
   - Wavy line charts → Temporal trends (2015–2025)

## Findings by Stage

### Stage 1: Erosion

- Total Patients: **170**  
- Avg Age: **51.7** years  
- Avg BMI: **27.45**  
- Avg Ulcer Size: **15.1 mm**  
- Avg Pain Severity: **5.54**  
- Ulcer History: Previous 41.2%, None 33.5%, Recurrent 25.3%  
- Dominant Age Group: 62–71 years (47 patients)  
- Ulcer Depth: Erosion (93), Superficial (41), Deep (36)  
- Most common pain pattern: Postprandial (58)

![Stage 1 Dashboard](/Dashboard%20Screenshots/Stage%201%20Ulcer.png)

### Stage 2: Acute Ulcer

- Total Patients: **129**  
- Avg Age: **52.0** years  
- Avg BMI: **27.46**  
- Avg Ulcer Size: **15.3 mm**  
- Avg Pain Severity: **5.57**  
- Ulcer History: Previous 41.1%, None 33.3%, Recurrent 25.6%  
- Dominant Age Group: 62–71 years (39 patients)  
- Ulcer Depth: Superficial (86), Deep (22), Erosion (21)  
- Most common pain pattern: Postprandial (44)

![Stage 2 Dashboard](/Dashboard%20Screenshots/Stage%202%20Ulcer.png)

### Stage 3: Chronic Ulcer

- Total Patients: **121**  
- Avg Age: **52.5** years  
- Avg BMI: **27.46**  
- Avg Ulcer Size: **15.5 mm**  
- Avg Pain Severity: **5.60**  
- Ulcer History: Previous 41.3%, None 33.9%, Recurrent 24.8%  
- Dominant Age Group: 62–71 years (35 patients)  
- Ulcer Depth: Deep (87), Superficial (19), Very Deep (15)  
- Most common pain pattern: Postprandial (41)

![Stage 3 Dashboard](/Dashboard%20Screenshots/Stage%203%20Ulcer.png)

### Stage 4: Complicated Ulcer

- Total Patients: **80**  
- Avg Age: **51.7** years  
- Avg BMI: **27.43**  
- Avg Ulcer Size: **15.2 mm**  
- Avg Pain Severity: **5.55**  
- Ulcer History: Previous 41.3%, None 32.5%, Recurrent 26.3%  
- Dominant Age Group: 62–71 years (23 patients)  
- Ulcer Depth: Very Deep (35), Deep (32), Superficial (13)  
- Most common pain pattern: Postprandial (28)

![Stage 4 Dashboard](/Dashboard%20Screenshots/Stage%204%20Ulcer.png)

## Overall Summary of Findings

- Patient volume decreases sharply with disease progression (170 → 80), suggesting many cases are detected and managed early.
- Demographic & clinical consistency: average age ~52 years, BMI ~27.45 (overweight), ulcer size 15.1–15.5 mm, pain severity ~5.5–5.6 across all stages.
- Ulcer depth progression is clear: erosion → superficial → deep → very deep.
- "Previous" ulcer history dominates (~41%) in every stage → high recurrence risk.
- NSAIDs and aspirin strongly associated with **persistent** (non-healed) outcomes.
- Postprandial pain most frequent overall; nocturnal & mixed patterns increase in later stages.
- No strong upward trend in cases over 2015–2025 (annual average ~46 patients); peaks around 2018–2021 and 2024.

## Suggestive Meanings & Implications

- Early detection and treatment appear effective at preventing progression to complicated ulcers.
- Persistent recurrence (~25–26%) and medication-related cases highlight gaps in long-term management.
- High-risk profile: older adults (62+), NSAID/aspirin users, overweight individuals (BMI ~27.4), recurrent history.
- In Nigeria: obesity trends, widespread NSAID use (OTC & prescribed), and variable healthcare access likely contribute to burden.
- Temporal fluctuations may reflect changes in diagnostic awareness, post-pandemic healthcare recovery, or seasonal factors.

Implications:
- Preventive focus on **H. pylori eradication**, **NSAID risk stratification**, and **lifestyle modification** could substantially reduce complications (bleeding, perforation, hospitalization).
- Supports investment in primary care screening and digital tools for trend monitoring.

## Recommendations

1. Prioritize **early endoscopy** and H. pylori testing for patients with previous ulcers or chronic NSAID/aspirin use.
2. Develop **geriatric medication review protocols** to reduce NSAID exposure in patients >60.
3. Launch public & provider education on **pain pattern red flags** (especially nocturnal & mixed) to promote timely presentation.
4. Promote **BMI reduction** and smoking/alcohol cessation as part of ulcer prevention programs.
5. Integrate simple Power BI-style dashboards in hospitals/clinics for real-time GI disease surveillance.
6. Expand research: larger/multi-center datasets, gender & H. pylori interaction analysis, rural-urban differences.


