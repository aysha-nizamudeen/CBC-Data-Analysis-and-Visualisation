# CBC Data Analysis and Visualisation

**Field:** Medical Laboratory Technology (MLT)  
**Programming Language:** Python  
**Platform:** Google Colab  
**Tools:** Pandas, Matplotlib

## Project Overview

This project explores real-world Complete Blood Count (CBC) laboratory data using Python. The aim is to analyse haematological parameters, visualise their distributions, and investigate the consistency between recorded and calculated CBC values.

This is my first biotechnology coding project, developed as part of my learning in Medical Laboratory Technology and biomedical data analysis.

## Dataset

The project uses a pseudonymised Complete Blood Count dataset obtained from Zenodo.

- **Number of CBC samples:** 523,844
- **Number of columns:** 13
- **Data source:** Klinikum Lippe, Germany
- **Dataset:** Pseudonymized Complete Blood Count Test Data

**Dataset DOI:** https://doi.org/10.5281/zenodo.15674541

The dataset contains haematological parameters including haemoglobin (HB), erythrocytes (ERY), haematocrit (HK), leukocytes (LEUKO), platelets (PLT), MCV, MCH, MCHC and RDW.

## Project Objectives

- Explore and understand a real-world CBC dataset.
- Perform descriptive statistical analysis.
- Calculate MCV, MCH and MCHC using standard CBC formulas.
- Compare recorded and calculated values.
- Investigate discrepancies between recorded and calculated parameters.
- Visualise haematological parameter distributions using histograms.
- Explore potential patterns in MCV discrepancies over time.

## Methods and Analysis

The project includes:

1. Dataset inspection and initial data cleaning checks.
2. Descriptive statistical analysis.
3. CBC formula calculations.
4. Absolute difference calculations between recorded and calculated values.
5. Investigation of the largest discrepancies.
6. Temporal analysis of MCV discrepancies.
7. Scatter plots comparing recorded and calculated MCV values.
8. Histograms illustrating the distributions of CBC parameters.

## Key Findings

- The dataset contained 523,844 records.
- No missing values or exact duplicate rows were identified.
- The mean absolute differences were approximately 0.586 for MCV, 0.196 for MCH and 0.037 for MCHC.
- Approximately 13.54% of samples had an absolute MCV difference greater than 1.
- MCH and MCHC differences greater than 1 were considerably less frequent.
- Daily analysis showed variation in the proportion of samples with elevated MCV discrepancies.

These findings represent exploratory observations and do not establish the causes of the discrepancies.

## Skills Developed

- Python programming
- Google Colab
- Data handling with Pandas
- Descriptive statistics
- Data visualisation
- Exploratory data analysis
- Biomedical data interpretation
- Laboratory quality assurance concepts

## Limitations

This project is intended for educational and exploratory purposes only. The discrepancy threshold used is an exploratory analytical threshold, not a clinically validated laboratory tolerance.

The dataset contains repeated measurements from pseudonymised patients, and the observations should not be assumed to be independent.

The findings should not be used for diagnosis or clinical decision-making.

## Acknowledgements

Dataset source: Zenodo – Pseudonymized Complete Blood Count Test Data.

**Author:** Aysha Nizamudeen  
**Academic Programme:** BSc Biotechnology  
**Concentration:** Medical Laboratory Technology
