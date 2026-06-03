# UIDAI-Operational-Analytics-and-Child-Coverage-Risk-Assessment-
## Project Overview

UIDAI reports millions of Enrollment, Biometric, and Demographic updates every month, but these metrics primarily measure activity volume rather than service effectiveness. A district may show high update activity and still have poor child biometric coverage, making it difficult to identify regions that genuinely require operational attention.

This project was built to address that gap. Using more than 110 million UIDAI operational records, We investigated whether high operational activity translated into adequate child biometric participation across states and districts. The analysis revealed that national trends were heavily influenced by a small group of high-volume states and that raw update counts often masked district-level disparities.

To solve this problem, We developed a Child Biometric Gap Index (CBGI) and a district-level risk prioritization framework that combined operational indicators with child coverage gaps. The solution moves beyond traditional reporting by identifying high-priority districts where intervention is needed despite strong overall UIDAI activity, enabling a more targeted and data-driven approach to operational monitoring.

## Problem Statement

High UIDAI activity does not necessarily indicate effective service coverage. The challenge was to identify districts where child biometric participation lagged despite strong enrollment and update activity, and prioritize them for intervention.

## Dataset Source

The analysis was performed using publicly available UIDAI operational datasets obtained from the UIDAI Open Data Platform.

Datasets Used:
- Enrollment Activity Dataset
- Biometric Update Dataset
- Demographic Update Dataset

## Data Cleaning & Preprocessing

The project involved integrating multiple UIDAI operational datasets covering Enrollment, Biometric Updates, and Demographic Updates. Data preprocessing and transformation were performed using Python (Pandas) and Power BI Power Query to create a unified analytical dataset.

Key preprocessing activities included:

* Standardized state and district names to ensure consistent geographic mapping across datasets(For eg. Orissa,ODISHA,Odisha to odisha).
* Cleaned and validated data by handling missing values, removing duplicates, and verifying record integrity.
* Created common geographic keys to enable dataset integration and relationship modeling (For eg. karnataka_mysuru, odisha_puri).
* Built monthly aggregates and derived metrics for growth analysis and district-level performance tracking.
* Developed a star-schema data model to optimize reporting and dashboard performance.

## Data Model
<img width="1919" height="1021" alt="image" src="https://github.com/user-attachments/assets/58329176-c904-473a-bd8c-5a0bcdd1ee2a" />



