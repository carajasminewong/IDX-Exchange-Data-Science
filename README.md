# IDX Exchange Data Science Internship: Predicting California Property Close Price

Machine learning model to predict close price of California properties based on its features (bedrooms, bathrooms, lot size, etc.)

## Contents
- [Dataset](#dataset)
- [Preprocessing](#preprocessing)
- [Models Tested](#models-tested)
- [Best Results](#best-results)

## Dataset
CRMLS (California Regional Multiple Listing Service) files from May 2025 - June 2026
- Categorical features: City, County, District
- Numerical features: Living Area, Bedrooms, Bathrooms, Lot Size, Year Built, Bed-Bath Ratio, Lot Area Ratio, Age of Property, Relative Size (County)

## Preprocessing
- Cleaning
  - Missing Values: dropped columns with high missing values
  - Filtering: removed rows with invalid Close Price and extreme outliers, removed rows with logical inconsistencies (ex: List Date after Close Date, Living Area of 0) 
- Added Geographic Data: spatially joined coordinates with CA 2026 School District Boundaries
- Train-Validation-Test split:
  - Train: May 2025 - April 2026 (92.23% — 280,207 rows)
  - Validation: May 2026 (3.74% — 11,368 rows)
  - Test: June 2026 (4.02% — 12,225 rows)

## Models Tested
- Evaluation Metrics: $R^2$, MAE ($), MAPE (%), MdAPE (%)
  
| Model | R² | MAE | MAPE (%) | MdAPE (%) |
| :--- | :---: | :---: | :---: | :---: |
| **LightGBM (Decision Tree)** | **0.857** | **190,005.28** | **13.09%** | **9.10%** |
| Random Forest (sklearn) | 0.845 | 194,832.40 | 13.27% | 9.04% |
| Decision Tree | 0.827 | 206,805.66 | 14.13% | 9.49% |
| LightGBM (Random Forest) | 0.791 | 228,055.64 | 15.42% | 11.32% |
| Linear Regression (Ridge) | 0.639 | 247,660.13 | 16.74% | 12.07% |

## Best Results
- Gradient-boosted Decision Tree model performed the best across most metrics (MAPE, $R^2$, MAE)
  - Selected LightGBM Decision Tree Model for the Streamlit App
- Random Forest Performed similarly although with slightly better MdAPE




