CONTRÔLE QUALITÉ ET TRAITEMENT DES DONNÉES AVEC PYTHON
# 03 – PYTHON: DATA QUALITY CONTROL AND PROCESSING

## 1. Introduction

This section presents the quality control, cleaning, processing and integration of experimental data for CASE 1 – Group 09.

Python was used to inspect the raw dataset, identify potential inconsistencies, clean the data and integrate the results obtained from the IHC, immunofluorescence (IF) and cell viability analyses.

## 2. Objectives

The main objectives of this analysis are:

- Examine the original `measurements_raw.csv` dataset.
- Identify duplicate records.
- Detect missing values.
- Identify abnormal or biologically impossible values.
- Compare the experimental results with the Northbridge and Westhaven reports.
- Integrate the results obtained by Persons 1 and 2.
- Generate clean and organized datasets.
- Ensure data traceability and reproducibility.

## 3. Tools and Libraries

The analysis was performed using Python and the following libraries:

- **Pandas:** data manipulation and processing.
- **NumPy:** numerical operations.
- **Matplotlib:** graphical representation of results.

## 4. Data Quality Control

The original dataset was examined to identify:

- Duplicate observations.
- Missing values.
- Inconsistent data.
- Abnormal measurements.
- Values outside biologically or mathematically valid ranges.

The original dataset was preserved without modification. All cleaning operations were performed on a separate copy.

## 5. Data Integration

The experimental results obtained from the other group members were integrated into the common dataset.

### 5.1 Immunohistochemistry (IHC)

Integration of the nine IHC measurements, including the DAB-positive area percentage, under the Negative, Positive and Treated conditions.

### 5.2 Immunofluorescence (IF)

Integration of the three measurements of mean red-channel intensity.

### 5.3 Cell Viability

Integration of live and dead cell counts before and after treatment, together with the calculated viability percentages.

## 6. Comparison with External Reports

The experimental results were examined in relation to the Northbridge and Westhaven reports.

This comparison aimed to identify similarities, differences and possible inconsistencies between datasets.

## 7. Generated Files

| File | Description |
|---|---|
| `measurements_raw.csv` | Original dataset |
| `measurements_clean.csv` | Cleaned dataset |
| `fiji_results.csv` | Integrated Fiji measurements |
| `comparison_all.csv` | Combined comparison dataset |
| `quality_control.csv` | Quality control and anomaly report |
| `analysis_starter.ipynb` | Python analysis notebook |

## 8. Reproducibility

All data-processing steps are documented in the Jupyter Notebook `analysis_starter.ipynb`.

The original data are preserved, and the cleaned datasets are stored separately to ensure transparency, traceability and reproducibility.

## 9. Conclusion

Python-based data processing provides an organized approach to quality control, data cleaning and integration of experimental results.

The resulting datasets support the subsequent statistical comparison and scientific interpretation of the experimental findings.

---

**Project:** OSFS – CASE 1  
**Group:** 09 
persone 3 keriz chehd
