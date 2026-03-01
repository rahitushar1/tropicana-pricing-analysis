# Tropicana Orange Juice Pricing Analysis

**Course:** BUMK742 – Marketing Analytics for Consulting  
**School:** Robert H. Smith School of Business, University of Maryland  
**Project:** #1 – Optimal Pricing Decisions for Tropicana 64oz  
**Group 3:** Heven Abraha, Haotian Du, Wissal Ezzaki, Tushar Rahi, Julia See  
**Date:** October 2025

---

## Project Overview

Nick's Grocery is a regional chain with 15 stores seeking to **standardize and optimize the retail price** of Tropicana Orange Juice (64oz) — their top-selling item in the refrigerated OJ category.

Using 1,560 store-week observations (15 stores × 104 weeks), we analyzed how **price, promotions, and seasonality** drive sales, and identified the profit-maximizing price point.

---

## Key Finding

> **Optimal retail price: ~$3.22/bottle** (practical range: $3.19–$3.29)  
> Wholesale cost: $2.57/bottle | Estimated profit: ~$510/store/week

---

## Repository Contents

| File | Description |
|------|-------------|
| `project1_tropicana_analysis.sas` | Full SAS code: data prep, descriptive stats, 6 regression models |
| `Tropicana.pdf` | Group report / written memo (2 pages + appendices) |
| `Project_1_Pricing_Decisions_for_Tropicana_Orange_Juice.pdf` | SAS output: all model results and diagnostics |
| `Project_1_Case_Assignment.docx` | Original assignment prompt from the professor |

> **Dataset:** `tropic.sas7bdat` is not included in this repo. It is available through the course Canvas page (BUMK742). The data contains store, week, sales quantity (oz), price ($/bottle), and deal promotion indicator for Tropicana 64oz.

---

## Methods

Six regression models were estimated and compared:

| Model | Form | Variables | R² |
|-------|------|-----------|-----|
| 1 | Linear | price, deal | 0.147 |
| 2 | Linear + Seasonal | price, deal, qrt1–3 | 0.160 |
| 3 | Log-Log | log(price), deal | 0.394 |
| 4 | Log-Log + Seasonal | log(price), deal, qrt1–3 | 0.397 |
| 5 | Semi-Log | price, deal | 0.406 |
| **6** | **Semi-Log + Seasonal** | **price, deal, qrt1–3** | **0.409** ✅ |

**Model 6** (Semi-Log with seasonal dummies) was selected as the best model because it achieved the highest R², produced statistically significant price and seasonal effects, and avoided the unrealistically high elasticities seen in log-log models.

---

## How to Run the Code

1. **Set up SAS OnDemand for Academics** (free): [https://www.sas.com/en_us/software/on-demand-for-academics.html](https://www.sas.com/en_us/software/on-demand-for-academics.html)
2. Upload `tropic.sas7bdat` to your SAS home directory
3. Update the `libname` path in `project1_tropicana_analysis.sas` to match your directory
4. Run the full script — output includes descriptive stats, correlations, and all 6 regression models

---

## Results Summary

- **Price** is the dominant demand driver across all models
- A **$1 price increase** reduces sales by ~54% (semi-log model)
- **Seasonality** matters: Q1, Q2, and Q3 each show ~12% higher sales than Q4
- **Promotions (DEAL)** are not independently significant once price is controlled — their effect is captured through temporary price reductions
