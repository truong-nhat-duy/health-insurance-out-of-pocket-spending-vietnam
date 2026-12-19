# Health Insurance and Out-of-Pocket Health Spending in Vietnam

> **Status: Working project, not peer reviewed.**  
> **Interactive Research Paper (Online):** [Read Full Paper Website](https://truong-nhat-duy.github.io/health-insurance-out-of-pocket-spending-vietnam/)  
> **Manuscript Source:** [View Full LaTeX Manuscript (`latex_manuscript/main.tex`)](./latex_manuscript/main.tex)  
> Results are preliminary and subject to revision. Full mathematical derivations, regression tables, and diagnostic checks are documented in the LaTeX sources inside this repository.

## Overview

This repository contains the Stata replication scripts, execution logs, and LaTeX manuscript sources for an individual research project in **Health Economics** at the **University of Economics Ho Chi Minh City (UEH)** examining the causal and distributional impacts of Social Health Insurance (SHI) on household out-of-pocket (OOP) health expenditures in Vietnam.

Despite achieving near-universal SHI coverage exceeding 92%–97% of households, Vietnam continues to experience persistently high OOP health expenditures (~41.3% of total health expenditure, well above the WHO 30%–35% benchmark) and high rates of catastrophic health spending, particularly in rural areas. This study investigates the **"Coverage–Protection Paradox"** through three empirical pillars:

1. **Decomposing the Dual Effect of Health Insurance (VHLSS 2024):** Using nationally representative cross-sectional data ($N = 46,995$ households across 63 provinces), household OOP spending is decomposed into **inpatient** (catastrophic shocks) and **outpatient** (routine utilization / ex-post moral hazard / supplier-induced demand) expenditures while addressing endogenous insurance selection via a commune-level leave-one-out instrumental variable (**IV-2SLS**).
2. **Quantifying Distributional & Bypassing Penalties (SQREG):** Applying Simultaneous Quantile Regression across the expenditure distribution ($\tau \in \{0.25, 0.50, 0.75, 0.90\}$) to measure how bypassing primary care (*vượt tuyến*) amplifies financial risk at the catastrophic upper tail ($Q_{90}$).
3. **Identifying Institutional Root Causes — Vietnam vs. Thailand (TVSEP 2007–2024):** Leveraging longitudinal panel data across rural Vietnam and rural Thailand, the study contrasts Vietnam's open-ended **Fee-for-Service (FFS)** reimbursement model against Thailand's Universal Coverage Scheme (**UCS**) built on **Capitation** and primary care **gatekeeping** via Two-Way Fixed Effects (**TWFE**), tail quantile regression ($Q_{90}$), and dynamic event-study specifications.

- **Author:** Trương Nhật Duy (Truong Nhat Duy), School of Economics, Law and Government (CELG), University of Economics Ho Chi Minh City (UEH).
- **Period:** Dec 2025 – Mar 2026 (Health Economics, UEH; dates taken from file timestamps).
<<<<<<< Updated upstream
- **Repository Link:** `https://truong-nhat-duy.github.io/health-insurance-out-of-pocket-spending-vietnam/`
=======
>>>>>>> Stashed changes

---

## Summary of Empirical Findings

### Key Research Takeaways
1. **Insurance Expands Routine Healthcare Utilization Rather Than Reducing Mean OOP:** Causal estimates show that SHI increases conditional mean OOP expenditure (`ATE = +0.513***` in PSM; `HI = +1.256***` in weighted IV-2SLS). Decomposing expenditures reveals that this positive effect is driven primarily by **outpatient care** (`+0.292*`), reflecting unlocked pent-up healthcare demand (ex-post moral hazard) and supplier-induced demand (SID) under Vietnam's Fee-for-Service payment structure.
<<<<<<< Updated upstream
2. **Referral Co-Payment Rules Act as a Deterrent Against Rural Bypassing:** For rural households, holding health insurance significantly offsets total OOP spending (`HI × Rural = -0.967***`) and sharply penalizes unnecessary bypassing for mild outpatient conditions (`HI × Rural × Bypassed = -2.971*`). Differential co-payment schedules under referral regulations effectively discourage rural patients from bypassing primary care for routine visits.
3. **Bypassing Primary Care Triggers Severe Catastrophic Tail Risk ($Q_{90}$):** Quantile regressions across the expenditure distribution demonstrate stark heterogeneity. At the 90th percentile ($Q_{90}$), bypassing primary care to seek treatment at higher-level hospitals escalates OOP costs dramatically (`Bypassed = +2.039***`). While SHI functions as a partial financial shock absorber at the upper tail (`HI × Bypassed = -0.605***`), insured households who bypass primary care remain exposed to substantial residual catastrophic expenditure.
=======
2. **Referral Co-Payment Rules Act as a Deterrent Against Rural Bypassing:** For rural households, holding health insurance significantly offsets total OOP spending (`HI × Rural = -0.967***`) and sharply penalizes unnecessary bypassing for mild outpatient conditions (`HI × Rural × Bypassed = -2.971*`).
3. **Bypassing Primary Care Triggers Severe Catastrophic Tail Risk ($Q_{90}$):** At the 90th percentile ($Q_{90}$), bypassing primary care to seek treatment at higher-level hospitals escalates OOP costs dramatically (`Bypassed = +2.039***`). While SHI acts as a partial financial shock absorber at the upper tail (`HI × Bypassed = -0.605***`), insured households who bypass primary care remain exposed to substantial residual catastrophic expenditure.
>>>>>>> Stashed changes
4. **Provider Payment & Gatekeeping Institutions Explain the Vietnam–Thailand Divergence:** Cross-country longitudinal comparisons (2007–2024) show that Thailand's UCS (capitation-based financing paired with mandatory primary care gatekeeping) increases primary care utilization at the conditional mean (`HI × Thailand = +0.554***`) while suppressing catastrophic upper-tail OOP spending at $Q_{90}$ (`HI × Thailand = -0.690***`) far more effectively than Vietnam's open-ended FFS model, particularly following Vietnam's 2016 referral liberalization (*thông tuyến*).
5. **Policy Implications:** Expanding nominal SHI coverage alone cannot eliminate catastrophic health spending in Vietnam. Sustainable financial protection requires transitioning provider payment mechanisms away from open-ended Fee-for-Service toward **capitation** and **Diagnosis-Related Groups (DRGs)**, strengthening grassroots primary care capacity at commune health stations, and recalibrating referral policies (*thông tuyến*) to curb unnecessary hospital bypassing.

### Quantitative Summary Table

| Empirical Dimension | Dataset & Method | Key Parameter / Interaction | Estimate | Economic & Policy Interpretation |
| :--- | :--- | :--- | :---: | :--- |
| **Demand-Expansion Effect (Mean)** | VHLSS 2024 — PSM (`ATE`, $k=1$) | Insured vs. Uninsured (`ln_OOP`) | `+0.513***` `(0.083)` | SHI lowers point-of-service price barriers, unlocking pent-up healthcare demand and increasing routine outpatient/OTC spending ($N = 46,744$ matched). |
| **Total & Outpatient OOP** | VHLSS 2024 — Weighted IV-2SLS | `HI` (Total) / `HI` (Outpatient) | `+1.256***` / `+0.292*` | Positive demand-expansion and supplier-induced demand (SID) effect concentrated in routine outpatient care. |
| **Rural Buffer & Bypass Deterrence** | VHLSS 2024 — Weighted IV-2SLS | `HI × Rural` (Total) / `HI × Rural × Bypassed` (Outpatient) | `-0.967***` / `-2.971*` | Co-payment penalties under referral rules deter unnecessary rural bypassing for mild outpatient conditions. |
| **Weak-IV Robust Inference** | VHLSS 2024 — IV Diagnostics | Anderson-Rubin Wald Test | `F(4, 62) = 8.40***` | Confirms strong joint significance of endogenous insurance terms ($p < 0.001$) despite modest first-stage Kleibergen-Paap $F = 2.77$. |
| **Catastrophic Tail Risk ($Q_{90}$)** | VHLSS 2024 — SQREG ($Q_{90}$) | `Bypassed` vs. `HI × Bypassed` | `+2.039***` vs. `-0.605***` | Bypassing primary care triggers severe cost escalation at $Q_{90}$; SHI acts as an emergency brake (`-0.605`) but does not eliminate catastrophic risk. |
| **Cross-Country Institutional Divergence** | TVSEP 2007–2024 — TWFE vs. SQREG ($Q_{90}$) | `HI × Thailand` at Mean vs. $Q_{90}$ | `+0.554***` vs. `-0.690***` | Thailand's UCS improves primary care access at the conditional mean (`+0.554`) while suppressing catastrophic upper-tail OOP risk (`-0.690`) far better than Vietnam's FFS. |

*Notes: Standard errors in parentheses. `* p < 0.10`, `** p < 0.05`, `*** p < 0.01`. Unweighted diagnostic `ivreg2` specifications yield `HI × Rural = -1.147***`.*
<<<<<<< Updated upstream

---

## Econometric Framework

### 1. Cross-Sectional Identification (VHLSS 2024)
- **Leave-One-Out Instrumental Variable (IV-2SLS):** Addresses endogenous insurance uptake using the commune-level leave-one-out insurance coverage rate ($Z_i$) and its interactions with rural status and bypassing behavior:
  $$Z_i = \frac{1}{N_c - 1} \sum_{j \neq i}^{N_c} INS_j$$
  $$\ln(OOP_i + 1) = \alpha + \beta_1 \widehat{INS}_i + \beta_2 (\widehat{INS}_i \times RURAL_i) + \beta_3 (\widehat{INS}_i \times RURAL_i \times BYP_i) + \gamma X_i + \delta_p + \epsilon_i$$
  Estimated with household sampling weights (`[pw=wt9]`), province fixed effects ($\delta_p$), and standard errors clustered at the province level (`tinh`).
- **Simultaneous Quantile Regression (SQREG):** Estimates heterogeneous effects across $\tau \in \{0.25, 0.50, 0.75, 0.90\}$ with bootstrap replications.
- **Propensity Score Matching (PSM):** Nearest-neighbor matching ($k = 1$) via Probit propensity scores restricted to the common support (`osample`), controlling for province fixed effects with Abadie-Imbens robust standard errors.

### 2. Cross-Country Institutional Panel Analysis (TVSEP 2007–2024)
- **Two-Way Fixed Effects (TWFE):** Absorbs time-invariant household heterogeneity ($\mu_i$) and survey wave shocks ($\lambda_t$), with standard errors clustered at the village level (`village`):
  $$\ln(OOP\_real_{it}) = \alpha + \beta_1 INS_{it} + \beta_2 (INS \times THAI)_{it} + \theta_1 BYP_{it} + \theta_2 (BYP \times THAI)_{it} + \gamma X_{it} + \mu_i + \lambda_t + \epsilon_{it}$$
- **Dynamic Event-Study:** Three-way interaction (`INS_dummy × THAI_dummy × wave`) tracking structural divergence across survey waves following Vietnam's 2014 Health Insurance Law revision and 2016 referral liberalization (*thông tuyến*).

---

## Data Sources & Variable Dictionary

### Datasets
- **VHLSS 2024 (Vietnam Household Living Standards Survey):** Nationally representative cross-section of $N = 46,995$ households across 63 provinces (`VHLSS24_Master_Analysis.dta`).
- **TVSEP (Thailand–Vietnam Socio-Economic Panel, 2007–2024):** Longitudinal household panel across 6 rural provinces (Ha Tinh, Thua Thien Hue, and Dak Lak in Vietnam; Buriram, Ubon Ratchathani, and Nakhon Phanom in Thailand). Cleaned analytical sample: $N = 31,779$ total observations ($N = 29,473$ in $Q_{90}$ regression; $N = 23,754$ in TWFE after dropping singleton households) (`TVSEP_Panel_Clean_CPI_Labelled_Final.dta`).

### Key Variables

| Variable | Dataset | Description |
| :--- | :--- | :--- |
| `ln_OOP`, `ln_OOP_in`, `ln_OOP_out` | VHLSS 2024 | Log of annual household total, inpatient, and outpatient OOP spending (`ln(OOP + 1)`, thousand VND) |
| `ln_OOP_real` | TVSEP | Log of annual household OOP spending deflated by CPI (2010 = 100) and expressed in real PPP USD |
| `INS_DUMMY` / `INS_dummy` | Both | Binary indicator (`1` = household holds health insurance; `0` = uninsured) |
| `hh_vuot_tuyen` / `BYPASSED` | Both | Binary indicator (`1` = bypassed primary healthcare facility to seek care at higher-level hospitals) |
| `RURAL` | VHLSS 2024 | Binary indicator (`1` = rural area; `0` = urban area; TVSEP sample is 100% rural) |
| `THAI_dummy` | TVSEP | Binary indicator (`1` = Thailand UCS regime; `0` = Vietnam FFS regime) |
| `IV_COMMUNE` | VHLSS 2024 | Leave-one-out commune-level health insurance coverage rate (instrumental variable) |
| `ln_INC` | VHLSS 2024 | Log of per capita household income |
| `AGE_HEAD`, `SEX_HEAD`, `HH_SIZE` | Both | Age of household head, gender (`1` = Male), and household size |
| `Health_shock` | TVSEP | Binary indicator (`1` = household experienced an acute health shock during the survey period) |

---

## Replication & Build Instructions

### 1. Running the Stata Workflow
- **Software:** Stata 17.0 or higher.
- **Required Packages:** Install the required community-contributed packages from SSC prior to running the `.do` files:
  ```stata
  ssc install estout, replace
  ssc install coefplot, replace
  ssc install ivreg2, replace
  ssc install ranktest, replace
  ssc install avar, replace
  ssc install weakiv, replace
  ssc install ivhettest, replace
  ssc install reghdfe, replace
  ssc install ftools, replace
=======
>>>>>>> Stashed changes
