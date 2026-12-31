# DroidShield — From machine learning to an application

**2026 team capstone, FPT University · Android static analysis · Research prototype**

DroidShield was developed to demonstrate how an Android-malware classifier can be integrated into an APK-screening workflow. A useful prototype must address model quality, static feature coverage, serving resources, input validation, system isolation and interpretability together.

## Personal contribution

I worked on the deployment-oriented ML experiments and candidate evaluation, model and threshold selection, static APK feature extraction, Python backend/API integration, and inference and integration testing. A teammate was responsible for the frontend implementation. The broader benchmark results are team research outcomes.

## Application architecture

![Conceptual application architecture](../assets/droidshield-architecture.svg)

1. The browser submits one APK to the application API.
2. An isolated Ubuntu worker reads manifest and code-derived static features without running the APK.
3. A 4,561-feature record distinguishes present, absent and unknown states. The backend checks valid extraction, record integrity and required-feature coverage before inference.
4. A selected XGBoost model computes a raw decision margin. Classification uses a frozen threshold; a display score is informational.
5. The interface shows the recorded decision and, asynchronously, a TreeSHAP model explanation and static evidence summaries.
6. Invalid or incomplete inputs can terminate without a verdict. The research dashboard displays a separate set of archived benchmark results.

This diagram is a simplified component view, not an instruction for exposing the application to the public internet.

## Engineering evaluation

The deployment model was selected separately from the original scientific benchmark using a later development split. The team evaluated 24 model configurations for deployment and applied both predictive-quality and serving-resource criteria. Not all configurations were initially extractor-compatible. The selected full-feature XGBoost model was small and fast in the recorded reference environment.

| Measure | Recorded result | Interpretation |
|---|---:|---|
| Model artifact size | 5.18 MiB | Serving model files |
| Median model-only inference | 0.842 ms/row | Single laptop, four threads; excludes static extraction, API and network/UI latency |
| Median TreeSHAP explanation | 19.5 ms | Model explanation measurement on the reference laptop |
| Integration harness | 24 observed passes, 0 observed failures, 2 unobserved | Engineering checks only |
| Five valid synthetic APKs | 3.3–4.5 s | Recorded end-to-end processing including extraction and polling |
| Development-selection average precision | 0.9376 | 2023 selection vectors; not an independent held-out test |

The selected model was chosen in post-hoc engineering work. There is no independent held-out or labeled real-APK evaluation of this deployed model, and extractor parity with the original LAMDA feature-generation process is not established. The historical stack’s later-year evaluation is a separate result, not the deployed model’s performance.

## Model selection trade-off

Three full-feature configurations met the development quality screens. The selected XGBoost model was the non-dominated adequate candidate on the serving-resource dimensions, not the maximum-AP model.

| Full-feature model | 2023 selection AP | Serialized model files (MiB) | Median model-only latency (ms) | Peak inference memory (GiB) |
|---|---:|---:|---:|---:|
| **XGBoost (selected)** | **0.9376** | **5.18** | **0.84** | **0.30** |
| Random Forest | 0.9396 | 259.92 | 22.73 | 0.94 |
| Stacking | 0.9394 | 265.13 | 25.68 | 0.95 |

Source: team capstone report, Appendix D, Table D.3. XGBoost was within 0.002 AP of the best full-feature configuration and about 50× smaller than both other adequate configurations. All values are development/engineering evidence under the recorded protocol, not independent real-APK performance.

## Release status

The prototype was demonstrated in a local research environment. The underlying APKs, per-sample records, model artifacts, screenshots, backend credentials, private source archive and datasets are not distributed here. This is a documented case study, not a live upload service.

[Application implementation-source snapshot](https://github.com/TheBurntPotato2605/DroidShield-Application) contains selected backend, extractor, inference and worker source for inspection plus synthetic component checks. It is not the complete private deployment package; no model or dataset is distributed.

## Scientific benchmark

The separate team benchmark used 296,807 fitting records and assessed permission, API, combined and full static representations with chronological development and evaluation cohorts. Adding APIs to permissions increased mean average precision by 0.159 across five model families on the primary 2018 cohort.

The [public reproducibility repository](https://github.com/TheBurntPotato2605/static_android_malware_detection_using_permission_and_api_based_features) contains aggregate benchmark results and reconstruction code. Its results-only reproduction regenerates archived tables and figures; the reconstructed full workflow was tested with synthetic data, not re-run on the real data. It does not establish end-to-end application reproducibility.

## Scope and limitations

- Static APK inspection only; no execution of uploaded apps.
- A benign verdict does not guarantee an app is safe.
- SHAP describes model arithmetic and reliance on features, not actual Android behavior.
- Engineering integration and synthetic-fixture observations do not constitute malware-detection accuracy on real APK collections.
- The complete application deployment package remains private; the linked implementation-source snapshot excludes model, data, runtime resources and frontend code.

[Back to portfolio](../README.md) · [Scientific benchmark repository](https://github.com/TheBurntPotato2605/static_android_malware_detection_using_permission_and_api_based_features)
