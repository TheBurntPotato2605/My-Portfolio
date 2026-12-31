# Trần Anh Sơn

**Applied Machine Learning & Cybersecurity**

Information Assurance at FPT University (coursework and capstone completed; degree conferral pending). I am interested in developing reliable machine-learning systems for security problems, from controlled evaluation to practical deployment and evidence-based analysis.

## Machine learning and research

### [DroidShield — Android malware detection](docs/droidshield-application.md)

A team capstone combining an empirical ML study with a working static APK-screening prototype. My responsibilities included deployment-oriented model evaluation and selection, static feature extraction, Python backend integration and inference testing. The frontend was developed by a teammate.

- Evaluated 24 model configurations for deployment; selected XGBoost with a development-selection AP of 0.9376 (0.002 below the best full-feature configuration), using about 50× less model storage than the two other adequate candidates.
- Selected a 5.18 MiB XGBoost model with 0.842 ms median model-only inference per row on the reference laptop.
- Integrated isolated APK extraction, record validation, threshold-based inference and SHAP explanations.

[Public benchmark code and evaluation](https://github.com/TheBurntPotato2605/static_android_malware_detection_using_permission_and_api_based_features)

[Application implementation-source snapshot](https://github.com/TheBurntPotato2605/DroidShield-Application) — backend, static extraction, worker, inference loader and synthetic component tests; model and runtime artifacts excluded.

### [LAMDA — Fixed-score benchmark audit](https://github.com/TheBurntPotato2605/c1r-lamda-fixed-score-audit)

*Exact Feature-Vector Overlap and Measured Temporal Degradation: A Fixed-Score Audit of the LAMDA Android Malware Benchmark* — first author, manuscript prepared for ICCIES 2027 (not a published paper).

- Studied exact feature-vector overlap and measured temporal degradation across four ML families on a benchmark of 1,008,381 applications.
- Contributed to evaluation methodology, label-conflict analysis, metric interpretation and reproducibility.
- The primary within-era comparison showed only a 0.0007–0.0018 reduction in measured ROC-AUC degradation after excluding training-overlapping feature vectors (four model-specific five-run means). Post-hoc sensitivity analyses reduced full-population degradation by 20–34% when sparse recent years were excluded or down-weighted. All 20 score files matched in reference-environment reproduction; findings are descriptive.


## Security engineering and cloud

| Project | What I worked on |
|---|---|
| [Wazuh SOC lab](https://github.com/TheBurntPotato2605/SOC-Wazuh-Lab) | Endpoint monitoring with Wazuh, Sysmon and PowerShell; documented triage of simulated security alerts. |
| [SOAR/EDR automation lab](https://github.com/TheBurntPotato2605/Project_SOAR-EDR) | LimaCharlie and Tines workflow with alert routing and analyst-approved response. |
| [Blue-team investigations](https://github.com/TheBurntPotato2605/BTLO-Cyberdefender_Writeups) | Practice writeups covering endpoint, network, phishing and threat-intelligence evidence. |
| [AWS First Cloud Journey](https://github.com/TheBurntPotato2605/AWS_FCJ_REPORT/blob/main/content/6-Self-evaluation/_index.md) | Team secure-serverless project involving AWS WAF, CloudFront and Cognito; architecture and cloud-security documentation. |

The security projects are learning labs and the AWS work is a team internship project; they are not claims of professional SOC experience.

## Technical background

- **ML and data:** Python, scikit-learn, XGBoost, LightGBM, data preprocessing, experimental evaluation, SHAP.
- **Engineering:** Python backend integration, Linux/Windows, Git, static feature extraction.
- **Security and cloud:** Wazuh, Sysmon, Wireshark, LimaCharlie, Tines, AWS security fundamentals.

## Education and contact

- FPT University — Information Assurance, 2023–2026 (formal degree conferral pending).
- Vietnamese (native); English (IELTS overall 7.0, 2023).

[GitHub profile](https://github.com/TheBurntPotato2605) · [Email](mailto:trananhson2005th@gmail.com)
