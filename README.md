# CO2-to-Formate Electrocatalyst Experimental Database

This repository provides the experimental datasets developed for the research article:

**A Data-Driven Study of Alloy Electrocatalysts for CO2-to-Formate: Open Experimental Database, Interpretable Machine Learning, and Predictive Platform**

**Preprint:** [arXiv link]

**Journal status:** Submitted to *[Journal Name]*

## About the Dataset

The datasets were constructed from experimental data reported in recent literature on electrocatalytic CO2 reduction to formate, with a primary focus on alloy electrocatalysts.

The collected information was organized into a structured format containing:

- elemental composition and atomic descriptors,
- catalyst-specific information, including morphology, processing/preparation method, and support/electrode configuration,
- operating conditions, including electrolyte, molar concentration, pH, and applied potential, and
- electrochemical performance.

Two separate datasets are provided because formate Faradaic efficiency (FEFormate) and current density (j) were not reported for every experimental condition:

1. **FE_Formate dataset** — 585 experimental records
2. **Current density (j) dataset** — 519 experimental records

These datasets contain the complete curated data used for machine-learning model development and evaluation in the associated research article. A fixed training/test split is not provided. In the study, each dataset was randomly divided into training and testing sets at an 80:20 ratio, and the model evaluation was repeated 100 times using independent random splits.

## Data Usage

The datasets are openly provided to support:

- inspection of the structured experimental data,
- independent data analysis,
- development and evaluation of machine-learning models, and
- further data-driven studies of CO2-to-formate electrocatalysts.

Users of these datasets should note that the data were collected from published experimental studies and therefore reflect the catalyst systems, experimental conditions, and reporting practices represented in the source literature.

## Associated Research Article

**Title:**  
*A Data-Driven Study of Alloy Electrocatalysts for CO2-to-Formate: Open Experimental Database, Interpretable Machine Learning, and Predictive Platform*

**Preprint:** [arXiv link]

**Status:** Submitted to *[Journal Name]*

A public web-based predictive platform associated with this study is also available:

https://datadrivenco2hcooh2026.streamlit.app/

The platform enables individual and batch predictions of FEFormate and current density for user-defined catalyst compositions and experimental conditions.

## Citation

If you use this dataset in your research, please cite the associated article:

Rittiruam, M. *A Data-Driven Study of Alloy Electrocatalysts for CO2-to-Formate: Open Experimental Database, Interpretable Machine Learning, and Predictive Platform.* [Journal information to be updated after publication]

Preprint: [arXiv link]

## License

[soon]
