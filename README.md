# BIOSTAT 721 - Project 1: Ovarian Cancer Analytic Dataset & Summary Analysis
Author: Gaeun Jeon
Date: October 15, 2026

## Purpose
This project processes patient-level and encounter-level clinical data for women with active ovarian cancer undergoing chemotherapy to build a clean, usable analytic dataset for predicting unanticipated emergency department (ED) visits or hospital admissions between chemo appointments. It includes data cleaning, white blood cell (WBC) categorization, encounter-level WBC distributions, and a patient-level baseline characteristics table (Table 1).

## Data Source
Data were obtained from the BIOSTAT 721 Project 1 assignment on Canvas, consisting of two CSV files:
- `PatientData.csv`: patient-level demographic and comorbidity data (one row per patient)
- `EncounterData.csv`: encounter-level clinical visit data covering office visits, ED visits, and hospitalizations (one row per patient-encounter)

## File Structure
- `Jeon_Gaeun_Project1.Rmd`: main R Markdown source file containing data merging, cleaning, variable summaries, and summary tables.
- `PatientData.csv` & `EncounterData.csv`: raw input CSV datasets placed in the root project directory.
- `README.md`: project documentation.

## How to Reproduce
1. Ensure R and RStudio are installed.
2. Place `Jeon_Gaeun_Project1.Rmd`, `PatientData.csv`, and `EncounterData.csv` in the same working directory.
3. Install the required R packages by running:
   ```r
   install.packages(c("tidyverse", "lubridate", "knitr", "gt", "gtsummary"))
