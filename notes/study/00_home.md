# Human alignment of face recognition models in facial social impressions

**Status (December 2026):** registered analysis complete; follow-up study in preparation.

## The study

Face-recognition models represent a face as a vector of numbers. Their _alignment_ is how closely their judgments of face similarity agree with those of people. This thesis tests whether more aligned models give more **specific** predictions of social impressions of faces (trustworthy, kind, attractive, …). The measure is **excess leakage**: how much a model's prediction of one trait tracks other traits, beyond the entanglement present in people's own ratings.

## Research questions

|         | Question                                                                                                                                                       | Role                       |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| **H1**  | Across 16 models, is higher alignment associated with lower excess leakage, controlling for recognition accuracy (d′, d′²) and mean trait-prediction accuracy? | the only confirmatory test |
| **H1b** | Does Hojjati et al.'s alignment transformation, trained without the evaluation faces, lower excess leakage on 544 unseen faces?                              | secondary                  |
| **Q2**  | Does the structure of predicted impressions become richer than prediction noise alone would produce as alignment rises?                                        | exploratory                |
| **Q3**  | Do predictions show larger demographic gaps than people's ratings (gender, White vs non-White, their combination, age), and does this change with alignment?   | exploratory                |
| **Q4**  | Does measured memorability relate to alignment differently from the social traits?                                                                             | exploratory                |

## Data and models

- **Data:** 2,222 rated faces from Bainbridge et al. (2013); similarity trials and model embeddings from Hojjati et al. (2026); the Chicago Face Database as an external check.
- **Models:** 16 face-recognition models in 12 families: the 14 recognition models in the Hojjati et al. release and two openly available networks (w600k_r50, IRV1-casia).
- **Sharing:** images, raw ratings and CFD rows are available from their owners and are not redistributed.

## Pages

1. [Background and rationale](phase1/01_background.md)
2. [Research questions and hypotheses](phase1/02_questions_and_hypotheses.md)
3. [Faces and human ratings](phase1/03_faces_and_ratings.md)
4. [Models](phase1/04_models.md)
5. [Analysis plan](phase1/05_analysis_plan.md)
6. [Sensitivity and validation](phase1/06_sensitivity_and_validation.md)
7. [Contingencies, existing data and deviations](phase1/07_contingencies_and_deviations.md)
8. [Reproducibility](phase1/08_reproducibility.md)
9. [Glossary](phase1/09_glossary.md)
10. [Analyses added after registration](phase1/10_added_analyses.md)

## Links

- [Registration on OSF Registries](https://osf.io/evgjc)
- [Code repository](https://github.com/abdihere/Human-alignment-of-face-recognition-models-in-facial-social-impressions)
