# Human alignment of face recognition models in facial social impressions

Master's thesis project. Code, derived data and preregistration materials.

**Preregistration:** OSF Registries, [osf.io/evgjc](https://osf.io/evgjc), DOI [10.17605/OSF.IO/EVGJC](https://doi.org/10.17605/OSF.IO/EVGJC)

## The question

Social perception research often measures face impressions (trustworthiness, kindness, attractiveness, …) by mapping the embeddings of a face-recognition network onto human ratings. The network is usually chosen for its recognition accuracy. Hojjati et al. (2026) showed that recognition accuracy and agreement with human face perception (_alignment_) are distinct properties: beyond a certain level of performance, they trade off.

This project asks whether alignment, rather than accuracy, determines how _specific_ such trait measures are. The outcome is **excess leakage**: how much a model's prediction of one trait also tracks other traits, beyond the entanglement already present in people's own ratings.

|         | Question                                                                                                                                        | Status       |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| **H1**  | Across 16 models, is higher alignment associated with lower excess leakage, controlling for recognition accuracy and trait-prediction accuracy? | confirmatory |
| **H1b** | Does Hojjati et al.'s alignment transformation lower excess leakage on 544 faces it was not trained on?                                         | secondary    |
| **Q2**  | Does the structure of predicted impressions become richer as alignment rises?                                                                   | exploratory  |
| **Q3**  | Are predictions more demographically uneven than people's ratings, and does this change with alignment?                                         | exploratory  |
| **Q4**  | Does alignment matter differently for memorability than for social traits?                                                                      | exploratory  |

The full rationale, design and decision rules are in the preregistration pages below. Pages 1–9 are kept as registered, so the paths they mention are those at the tag `prereg-freeze`.

## Results

The confirmatory analysis was run once, on 27 November 2026, the day after registration (tag `real-run`). The analyses added afterwards are described on page 10 and are reported separately.

|                    | Result |
| ------------------ | ------ |
| **H1**             | Supported. Across the 16 models, one standard deviation of alignment corresponds to lower excess leakage, b = −0.0104 (wild cluster bootstrap-t, p = 0.003); every leave-one-family-out slope and the hold-out slope are negative. Excess leakage is below zero in all 16 models (−0.073 to −0.013), so a lower value lies further below the level that human ratings imply. Only differences between models are interpreted. |
| **H1b**            | Not supported. Hojjati et al.'s transformation raises alignment on unseen trials in all 16 models (0.190 → 0.293) but does not lower excess leakage on the hold-out faces (mean ΔL = −0.0027, 95% CI [−0.0068, 0.0038], Wilcoxon p = 0.93). |
| **Q2**             | The richness of the predicted structure beyond noise is associated with alignment by ρ = +0.52, 95% CI [−0.08, 0.96]. |
| **Q3**             | Excess demographic disparity rises with alignment, ρ = +0.72, 95% CI [0.12, 0.99], opposite to the expected direction. |
| **Q4**             | Memorability is not distinct: its association with alignment (ρ = +0.82) lies above the 25th percentile of the 14 traits (0.53). The classification depends on the target: with the false-alarm rate, a registered sensitivity target, the association is +0.44 and memorability is distinct. |
| **Methods checks** | Unregistered. The three conditions of H1 are also met with a wider penalty grid (b = −0.0067, p = 0.0246), although the slope is close to zero without the Dlib family (−0.0010); with log(embedding size) as a covariate (b = −0.0096, p = 0.002) and with every embedding reduced to 128 dimensions (b = −0.0104, p = 0.003). The transformation trained without PCA raises alignment (0.190 → 0.314) and leaves excess leakage unchanged (ΔL = −0.0006, p = 0.84). |

Figures and tables: notebook 04 (registered results) and `results/analysis/real/`.

## Preregistration pages

0. [Home](notes/study/00_home.md)
1. [Background and rationale](notes/study/phase1/01_background.md)
2. [Research questions and hypotheses](notes/study/phase1/02_questions_and_hypotheses.md)
3. [Faces and human ratings](notes/study/phase1/03_faces_and_ratings.md)
4. [Models](notes/study/phase1/04_models.md)
5. [Analysis plan](notes/study/phase1/05_analysis_plan.md)
6. [Sensitivity and validation](notes/study/phase1/06_sensitivity_and_validation.md)
7. [Contingencies, existing data and deviations](notes/study/phase1/07_contingencies_and_deviations.md)
8. [Reproducibility](notes/study/phase1/08_reproducibility.md)
9. [Glossary](notes/study/phase1/09_glossary.md)
10. [Analyses added after registration](notes/study/phase1/10_added_analyses.md)

## Data and models

- **Faces and ratings:** the 2,222 rated faces of the 10k US Adult Faces Database (Bainbridge, Isola & Oliva, 2013).
- **Similarity judgments and embeddings:** Hojjati et al. (2026), [Zenodo, version 2](https://doi.org/10.5281/zenodo.21867002).
- **External check and recognition test:** Chicago Face Database 3.0.1 (Ma, Correll & Wittenbrink, 2015).
- **Models:** 16 face-recognition models in 12 families. Fourteen come from the Hojjati et al. release; two (ResNet-50 WebFace600K, Inception-ResNet-v1 CASIA-WebFace) were extracted for this project.

No images, model weights or source data files are redistributed here. Per-face values derived from the rating data (`results/data/trait_scores_20.csv`, `results/data/cfd_faces.csv`) are written by notebook 01 and are not tracked. The repository contains checksum lists ([`datasets/MANIFEST.sha256`](datasets/MANIFEST.sha256), [`models/MANIFEST.sha256`](models/MANIFEST.sha256)) so that anyone who obtains the files from their owners can verify they are identical.

## Repository layout

| Path                                  | Contents                                                                                                             |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `notebooks/01_data_and_release.ipynb` | data checks, face sets, ratings and reliability, demographics, alignment and recognition accuracy of the core models |
| `notebooks/02_extension_models.ipynb` | extraction of the two extension models, pipeline check, copy check                                                   |
| `notebooks/02b_h1_power.ipynb`        | power of the H1 test with the real model-level predictors                                                            |
| `notebooks/03_analysis.ipynb`         | the full analysis; synthetic mode before registration, real mode after                                               |
| `notebooks/04_results.ipynb`          | figures and tables of the registered results (no new tests)                                                          |
| `notebooks/05_prediction_accuracy.ipynb` | prediction accuracy of the trait read-outs (unregistered, descriptive)                                               |
| `notebooks/06_keles_and_checks.ipynb` | Keles et al.'s cross-prediction and checks B1–B4 (unregistered, exploratory)                                         |
| `notebooks/07_methods_checks.ipynb`   | methods checks: penalty grid, effective degrees of freedom, equal dimensions, per-trait accuracy and leakage, transformation without PCA (unregistered) |
| `notebooks/08_alignment_changes.ipynb` | follow-up study, preparation: a low-rank projection and a non-linear adapter that raise alignment, tested on similarity and recognition data only; no outcomes (unregistered) |
| `results/data/`                       | outputs of notebook 01                                                                                               |
| `results/models/m2/`                  | outputs of notebooks 02 and 02b                                                                                      |
| `results/analysis/synthetic/`         | synthetic run of notebook 03                                                                                         |
| `results/analysis/real/`              | real run of notebook 03 (after registration)                                                                         |
| `results/followup/`                   | outputs of notebook 08                                                                                               |
| `notes/study/`                        | study pages: `00_home.md` and `phase1/` (the registered pages and page 10)                                            |
| `notes/osf/figures/`                  | figures of the registered pages, kept at the address those pages load them from                                      |
| `REFERENCES.md`, `references.bib`     | all cited methods, papers, models and datasets, with DOIs                                                            |
| `LICENSE`, `CITATION.cff`             | licence of the code, and how to cite the repository                                                                  |
| `environment/`                        | exact package versions                                                                                               |
| `datasets/`, `models/`                | checksum lists only                                                                                                  |

## Reproducing

1. Obtain the three datasets from their owners and place them as listed in `datasets/MANIFEST.sha256`; verify with
    ```
    sha256sum -c datasets/MANIFEST.sha256
    ```
    `FREEZE.sha256` lists the files frozen for the registration; check it at the tag `prereg-freeze`.
2. For notebook 02 only, download the model weights and verify them against `models/MANIFEST.sha256`.
3. Create a Python 3.11 environment:
    ```
    pip install -r environment/requirements-models.lock.txt
    ```
4. Run the notebooks in order. Notebook 03 is set to the real mode of the registered run; its synthetic mode reruns the simulation made before registration.

## References

The full reference list for the methods, models and datasets, with DOIs, is in [`REFERENCES.md`](REFERENCES.md) (BibTeX: [`references.bib`](references.bib)). The data sources:

Bainbridge, W. A., Isola, P., & Oliva, A. (2013). The intrinsic memorability of face photographs. _Journal of Experimental Psychology: General, 142_(4), 1323–1334. https://doi.org/10.1037/a0033872

Hojjati, S., Keshvari Ghadikolai, D., Shakeripour, A., Bahmani, Z., Shibata, K., Lau, H., & Moharramipour, A. (2026). _Trade-off between performance and human-like perception in face recognition models_ [Preprint]. PsyArXiv. https://doi.org/10.31234/osf.io/bz3f9_v4

Ma, D. S., Correll, J., & Wittenbrink, B. (2015). The Chicago face database: A free stimulus set of faces and norming data. _Behavior Research Methods, 47_(4), 1122–1135. https://doi.org/10.3758/s13428-014-0532-5

## License

The code (notebooks and scripts) is released under the MIT License ([`LICENSE`](LICENSE)). Text, figures and result files (`notes/`, `results/`, `REFERENCES.md`) are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), the licence of the OSF registration. The datasets, the model weights and Hojjati et al.'s data and code release are not part of this repository and remain under their own terms; `datasets/MANIFEST.sha256` and `models/MANIFEST.sha256` identify the files used.
