# smartwatch-health-data-cleaning
A Python project showcasing data cleaning and preprocessing on smartwatch health metrics.

# Smartwatch Health Data Preprocessing

This repository showcases a step-by-step data cleaning pipeline for raw smartwatch health metrics, preparing the dataset for accurate statistical research.

## 🛠️ The Data Problems Fixed:
* **Data Type Corruption:** Fixed columns like `Sleep Duration` which contained text entries (`"ERROR"`) instead of numbers.
* **Inconsistent Categorization:** Unified messy strings in `Activity Level` (e.g., transforming `"Highly_Active"` and `"Actve"` into clean, standard groups).
* **Missing Value Imputation:** Handled missing tracking IDs and used data-driven strategies (like medians and modes) to safely patch missing features.
* **Outlier Removal:** Removed impossible physiological anomalies (such as an impossible 247.8 BPM heart rate sensor glitch).

## 🧰 Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy
* **Environment:** Google Colab / Jupyter Notebooks

## 📂 Project Structure
* `smartwatch_health_data.ipynb` - The full interactive data cleaning notebook.
* `cleaned_smartwatch_health_data.csv` - The final pristine dataset ready for statistical analysis.
