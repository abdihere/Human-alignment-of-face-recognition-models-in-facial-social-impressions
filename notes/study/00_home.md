# Human alignment of face-recognition models and facial social impressions

**Status:** Ongoing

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

1. Background and rationale
2. Research questions and hypotheses
3. Faces and human ratings
4. Models
5. Analysis plan
6. Sensitivity and validation
7. Contingencies, existing data and deviations
8. Reproducibility
9. Glossary
10. Analyses added after registration

## Links

- [Registration on OSF Registries](https://osf.io/evgjc)
- [Code repository](https://github.com/abdihere/Human-alignment-of-face-recognition-models-in-facial-social-impressions)
