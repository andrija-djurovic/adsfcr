# Applied Data Science for Credit Risk
*A practical knowledge hub for credit risk modeling, statistical methods, and model validation.*

[![IRB](https://img.shields.io/badge/IRB-0F766E)](#)
[![IFRS 9](https://img.shields.io/badge/IFRS9-7C3AED)](#)
[![PD](https://img.shields.io/badge/PD-Modeling-2563EB)](#)
[![LGD](https://img.shields.io/badge/LGD-Modeling-D97706)](#)
[![EAD](https://img.shields.io/badge/EAD-Modeling-0891B2)](#)
[![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](#)

<p align="center">
  <a href="https://andrija-djurovic.github.io/adsfcr/search.html">
    <img src="https://img.shields.io/badge/%F0%9F%94%8E_Search_all_topics-0F766E?style=for-the-badge" alt="Search all topics" height="45">
  </a>
</p>

<p align="center">
<img src="./figures/cover.jpg" alt="cover" width = "70%">
</p>

This repository is dedicated to my books 📕 [𝐀𝐩𝐩𝐥𝐢𝐞𝐝 𝐃𝐚𝐭𝐚 𝐒𝐜𝐢𝐞𝐧𝐜𝐞 𝐟𝐨𝐫 𝐂𝐫𝐞𝐝𝐢𝐭 𝐑𝐢𝐬𝐤: 𝐀 𝐏𝐫𝐚𝐜𝐭𝐢𝐜𝐚𝐥 𝐆𝐮𝐢𝐝𝐞 𝐢𝐧 𝐑 𝐚𝐧𝐝 𝐏𝐲𝐭𝐡𝐨𝐧](https://leanpub.com/adsfcr) and 📕 [𝐏𝐫𝐨𝐛𝐚𝐛𝐢𝐥𝐢𝐭𝐲 𝐨𝐟 𝐃𝐞𝐟𝐚𝐮𝐥𝐭 𝐑𝐚𝐭𝐢𝐧𝐠 𝐌𝐨𝐝𝐞𝐥𝐢𝐧𝐠 𝐰𝐢𝐭𝐡 𝐑: 𝐂𝐨𝐦𝐩𝐫𝐞𝐡𝐞𝐧𝐬𝐢𝐯𝐞 𝐨𝐯𝐞𝐫𝐯𝐢𝐞𝐰 𝐨𝐟 𝐭𝐡𝐞 𝐦𝐨𝐝𝐞𝐥𝐢𝐧𝐠 𝐩𝐫𝐨𝐜𝐞𝐬𝐬𝐞𝐬, 𝐩𝐫𝐢𝐧𝐜𝐢𝐩𝐥𝐞𝐬, 𝐚𝐧𝐝 𝐝𝐞𝐬𝐢𝐠𝐧𝐬](https://leanpub.com/pdrmwr), as well as other topics related to credit risk modeling. It will be regularly updated with GitHub pages, slides, and PDF documents covering various modeling subjects.

The motivation behind writing these books and creating the repository stems from the observed gap between academic literature, industry practices, and the evolving landscape of data science. While there's been a notable increase in literature on credit risk modeling, discrepancies persist.  The evolution of data science has led to significant automation in processes. Still, it has also brought the risk of overreliance on pre-programmed procedures, sometimes leading to the misuse of statistical methods.
Moreover, many practitioners entering credit risk modeling often overlook fundamental principles, hindering their professional development. Hence, the repository aims to serve as a centralized hub for continuous education and consolidating essential concepts.

The repository and books will encompass practical examples utilizing both `R` and `Python`.

The material in this repository is compiled in the Working Notes, accessible through this [link](https://leanpub.com/crmwn). 
As the repository evolves, the 📕 [Working Notes](https://leanpub.com/crmwn) will be updated whenever new content becomes available.

Please follow the citation format provided below to cite this GitHub repository for your references, research, or academic work. 
When citing within your text, use the author's last name along with the publication year, like this: 
```{code}
(Djurovic, 2025). 
```
In your bibliography or reference list, use the following citation style: 
```{code}
Djurovic, Andrija. (2025). Applied Data Science for Credit Risk. 
GitHub. https://github.com/andrija-djurovic/adsfcr (Accessed: yyyy-mm-dd))
```
Or use the following BibTeX entry:
```{code}
@misc{djurovicadsfcr,
 title     = {Applied Data Science for Credit Risk},
 author    = {Andrija Djurovic},
 publisher = {\url{https://github.com/andrija-djurovic/adsfcr}},
 year      = {2025},
 note      = {Accessed: yyyy-mm-dd}
}
```
Please note that each book has its own proposed reference format.

Below are links providing an overview of the repository's main topics, which include summaries from the books and insights gleaned from practical experience. _The views expressed in these publications are the author’s own and do not necessarily reflect those of the employer_.

<b>The Vasicek Distribution (Probability of Default Models)</b>:
- [The Functional Form and Parameters Estimation Methods (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/vasicek_distribution/vasicek_distribution.pdf)
- [Shiny Application for Estimating the Parameters of the Vasicek Distribution](https://andrijadj.shinyapps.io/vasicek_distribution/)
- [Asset Correlation Estimation - Maximum Likelihood: Analytical vs Numerical Optimization Approach (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/vasicek_distribution/imm_vs_mle.pdf)
- [The Logistic Vasicek Distribution (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/vasicek_distribution/logistic_vasicek_distribution.pdf)
- [Asset Correlation Estimation - Maximum Likelihood: Normal vs Logistic Vasicek Distribution (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/vasicek_distribution/rho_normal_vs_logistic_vasicek.pdf)
- [Asset Correlation Estimators and Bias Quantification (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/vasicek_distribution/rho_bias_quantification.pdf)
- [The Vasicek PD Model and Transition Matrices - Optimization of the Systemic Factor Z (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/vasicek_distribution/tr_and_z_factor.pdf)
- [IFRS9 Vasicek Models: From Segment to Rating Grade - Challenges in Point-in-Time Calibration Across Multiple Levels of Granularity (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/vasicek_distribution/ifrs9_segment_to_rg_pit.pdf)

<b>Loss Given Default</b>:
- [Loss Given Default as a Function of the Default Rate (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/lgd/lgd_as_a_function_of_dr.pdf)
- [The Vasicek LGD Model - The Functional Form and Parameters Estimation Method (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/lgd/vasicek_lgd.pdf)
- [The Vasicek LGD Model - Simulating the Distribution of the Parameters (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/lgd/vasicek_lgd_params_dist.pdf)
- [The Vasicek LGD Model - The Bias Quantification of the Sensitivity Parameter (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/lgd/vasicek_lgd_q_bias_quant.pdf)
- [Enhancing IRB LGD Modeling with Survival Analysis - A Framework for Extrapolating Incomplete Recoveries (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/lgd/lgd_survival.pdf)
- [Component-Based IRB LGD Models - Evaluating Calibration of Probability of Cure Models (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/lgd/PoC_calibration.pdf)
- [LGD Downturn Estimation - Regulatory Requirements, Methods, and Chal lenges (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/lgd/lgd_dt_estimation.pdf)
-  [Shiny Application for Downturn Period Identification in LGD Estimation](https://andrija-djurovic.github.io/adsfcr/lgd/dtpi_app/)

<b>Low Default Portfolios</b>:
- [Likelihood Approaches to Low Default Portfolios - Andrija Djurovic's Adjustment of Alan Forrest's Method to the Multi-Year Period Design: PD Domain Search Approach (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_adj_af_adjustment.pdf)
    - [R code (functions)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_adj_af_multi_year.R)
    - [Python code (functions)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_adj_af_multi_year.py)
- [Likelihood Approaches to Low Default Portfolios - Andrija Djurovic's Adjustment of Alan Forrest's Method to the Multi-Year Period Design: PD Optimization Approach (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_adj_af_adjustment_opt.pdf)
    - [R code (functions)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_adj_af_adjustment_multi_year_opt.R)
    - [Python code (functions)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_adj_af_adjustment_multi_year_opt.py)
- [Estimating Probabilities of Default for Low Default Portfolios - Pluto-Tasche Approach (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/pt.pdf)
    - [R code (functions)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/pt.R)
    - [Python code (functions)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/pt.py)
- [Conservative Estimation of Default Probabilities - Benjamin-Cathcart-Ryan Approach (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/bcr.pdf)
    - [Simulation dataset](https://andrija-djurovic.github.io/adsfcr/ldp/BCR_TABLES.xlsx)
    - [R code (data & functions)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/bcr.R)
    - [Python code (data & functions)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/bcr.py)
- [Benchmarking Low Default Portfolios to Third Party Ratings - Distance-Based Tendency Testing (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_benchmarking_tendency.pdf)
- [Benchmarking Low Default Portfolios to Third Party Ratings - Distance-Based Deviation Testing (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_benchmarking_deviation.pdf)
- [Assessing Ranking Ability in Low Default Portfolio Models - A Tendency-Based Metric Framework (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/ldp/ldp_dp.pdf)

<b>Measuring Concentration Risk</b>:
- [Measuring Concentration Risk - A Partial Portfolio Approach (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/concentration_risk/cr.pdf)
    - [Simulation dataset](https://raw.githubusercontent.com/andrija-djurovic/adsfcr/main/concentration_risk/db.csv)
- [On Testing the Concentration in the Rating Grades - The Initial and Periodic PD Model Validation (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/hi_cv_testing.pdf)
  
<b>Model Risk Management</b>:
- [Model Shift and Model Risk Management (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/ms_mrm.pdf)
- [The Instability of WoE Encoding in PD Modeling (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/pd_and_woe_encoding_instability.pdf)
- [The Instability of Mean Target Encoding in LGD and EAD Modeling (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/ols_and_mte_instability.pdf)
- [Discriminatory Power Shortfalls in IRB Credit Risk Models - Risk-Weighted Assets Impact Analysis (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/dp_shortfall_and_rwa_impact_analysis.pdf)
- [The Economic Value of Credit Rating Systems - Quantifying the Benefits of Improving an Internal Credit Rating System (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/evrs.pdf)
- [Heterogeneity Testing in IRB Credit Risk Models - Regulatory Requirements, Methods, Challenges, and Considerations (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/heterogeneity.pdf)
- [Enhancement of Heterogeneity Testing for IRB Models - Statistical Power Analysis (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/heterogeneity_and_power_analysis.pdf)
- [Enhancement of Heterogeneity Testing for IRB Models - Analysis of the Disruption of Monotonicity in the Rating Scale (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/heterogeneity_and_monotonicity.pdf)
- [Heterogeneity and Homogeneity Testing in IRB LGD/EAD Models - Is the Mann–Whitney U Test Compliant with Regulatory Requirements? (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/welch_t_vs_mw_test.pdf)
- [Heterogeneity Testing in IRB Models - When the P-Value > 50% is Informative (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/heterogeneity_and_p_value.pdf)
- [Heterogeneity Shortfalls in IRB Credit Risk Models - Risk-Weighted Assets Impact Analysis (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/heterogeneity_shortfall_and_rwa_impact_analysis.pdf)
- [Heterogeneity Shortfalls in IRB Credit Risk Models - Portfolio Returns Impact Analysis (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/heterogeneity_shortfall_and_portfolio_returns.pdf)
- [Rethinking Representativeness Analysis in IRB Modeling - Classifier Two-Sample Test (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/representativeness_c2st.pdf)
- [Somers’ D for Discriminatory Power in LGD and EAD Models - D<sub>yx</sub> or D<sub>xy</sub>? (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/lgd_ccf_dp_somersd_dxy_dyx.pdf)
- [Somers’ D in LGD and EAD Modeling - Impact of Input Binning on Discriminatory Power (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/lgd_ead_dp_somersd_and_binning.pdf)
- [Somers’ D in LGD and EAD Modeling - Impact of Conservatism on Discriminatory Power (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/lgd_ead_somersd_and_conservatism.pdf)
- [ECB Instructions for Reporting the Validation Results of Internal Models - Methodological Reflections and Opportunities for Further Enhancement (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/ecb_irb_instructions_for_reporting_the_validation_results.pdf)
- [Probability of Default Modeling - Effects of Serial Correlation in Observed Default Rates (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/mrm/pd_models_and_correlated_odrs.pdf)
  
<b>Model Development and Validation</b>:
- [Common Inconsistencies in Probability of Default Modeling (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/pd_modeling_inconsistencies.pdf)
 - [WoE Regression for PD Modeling - Intercept Estimation Uncertainty (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/woe_reg_intercept.pdf)
 - [OLS Regression in IRB Credit Risk Modeling - From Binary to Continuous: A WoE-Equivalent Encoding Method (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/cont_target_woe_equivalent.pdf)
- [IRB PD Periodic Model Validation - Quantitative Testing Procedures (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/periodic_pd_vld.pdf)
- [IRB Model Validation - Technical Aspects of Automated Reports (pdf,`R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/vld_report_example.pdf)
- [Validation of Credit Risk Models - Does the P-value Provides Sufficient Insight? (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/vld_and_p_value.pdf)
- [Validation of Credit Risk Models - On Favorable P-values in Statistical Tests (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/favorable_p_value.pdf)
- [Margin of Conservatism Type C in PD Modeling - Central Tendency Uncertainty in the Presence of Autocorrelation (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/moc_type_c_ct_autocorrelation.pdf)
- [Time Series Analysis in Credit Risk Modeling - OLS vs Yule-Walker Estimator for Autoregressive Coefficients (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/aet.pdf)
- [Hypothesis Testing in Credit Risk - A Visual Approach for Deeper Understanding (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/visual_support_for_ht.pdf)
- [The Model-Based Heterogeneity Testing (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/model_based_heterogeneity_testing.pdf)
- [Risk-Weighted Assets as a Function of Probability of Default (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/rwa_pd.pdf)
- [Statistical Approach to Third Party Ratings Treatment - Modeling Third Party Ratings Adjustment (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/third_party_rating_treatment.pdf)
- [Principal Component Analysis for IFRS9 Forward-Looking Modeling (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/pca.pdf)
- [IFRS9 Forward-Looking Modeling - Supervised Macroeconomic Index (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/fli_smi.pdf)
- [Supervised Macroeconomic Index for IFRS9 Forward-Looking Modeling - The `R` Package `smi` (pdf, manual, `R` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/smi_r/smi_r_manual.pdf)
- [Supervised Macroeconomic Index for IFRS9 Forward-Looking Modeling - The `Python` Package `smi` (pdf, manual, `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/smi_py/smi_py_manual.pdf)
- [IFRS9 Forward-Looking Modeling and Stationarity Testing - How Reliable Is the Augmented Dickey-Fuller Test? (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/adf_power.pdf)
- [IFRS9 Forward-Looking Modeling - OLS Regression and Predictor Importance (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/ols_predictor_importance.pdf)
- [IFRS9 Forward-Looking Modeling - Do We Use OLS Regression Efficiently? (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/fli_ols.pdf)
- [IFRS9 Forward-Looking Modeling - Dynamic Regression Models and Estimation Uncertainty (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/fli_dynamic_regression_models.pdf)
- [IFRS9 Forward-Looking Modeling - Recursive Regressions in Practice (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/fli_recursive_reg.pdf)
- [Bootstrap Hypothesis Tests (html, GitHub page)](https://andrija-djurovic.github.io/adsfcr/model_dev_and_vld/bootstrap_ht.html)
- [Bootstrap Hypothesis Tests (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/bootstrap_ht.pdf)
- [Statistical Binning of Numeric Risk Factors - PD Modeling (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/nrf_binning.pdf)
- [Statistical Binning of Categorical Risk Factors - PD Modeling (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/cat_rf_bin.pdf)
- [Statistical Binning and Model Validation - How the Choice of Binning Algorithm Influences Model Validation (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/binning_and_validation.pdf)
- [Hosmer-Lemeshow VS Z-score Test on Portfolio Level (html, GitHub slides)](https://andrija-djurovic.github.io/adsfcr/model_dev_and_vld/hl_vs_zscore.html#/)
- [Hosmer-Lemeshow VS Z-score Test on Portfolio Level (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/hl_vs_zscore.pdf)
- [Power Play: Probability of Default Predictive Ability Testing (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/statistical_power_of_pd_pp_tests.pdf)
- [Nested Dummy Encoding (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/nested_dummy_encoding.pdf)
- [Marginal Information Value (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/marginal_information_value.pdf)
- [Scorecard Scaling (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/scorecard_scaling.pdf)
- [Level Importance of Risk Factors in PD Modeling - WoE Regression and Scorecard Scaling (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/woe_level_importance.pdf)
- [Risk Factor Engineering in PD Models - Tree-Based Interactions (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/model_dev_and_vld/rf_engineering_in_pd_models_tb_interactions.pdf)

<b>Risk Quantification and Backtesting</b>:
- [Calibration of Discrete PD Rating Scale - From Segment Default Averages to Grade-Level Estimates (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/pd_drs_calibration.pdf)
- [Calibration of Discrete PD Rating Scale - The Scaled Likelihood Ratio Approach (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/pd_drs_calibration_lr_approach.pdf)
- [A Model-Based Approach to Discrete PD Rating Scale Calibration - Logistic Regression Intercept Optimization (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/model_based_pd_calibration_intercept.pdf)
- [Quantification of MoC Type C in PD Models - Statistical Challenges in Reconciling Regulatory Requirements (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/pd_moc_c_egim_para_327.pdf)
- [Quantification of MoC Type C in PD Models - On the Aggregate Effect of Regulatory Requirements on Conservatism Levels (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/pd_moc_c_egim_impact.pdf)
- [PD MoC Type C Quantification - The `R` Package `pd.moc.c` (pdf, manual, `R` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/pd_moc/r/pd_moc_c_r_manual.pdf)
- [PD MoC Type C Quantification - The `Python` Package `pd_moc_c` (pdf, manual, `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/pd_moc/py/pd_moc_c_py_manual.pdf)
- [Backtesting PD Models - What is the Statistical Hypothesis Behind Z-Score, Exact Binomial and Jeffreys Tests? (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/pd_backtesting_hypotheses.pdf)
- [Backtesting PD Models - Frequentist Coverage of the Jeffreys Test (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/jeffreys_test_frequentist_coverage.pdf)
- [Backtesting PD Models - The Two-Sided Exact Binomial Test (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/2_sided_exact_binomial_test.pdf)
- [The Binomial Tests for PD Model Validation - The Independent and Correlated Binomial Distributions (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/independent_correlated_binomial_test.pdf)
- [Backtesting PD Models - On the Reliability of the Multi-Period Normal Test (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/nt_type_I_error.pdf)
- [Backtesting PD Models - The Multi-Period Average Testing (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/multi_period_average_pd_backtesting.pdf)
- [Backtesting PD Models - On the Statistical Validity of Multi-Period Average Backtesting Methods (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/multi_period_average_pd_backtesting_p_value_dist.pdf)
- [Multi-Period Average Backtesting PD Models - Sensitivity of the Z-Score Test to Serial Correlation in Default Rates (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/multi_period_average_pd_backtesting_sensitivity_to_serial_correlation.pdf)
- [Backtesting PD Models - The Multi-Period Average Testing in the Presence of Serial Correlation in Observed Default Rates (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/multi_period_average_pd_backtesting_and_correlated_odrs.pdf)
- [Backtesting PD Models - From Homogeneous Grades to Heterogeneous Portfolios (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/from_homogeneous_grades_to_heterogeneous_portfolios.pdf)
- [Backtesting PD Models - Adjusting the Z-Score Test for Portfolio Heterogeneity (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/pd_backtesting_portfolio_adjusted_z_score_test.pdf)
- [Backtesting PD Models - Likelihood Approach to Multi-Period Testing (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/likelihood_approach_to_pd_backtesting.pdf)
- [Equivalence Testing in Credit Risk Models - Two One-Sided Tests (TOST) (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/equivalence_testing_in_credit_risk.pdf)
- [LGD Backtesting under Discrete Rating Scales - Revisiting the Statistical Assumptions of Standard ECB Validation Procedures (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/risk_quantification/ecb_instructions_lgd_ccf_backtesting.pdf)

<b>Business-Guided Regression Designs</b>:
- Blockwise (modular) Model Designs:
    - [Staged Blocks (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/bgrd/staged_blocks.pdf)
    - [Embedded Blocks (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/bgrd/embedded_blocks.pdf)
    - [Ensemble Blocks (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/bgrd/ensemble_blocks.pdf)
- Constrained Threshold Logistic Regression:
    - [Statistical Approach to Third Party Ratings Treatment (pdf, presentation, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/bgrd/constrained_threshold_lr.pdf)

<b>OLS Regression</b>:
- [Encoding Categorical Risk Factors in IRB LGD and EAD Models - A Comparison of Ordinal, One-Hot and Nested Dummy Approaches in Linear Regression (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/ols/ols_and_rf_encoding.pdf)
- [Encoding Categorical Risk Factors in IRB LGD and EAD Models - A Comparison of the Target-Based Encoding Methods (pdf, presentation)](https://github.com/andrija-djurovic/adsfcr/blob/main/ols/ols_and_rf_target_based_encoding.pdf)
- [Consequences of Violating the Normality Assumption for OLS Regression (pdf, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/ols/normality.pdf)
- [Consequences of Heteroscedasticity for OLS Regression  (pdf, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/ols/heteroscedasticity.pdf)
- [Consequences of Multicollinearity for OLS Regression  (pdf, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/ols/multicollinearity.pdf)
- [Consequences of Autocorrelation for OLS Regression  (pdf, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/ols/autocorrelation.pdf)

<b>Effective Interest Rate</b>:
- [Effective Interest Rate (html, `R` & `Python` code)](https://andrija-djurovic.github.io/adsfcr/effective_interest_rate/eir.html)
- [Effective Interest Rate (pdf, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/effective_interest_rate/eir.pdf)

<b>Loan Repayment Plan</b>:
- [Loan Repayment Plan (html, `R` & `Python` code)](https://andrija-djurovic.github.io/adsfcr/loan_repayment_plan/lrp.html)
- [Loan Repayment Plan (pdf, `R` & `Python` code)](https://github.com/andrija-djurovic/adsfcr/blob/main/loan_repayment_plan/lrp.pdf)
