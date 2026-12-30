# Analyses added after registration

The confirmatory analysis described on *Analysis plan* was run once on the real data on 27 November 2026, the day after registration ([osf.io/evgjc](https://osf.io/evgjc), DOI [10.17605/OSF.IO/EVGJC](https://doi.org/10.17605/OSF.IO/EVGJC)). Four notebooks were added afterwards. They read or extend the registered results but do not change the registered tests (H1, confirmatory; H1b, secondary), their decision rules or their results. Following the reporting rule on *Contingencies, existing data and deviations*, they are labelled *unregistered*, and they are listed in an update to the registration. This page states what each notebook adds, why it was added, and which faces and trials each step uses.

| Notebook | Content | Status |
| --- | --- | --- |
| 04 | Figures and tables of the registered results | no new tests |
| 05 | Prediction accuracy of the trait read-outs | unregistered, descriptive |
| 06 | Keles et al.'s (2021) cross-prediction and four checks (B1–B4) | unregistered, exploratory |
| 07 | Methods checks of the read-out and the transformation | unregistered, sensitivity |

*Background and rationale* calls H1b a second confirmatory test. *Research questions and hypotheses* defines it as a preregistered secondary hypothesis and H1 as the only confirmatory one; all results are reported under that definition.

## Face sets

The sets are those defined on *Faces and human ratings*. They are repeated here so that each step below can be read on its own.

| Set | Size | Content |
| --- | --- | --- |
| Main set | 1,678 faces | USAFD faces that appear in at least one similarity trial |
| Hold-out set | 544 faces | USAFD faces that appear in no similarity trial |
| CFD set | 597 faces | Chicago Face Database faces used as similarity stimuli |
| CFD recognition set | 1,207 photographs of 566 people | the recognition test for d′ |
| Similarity trials | 33,465 trials | 22,750 of them contain only USAFD faces |
| Transformation triplets | Hojjati et al.'s `train.npy` | main and CFD faces; no hold-out face |

## Data used in the registered analysis

For reference, the faces and trials used at each step of the registered analysis (*Analysis plan*):

| Step | Data |
| --- | --- |
| Trait read-out | Fitted on the in-fold main faces (10 folds × 5 partitions, stratified by gender × White/non-White). The penalty is chosen by five-fold cross-validation within the in-fold faces. Accuracy is evaluated on the out-of-fold main faces. |
| Hold-out and CFD predictions | One read-out per trait, fitted on all 1,678 main faces with the penalty chosen by five-fold cross-validation, applied to the hold-out and CFD sets. |
| L(m), main set | Out-of-fold predictions; human trait correlations rᵢⱼ from the main set. |
| L(m), hold-out set | Hold-out predictions; rᵢⱼ from the hold-out set. |
| Reliability Rᵢ | Split-half reliability (Spearman–Brown) over all 2,222 USAFD faces. |
| Alignment | The 22,750 USAFD-only trials; all 33,465 trials as a sensitivity analysis. |
| d′ | The CFD recognition set: 1,494 same-identity and 13,500 different-identity pairs. |
| H1b | The transformation is trained on the triplets (released matrices for the 14 core models; the same triplets and code for the 2 extension models). The read-out is fitted on the transformed main set, and ΔL is measured on the hold-out set. |
| H1b manipulation check | The main set is divided into five folds. For each fold, the transformation is retrained without the triplets that contain the fold's faces, and alignment is measured on the trials that contain them. |
| Q2, Q3, Q4 | Out-of-fold predictions on the main set. |
| CFD check | Predictions for the CFD set from the read-out fitted on all main faces, correlated within race × gender cells of at least 20 faces. |

## 1. Registered results in figures (notebook 04)

Notebook 04 reads the outputs of the registered run and draws the figures and tables that report H1, H1b, Q2–Q4 and the CFD check. It fits nothing and adds no test.

## 2. Prediction accuracy (notebook 05)

Every leakage measure is computed from the trait predictions, so their accuracy is reported before leakage. Notebook 05 reads the predictions cached by the registered run; nothing is refitted.

- **Main set.** Out-of-fold accuracy ρᵢ for every model and target, averaged over the five partitions, as defined on *Analysis plan*.
- **Hold-out set.** Accuracy of the read-out fitted on all main faces.
- **Penalties.** The share of penalties chosen at the edge of the grid, which the registered rule on *Contingencies, existing data and deviations* requires to be reported.

## 3. Keles et al.'s cross-prediction and four checks (notebook 06)

Keles et al. (2021) measured cross-prediction as the Spearman correlation between the ratings a model predicts for one attribute and the human ratings of another. Notebook 06 applies this established measure to the 16 models, so that excess leakage can be compared with it, and adds four checks.

- **Cross-prediction.** Computed from the registered predictions: out-of-fold on the main set, and from the read-out fitted on all main faces for the hold-out set. Residual cross-prediction partials out each other trait's read-out in turn to find which trait drives the cross-predictions.
- **B1, trait pairs.** sign(rᵢⱼ) · ELᵢⱼ for each of the 182 trait pairs, from the out-of-fold predictions on the main set.
- **B2, demographics.** How much of each trait perceived gender, race and age predict on their own: least squares, out-of-fold over 10 folds × 5 partitions on the main set.
- **B3, reliability by set.** Split-half reliability computed separately on the main and hold-out sets, to test whether rating noise explains the lower accuracy on the hold-out set.
- **B4, demographic information in the embeddings.** Gender, race and age read out by ridge regression, 10-fold out-of-fold on the main set, with the penalty chosen by leave-one-out cross-validation within each training set.

## 4. Methods checks (notebook 07)

Notebook 07 tests whether properties of the read-out, rather than of the models, shape the results. All of its analyses are sensitivity analyses; the registered results remain the confirmatory ones.

- **Penalty grid.** In the registered run, the smallest penalty was chosen for every trait in IRV1-CASIA, FaceNet and FaceNet512. The registered rule keeps such fits. Notebook 07 refits every read-out with 49 values from 10⁻⁷ to 10⁵ times the number of training faces, on the registered folds, and repeats H1.
- **Embedding size.** The embeddings have 128 to 4,096 dimensions, and a linear read-out has one weight per dimension. Notebook 07 reports each read-out's effective degrees of freedom (main set, penalty of the read-out fitted on all main faces), adds log(embedding size) as a covariate to H1, and repeats H1 with every embedding reduced to 128 dimensions by PCA fitted on the in-fold main faces of each fold.
- **Leakage per trait and per trait pair.** L(m) divided by read-out and by pair, from the registered out-of-fold predictions on the main set, with models ordered by d′.
- **Accuracy per trait.** ρᵢ for every trait and model, from the registered and the wider-grid out-of-fold predictions on the main set, shown against the noise ceiling √Rᵢ, with models ordered by d′.
- **Transformation without PCA.** Hojjati et al.'s training code learns a full matrix on all dimensions instead of on the first 100 principal components, with the same triplets and settings. As in H1b, the read-out is fitted on the transformed main set and ΔL is measured on the hold-out set. The manipulation check holds out 20% of the main faces (folds 1–2 of the first partition), retrains the transformation without the triplets that contain them, and measures alignment on the trials that contain them. VGG-Face and DeepFace (4,096 dimensions) are excluded.
