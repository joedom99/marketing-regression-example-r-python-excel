# Marketing Regression Example (Excel, R, and Python)  
A practical comparison of three analytics tools using the same marketing dataset.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Data Science](https://img.shields.io/badge/Topic-Data%20Science-brightgreen.svg)
![Language](https://img.shields.io/badge/Languages-R%20%7C%20Python-lightgrey.svg)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow.svg)

## Overview  

This repository supports my blog article **“Which Should You Use for Small Data Projects: R, Python, or Excel?”**.  
The goal is to show how each tool approaches the same simple analysis using a small but realistic PPC marketing dataset.

The example focuses on understanding the relationship between **Google Ads spend** and **conversions**, which we define as **clicks** for this walkthrough. Although conversions can represent many business actions, using clicks keeps the model simple and easy to follow.

## What’s Included  

This repo contains the core files referenced in the article:

- **`google_ppc_data.csv`**  
  A fictional 24-month dataset (Dec 2023 – Nov 2025) used for all regression examples.

- **`regression_example.R`** *(coming soon)*  
  An R script that loads the dataset, runs a linear regression, and generates a visualization.

- **`regression_example.ipynb`** *(coming soon)*  
  A Python notebook performing the same regression using pandas, scikit-learn, and matplotlib.

As the article is completed, these additional files will be uploaded so readers can follow along or build on the analysis.

## Dataset Summary  

The dataset contains 24 monthly observations with three variables:

- **Date** – formatted as `YYYY-MM-DD` (easy for Excel, R, and Python to parse)  
- **Google_PPC_Spend** – monthly Google Ads budget  
- **Conversions** – defined as clicks for this example, though a conversion may represent any meaningful business action  

The data includes realistic trends and seasonal patterns commonly found in Google Ads.

## How to Use This Repository  

1. Download or clone the repo  
2. Open the CSV in Excel for the spreadsheet version of the regression  
3. Run the R script or Python notebook once they are added  
4. Compare workflows, outputs, and visualizations across the three tools  
5. Adapt the code or dataset for your own projects or training

This repo is intended as a practical, hands-on learning resource for marketers and analysts.

## License  

This project is licensed under the **MIT License**.

---
Created by **Joe Domaleski**  
Marketing Data Science with a focus on real-world analytics for marketers.
