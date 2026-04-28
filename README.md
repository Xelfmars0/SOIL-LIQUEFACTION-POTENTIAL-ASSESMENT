# Liquefaction Susceptibility Assessment using Machine Learning and Physical Modelling 🌍🔬

This repository contains the machine learning pipelines, evaluation metrics, and predictive models developed for assessing earthquake-induced soil liquefaction in the hydraulically reclaimed sands of coastal Nigeria. 

This project bridges the gap between pure computational data science and practical geotechnical engineering through a **Physical-Digital Crossover framework**, validating advanced ML models against 1-g physical shaking table tests using local Osun River sand.

---

## 📌 Project Overview
Earthquake-induced soil liquefaction poses a severe threat to structural integrity, particularly in loosely compacted hydraulic fills. Traditional empirical methods (e.g., the Simplified Procedure) are often overly conservative or highly scattered. 

This project utilizes the **Next Generation Liquefaction (NGL) database** to train and benchmark five machine learning classifiers. Crucially, the models are evaluated not on standard accuracy, but on dynamically optimized **Precision-Recall metrics** to enforce a strict minimum safety threshold (Recall > 90%) essential for civil engineering applications.

### Key Innovations:
1. **Dynamic Safety Thresholding:** Moving beyond default 0.50 probability thresholds to mathematically minimize False Negatives (missed liquefaction events).
2. **Imbalance Handling:** Utilizing SMOTE and native class weights to prevent majority-class bias in natural geotechnical datasets.
3. **Transparent Logic:** Deploying SHAP (SHapley Additive exPlanations) to break the algorithmic "black box" and prove the models respect the physics of soil mechanics.
4. **Physical Validation:** Ground-truthing digital predictions using laboratory cyclic loading data from a custom acrylic shaking tank.

---

## 📁 Repository Structure

```text
├── 📂 data/
│   ├── FULL_Dataset_Final_With_Additional_Params.csv  # Raw NGL dataset (755 observations)
│   └── Cleaned_Data.csv                               # Processed dataset (Redundant features removed)
│
├── 📂 models/
│   ├── liquefaction_prediction_model.pkl              # Final serialized model (XGBoost/Pipeline) ready for deployment
│   └── ...                                            # (Any other saved model architectures)
│
├── 📂 notebooks/
│   └── MODEL_BUILDING.ipynb                           # The core Jupyter Notebook containing EDA, preprocessing, model training, and SHAP analysis
│
├── 📂 results/
│   ├── Optimized_Threshold_Classification_Reports.csv # Final comparative evaluation metrics (Precision, Recall, F1)
│   ├── 📂 shap_plots/                                 # SHAP global summary and bar plots for all 5 models
│   └── 📂 pr_curves/                                  # Precision-Recall curves mapping the safety thresholds
│
└── README.md
