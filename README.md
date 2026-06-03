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

A dimensional data model was designed to integrate Enrollment, Biometric, Demographic, Risk Assessment, and CBGI datasets into a unified analytical layer.
The model follows a star-schema approach using shared Date and Geography dimensions, enabling consistent filtering and cross-functional analysis across multiple operational datasets. Geographic keys were engineered to establish relationships between state and district-level records, while a dedicated Date dimension supported temporal analysis and trend monitoring.This modeling approach enabled the development of custom analytical frameworks such as the Child Biometric Gap Index (CBGI), district risk assessment, monthly growth analysis, and district prioritization while maintaining scalable dashboard performance.

## Analytical Framework
To move beyond traditional activity-based reporting, the project was structured around three analytical layers. Each layer was designed to progressively move from operational monitoring to coverage-gap identification and finally district-level intervention prioritization.

### 1. District Operational Risk Framework

A district-level operational risk framework was developed to prioritize intervention efforts using five risk indicators:

#### R1 – July Spike Exposure
Measures dependence on the July 2025 biometric activity surge. Higher dependence indicates greater operational risk.

#### R2 – Growth Volatility
Measures instability in month-on-month biometric update growth. Higher fluctuations receive higher risk scores.

#### R3 – District Concentration Risk
Measures the concentration of operational activity within a district. Higher concentration indicates greater risk.

#### R4 – Absolute Load Pressure
Measures operational workload based on biometric update volumes. Higher workloads receive higher risk scores.

#### R5 – Adult Skew Indicator
Measures the imbalance between adult update activity and child biometric participation. Higher adult dominance indicates greater child coverage risk.

The five indicators were combined into a composite operational risk score and integrated with the Child Biometric Gap Index (CBGI) to classify districts into Critical, High, Moderate, and Low priority categories. This framework enabled systematic identification of districts requiring operational attention and targeted intervention.

### 2. Child Biometric Gap Index (CBGI)

While operational activity could be measured using update volumes, there was no direct mechanism to evaluate whether child biometric participation was keeping pace with enrollment activity.

To address this limitation, the Child Biometric Gap Index (CBGI) was developed.

CBGI measures the relative gap between child biometric activity and enrollment activity, enabling districts to be compared on a common scale.

The framework was designed to:

* Identify districts with weak child biometric participation
* Quantify child coverage gaps
* Rank districts based on coverage severity
* Support evidence-based intervention planning

Higher CBGI values indicate larger child coverage gaps and greater operational concern.

### 3. District Risk Prioritization Framework

Identifying coverage gaps alone was insufficient for prioritizing intervention efforts. To support decision-making, a district-level risk framework was developed by combining operational indicators with Child Biometric Gap Index (CBGI) scores.

The framework evaluated districts based on:
* Child biometric coverage gaps
* Operational update intensity
* Monthly activity behavior
* Growth and performance indicators

Districts were classified into four intervention categories:
* Critical
* High
* Moderate
* Low

This framework transformed descriptive operational data into a district prioritization system capable of identifying regions where operational attention would have the greatest impact.





