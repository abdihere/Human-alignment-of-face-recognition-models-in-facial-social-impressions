# Human alignment of face recognition models in facial social impressions

[**Muhammad Abdi**](https://www.linkedin.com/in/abdihere/)<sup>1</sup>, **Sobhan Hojjati**<sup>2</sup>, **Zahra Bahmani Dehkordi**<sup>1</sup>

<sup>1</sup>Tarbiat Modares University · <sup>2</sup>Allameh Tabataba'i University (Tehran, Iran)

Master's thesis project: code, derived results and preregistration.

**Preregistration:** OSF Registries, [osf.io/evgjc](https://osf.io/evgjc), DOI [10.17605/OSF.IO/EVGJC](https://doi.org/10.17605/OSF.IO/EVGJC)

## The study

Face-recognition models are often used to measure social impressions, by mapping their embeddings onto human ratings of trustworthiness, kindness or attractiveness. The model is usually chosen for its recognition accuracy. Hojjati et al. (2026) showed that accuracy and agreement with human face perception (_alignment_) are distinct properties and that, beyond a certain level of performance, they trade off.

This study tests whether more aligned models give more _specific_ trait measures. The outcome is **excess leakage**: how much a model's prediction of one trait also tracks other traits, beyond the entanglement present in people's own ratings. Across 16 models, higher alignment goes with lower excess leakage at equal recognition accuracy (H1). A linear transformation that raises alignment leaves excess leakage unchanged (H1b).

![From a face photograph to predicted trait scores](notes/osf/figures/01_lens_pipeline.png)

|         | Question                                                                                                                                        | Status       |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| **H1**  | Across 16 models, is higher alignment associated with lower excess leakage, controlling for recognition accuracy and trait-prediction accuracy? | confirmatory |
| **H1b** | Does Hojjati et al.'s alignment transformation lower excess leakage on 544 faces it was not trained on?                                         | secondary    |
| **Q2**  | Does the structure of predicted impressions become richer as alignment rises?                                                                   | exploratory  |
| **Q3**  | Are predictions more demographically uneven than people's ratings, and does this change with alignment?                                         | exploratory  |
| **Q4**  | Does alignment matter differently for memorability than for social traits?                                                                      | exploratory  |

The rationale, design and decision rules are in the study pages below. Pages 1–9 are the registered text, and the paths in them refer to the tag `prereg-freeze`. The [record of the registered commit](notes/study/registration/README.md) links the commit cited on page 8 to that tag.

## Results

The registered analysis was run once, on 27 November 2026, the day after registration (tag `real-run`).

| Question | Result |
| -------- | ------ |
| **H1**   | **Supported.** One standard deviation of alignment corresponds to a change in excess leakage of b = −0.0104 (wild cluster bootstrap-t, p = 0.003). All 12 leave-one-family-out slopes and the slope on the hold-out faces are negative. |
| **H1b**  | **Not supported.** Hojjati et al.'s transformation raises alignment on unseen trials in all 16 models (0.190 → 0.293), and excess leakage on the hold-out faces does not change (mean ΔL = −0.0027, 95% CI [−0.0068, 0.0038], Wilcoxon p = 0.93). |
| **Q2**   | The richness of the predicted structure beyond noise correlates with alignment at ρ = +0.52; the 95% interval includes zero [−0.08, 0.96]. |
| **Q3**   | Excess demographic disparity rises with alignment, ρ = +0.72, 95% CI [0.12, 0.99], opposite to the expected direction. |
| **Q4**   | Memorability is not distinct from the social traits: its association with alignment is ρ = +0.82, above the 25th percentile of the 14 traits (0.53). With the false-alarm rate, a registered sensitivity target, the association is +0.44 and memorability is distinct. |

![Excess leakage against alignment, before and after adjustment for accuracy](results/analysis/real/figures_04/F2_h1_unadjusted_and_partial.png)

**Methods checks (unregistered).** H1 meets its three conditions with a wider penalty grid (b = −0.0067, p = 0.0246), with log(embedding size) as a covariate (b = −0.0096, p = 0.002) and with every embedding reduced to 128 dimensions (b = −0.0104, p = 0.003). The transformation trained without PCA raises alignment (0.190 → 0.314) and leaves excess leakage unchanged (ΔL = −0.0006, p = 0.84).

**Scope.** H1 is an association across 16 models in 12 families. It depends partly on the Dlib family: with the wider penalty grid, the slope without it is −0.0010. Excess leakage is below zero in all 16 models (−0.073 to −0.013), so a lower value lies further below the level that human ratings imply, and the study interprets differences between models. The faces are mostly White US adults rated by US raters.

Figures and tables are in notebook 04 and in `results/analysis/real/`. The analyses added after the registered run are described on page 10.

## Study notes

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
- **Similarity judgments:** 33,465 trials ranked by 445 participants (Hojjati et al., 2026), published with every participant's ranking as the [Human Face Similarity Judgment Dataset](https://github.com/AliMoharramipour/Human-Face-Similarity-Judgment-Dataset) (CC BY 4.0).
- **Embeddings and alignment transformation:** the release of Hojjati et al. (2026), [Zenodo, version 2](https://doi.org/10.5281/zenodo.21867002) (CC BY 4.0).
- **External check and recognition test:** Chicago Face Database 3.0.1 (Ma, Correll & Wittenbrink, 2015).
- **Models:** 16 face-recognition models in 12 families. Fourteen come from the Hojjati et al. release; two (ResNet-50 WebFace600K, Inception-ResNet-v1 CASIA-WebFace) were extracted for this project.

Images, model weights and source data files are not redistributed. Per-face values derived from the rating data (`results/data/trait_scores_20.csv`, `results/data/cfd_faces.csv`) are written by notebook 01 and are not tracked. The repository contains checksum lists ([`datasets/MANIFEST.sha256`](datasets/MANIFEST.sha256), [`models/MANIFEST.sha256`](models/MANIFEST.sha256)) for verifying files obtained from their owners.

## Repository layout

| Path                                  | Contents                                                                                                             |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `notebooks/01_data_and_release.ipynb` | data checks, face sets, ratings and reliability, demographics, alignment and recognition accuracy of the core models |
| `notebooks/02_extension_models.ipynb` | extraction of the two extension models, pipeline check, copy check                                                   |
| `notebooks/02b_h1_power.ipynb`        | power of the H1 test with the real model-level predictors                                                            |
| `notebooks/03_analysis.ipynb`         | the full analysis; synthetic mode before registration, real mode after                                               |
| `notebooks/04_results.ipynb`          | figures and tables of the registered results                                                                         |
| `notebooks/05_prediction_accuracy.ipynb` | prediction accuracy of the trait read-outs (unregistered, descriptive)                                               |
| `notebooks/06_keles_and_checks.ipynb` | Keles et al.'s cross-prediction and checks B1–B4 (unregistered, exploratory)                                         |
| `notebooks/07_methods_checks.ipynb`   | methods checks: penalty grid, effective degrees of freedom, equal dimensions, per-trait accuracy and leakage, transformation without PCA (unregistered) |
| `notebooks/08_alignment_changes.ipynb` | preparation of the follow-up study: a low-rank projection and a non-linear adapter that raise alignment, tested on similarity and recognition data (unregistered) |
| `results/data/`                       | outputs of notebook 01                                                                                               |
| `results/models/m2/`                  | outputs of notebooks 02 and 02b                                                                                      |
| `results/analysis/synthetic/`         | synthetic run of notebook 03                                                                                         |
| `results/analysis/real/`              | real run of notebook 03 (after registration)                                                                         |
| `results/followup/`                   | outputs of notebook 08, once it has been run on the full data                                                        |
| `notes/study/`                        | study pages: `00_home.md` and `phase1/` (the registered pages and page 10)                                            |
| `notes/osf/figures/`                  | figures of the registered pages                                                                                      |
| `REFERENCES.md`, `references.bib`     | all cited methods, papers, models and datasets, with DOIs                                                            |
| `LICENSE`, `CITATION.cff`             | licence of the code, and how to cite the repository                                                                  |
| `environment/`                        | exact package versions                                                                                               |
| `datasets/`, `models/`                | checksum lists only                                                                                                  |

## Reproducing

1. Obtain the three datasets from their owners and place them as listed in `datasets/MANIFEST.sha256`; verify with
    ```
    sha256sum -c datasets/MANIFEST.sha256
    ```
    Notebook 08 also reads the public similarity dataset (commit 63ece01):
    ```
    git clone https://github.com/AliMoharramipour/Human-Face-Similarity-Judgment-Dataset datasets/external/face_similarity_judgments
    ```
    `FREEZE.sha256` lists the files frozen for the registration; check it at the tag `prereg-freeze`, after notebook 01 has written `trait_scores_20.csv`.
2. For notebook 02 only, download the model weights and verify them against `models/MANIFEST.sha256`.
3. Create a Python 3.11 environment:
    ```
    pip install -r environment/requirements-models.lock.txt
    ```
4. Run the notebooks in order. Notebook 03 is set to the real mode of the registered run; its synthetic mode reruns the simulation made before registration.

## Citation and licence

See [`CITATION.cff`](CITATION.cff). The code (notebooks and scripts) is released under the MIT licence ([`LICENSE`](LICENSE)). Text, figures and result files (`notes/`, `results/`, `REFERENCES.md`) are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), the licence of the OSF registration. The datasets, the model weights and Hojjati et al.'s data and code release are not part of this repository and remain under their own terms; `datasets/MANIFEST.sha256` and `models/MANIFEST.sha256` identify the files used.

## References

The full reference list for the methods, models and datasets, with DOIs, is in [`REFERENCES.md`](REFERENCES.md) (BibTeX: [`references.bib`](references.bib)). The data sources:

Bainbridge, W. A., Isola, P., & Oliva, A. (2013). The intrinsic memorability of face photographs. _Journal of Experimental Psychology: General, 142_(4), 1323–1334. https://doi.org/10.1037/a0033872

Hojjati, S., Keshvari Ghadikolai, D., Shakeripour, A., Bahmani, Z., Shibata, K., Lau, H., & Moharramipour, A. (2026). _Trade-off between performance and human-like perception in face recognition models_ [Preprint]. PsyArXiv. https://doi.org/10.31234/osf.io/bz3f9_v4

Ma, D. S., Correll, J., & Wittenbrink, B. (2015). The Chicago face database: A free stimulus set of faces and norming data. _Behavior Research Methods, 47_(4), 1122–1135. https://doi.org/10.3758/s13428-014-0532-5
