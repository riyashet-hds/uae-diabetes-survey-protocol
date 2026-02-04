# UAE Workforce Diabetes Risk Survey: Study Protocol and Instrument Development

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## Project Overview

This repository contains a **research protocol and survey instrument** designed for a cross-sectional study examining the relationship between digital health literacy (eHealth literacy) and diabetes risk among the UAE workforce population. 

**Important Note:** This was a study design exercise completed as coursework. **No data collection was performed.** The repository documents research design capabilities including instrument development, variable codebook creation, and analytical planning.

---

## Study Design Summary

**Research Question:** Does digital health literacy (eHEALS score) predict diabetes risk (FINDRISC score) among working adults in the UAE, and is this relationship mediated by online health-seeking behavior and self-efficacy?

**Study Type:** Cross-sectional survey  
**Target Population:** Working adults (≥18 years) employed in the UAE  
**Sample Size (Planned):** 385 participants (power calculation documented)  
**Data Collection Method:** Online structured questionnaire  
**Primary Analysis:** Hierarchical logistic regression with mediation analysis

---

## Research Instruments

### Survey Components

1. **Eligibility & Demographics (8 items)**
   - Age, gender, nationality, education, income, employment type
   - UAE-specific workforce stratification variables

2. **FINDRISC Diabetes Risk Assessment (8 items)**
   - Validated Finnish Diabetes Risk Score adapted for UAE context
   - Anthropometric measures, lifestyle factors, clinical history
   - Outcome: Binary diabetes risk (high vs. low/moderate)

3. **eHEALS Digital Health Literacy Scale (5-item short form)**
   - Validated instrument measuring perceived ability to find, evaluate, and use online health information
   - Primary predictor variable

4. **Mediator Variables (2 items)**
   - Online health-seeking behavior (past 6 months)
   - Self-efficacy for diabetes self-management

5. **Impact Variable (1 item)**
   - Readiness to use digital diabetes screening tools

### Instrument Adaptations

- FINDRISC modified to include UAE-typical dietary patterns (dates, Arabic coffee)
- Nationality categories reflecting UAE's multicultural workforce demographics
- Income brackets adjusted for UAE cost of living (AED currency)
- Employment types including prevalent sectors (oil & gas, hospitality, construction)

---

## Analytical Framework

### Planned Statistical Analyses

**Primary Analysis:** Hierarchical logistic regression
```
Model 1: Diabetes risk ~ eHEALS (crude association)
Model 2: + demographics (age, gender, nationality, SES)
Model 3: + lifestyle factors (physical activity, diet)
Model 4: + clinical factors (BP medication, glucose history)
```

**Mediation Analysis:** Baron & Kenny approach testing whether eHEALS → diabetes risk pathway operates through:
1. Online health-seeking behavior
2. Self-efficacy for diabetes management

**Sensitivity Analyses:**
- Stratification by nationality group (Emirati vs. expat populations)
- Stratification by employment sector (office vs. manual labor)
- Alternative FINDRISC cutoffs (continuous score vs. binary categorization)

### Sample Size Justification

Power analysis for logistic regression:
- Assumed odds ratio: 1.5 for eHEALS effect on high diabetes risk
- Baseline prevalence: 15-20% high diabetes risk (based on UAE diabetes estimates)
- Power: 80%, α = 0.05
- **Required sample size:** N = 385

---

## Repository Contents

```
├── README.md                           # This file
├── component_a_questionnaire.pdf       # Complete survey instrument
├── component_b_rationale_doc.pdf       # Study design rationale and literature review
├── component_c_knit_codebook.Rmd      # Variable codebook with R code
├── component_c_knit_codebook.html     # Compiled codebook documentation
└── LICENSE                             # CC BY 4.0 license for documentation
```

---

## Research Design Capabilities Demonstrated

This protocol demonstrates competency in:

✅ **Instrument selection:** Identification and adaptation of validated scales (FINDRISC, eHEALS)  
✅ **Cultural adaptation:** Modification of international instruments for UAE context  
✅ **Variable specification:** Comprehensive codebook with data types, coding schemes, analytical purposes  
✅ **Statistical planning:** Pre-specification of analytical approach including confound control  
✅ **Power analysis:** Sample size justification based on effect size assumptions  
✅ **Research ethics:** Consideration of consent procedures and data protection (GDPR compliance)

---

## Study Limitations and Design Considerations

### Acknowledged Limitations

**Cross-sectional design:** Cannot establish causality; only associations  
**Self-report bias:** All measures based on participant report (no objective anthropometry)  
**Selection bias:** Online survey may exclude individuals with low digital access  
**Language:** English-only questionnaire may limit participation among certain nationality groups  
**Generalizability:** UAE workforce may not represent other Gulf Cooperation Council (GCC) countries

### Ethical Considerations

- Anonymous data collection (no personally identifiable information)
- Voluntary participation with informed consent  
- Right to withdraw at any time
- Data storage compliant with UAE data protection regulations
- Institutional Review Board (IRB) approval would be required before implementation

---

## Connections to UAE Health Priorities

This study design aligns with several UAE National Health Agenda priorities:

- **Diabetes prevention:** UAE has one of the world's highest diabetes prevalence rates (~15-20%)
- **Digital health adoption:** Supporting UAE's digital transformation strategy
- **Workplace wellness:** Engaging the private sector in health promotion
- **Evidence-based interventions:** Informing targeted diabetes screening programs

The framework could inform development of workplace-based digital health interventions tailored to the UAE's multicultural workforce.

---

## Why This Work Matters (Despite No Data Collection)

While no data collection occurred, the protocol design process demonstrates several valuable research skills:

1. **Literature synthesis:** Identification of research gaps requiring investigation
2. **Methodological rigor:** Appropriate study design for the research question
3. **Cultural competence:** Adaptation of Western instruments to non-Western context  
4. **Practical feasibility:** Consideration of real-world implementation challenges
5. **Regulatory awareness:** Understanding of ethical and legal requirements

These capabilities transfer directly to dissertation research and applied health services research roles.

---

## Future Implementation

If this study were to be conducted, key next steps would include:

1. **IRB approval:** Submit protocol to University of Birmingham and UAE institutional ethics boards
2. **Pilot testing:** Test questionnaire with 20-30 participants for face validity and completion time
3. **Translation:** Develop Arabic version for broader workforce participation  
4. **Recruitment:** Partner with UAE employers for workplace-based distribution
5. **Data management:** Establish secure database with appropriate access controls
6. **Analysis:** Execute pre-registered statistical analysis plan

---

## Project Provenance

**Author:** Riya Shet  
**Affiliation:** MSc Health Data Science, University of Birmingham  
**Course:** Epidemiology and Public Health Research Methods  
**Date:** January 2026  
**Status:** Completed study design coursework; **data collection not performed**

**Note:** This work represents research design and planning capabilities. It is **not** a completed empirical study.

---

## License

Documentation licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).  
You are free to share and adapt with appropriate attribution.

---

## Contact

**Riya Shet**  
MSc Health Data Science Student  
University of Birmingham

GitHub: [@riyashet-hds](https://github.com/riyashet-hds)

---

**Repository Purpose:** Documentation of research design capabilities for portfolio completeness.  
**Status:** Design-only; not part of active research program.
