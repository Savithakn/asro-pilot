# asro-pilot

Pilot study for my MSCA Postdoctoral Fellowship 2027 proposal: **ASRO – Adaptive Spectral Representation Operator** (knowing when to correct spectral concentration in transformers).

Author: Dr.Savitha K N. Study designed, run and analysed by me; code written with the help of an AI assistant (Claude) and checked by me. All data and models are public.

**Question:** inside a vision transformer, the token representations of a layer often concentrate in a few dominant directions. Where does this happen, does it help or hurt the task, and can a cheap test tell which?

## Pilot study
- **Notebook:** [notebooks/asro_pilot_study.ipynb](notebooks/asro_pilot_study.ipynb) – open in Google Colab, choose a T4 GPU, then Runtime -> Run all (about 25 minutes). All settings are in Cell 1.
- **Results:** [results/pilot_study/](results/pilot_study/) – all numbers in [pilot_summary.md](results/pilot_study/pilot_summary.md)
- **Models:** DINOv2-base and DINOv2-base with registers (Hugging Face), frozen. **Data:** 32 Imagenette validation images (seed 0); 500 training images for a simple linear classifier.

![Figure 1a: stable rank per layer](results/pilot_study/fig1a_stable_rank.png)

## Findings
1. **Two causes of concentration.** At layers 9-11 a few high-norm outlier tokens collapse the token matrix to almost one direction (up to 95% of the energy); at the final layer a direction shared by all tokens dominates. Registers remove only the first.
2. **The dominant directions can be found cheaply.** Randomised SVD matches the exact SVD to within about 1% (checked at layers 6 and 9).
3. **Dominant directions are mostly useful.** Removing the dominant direction at layers 8-10 lowers accuracy from 100% to about 50%.
4. **Harm is rare in a well-trained model.** Directions that hurt the task occur at about the rate of random directions (2-4%), also on blurred, noisy or larger images. Genuinely new data is needed to test where harm appears.
5. **A cheap test works for small corrections.** For a 10% damping, a first-order score from one gradient computation predicts help or harm correctly in 94-100% of the cases where the effect is clearly larger than random noise.

## Pathology check (tissue images)
- **Notebook:** [notebooks/asro_pathology_check.ipynb](notebooks/asro_pathology_check.ipynb) – Run all (downloads Camelyon17-WILDS, about 10.7 GB, then about 15 minutes)
- **Results:** [results/pathology_check/](results/pathology_check/) – all numbers in [pathology_summary.md](results/pathology_check/pathology_summary.md)
- **Data:** training hospitals 0, 3, 4 (300 training patches); test: 64 patches from the training hospitals + 64 from unseen hospital 2.

**Findings:**
1. The same collapse appears in tissue images: at layers 9-11 the token matrix lies almost in one direction, with about 3 outlier tokens per patch; registers remove the outliers but the final layer stays concentrated.
2. Directions that hurt the task occur in about 7-8% of cases on the training hospitals (up to 11% in one layer), about twice the rate on natural images: a first sign that harm appears when a model is used outside its training domain.
3. The unseen hospital did not show more harm, but it was also easier for the classifier (accuracy 0.83 / 0.92 vs 0.81 / 0.84), so it was not a hard shift. Hospital effects need larger tests with a pathology model.

## Files
| Folder | Contents |
|---|---|
| `notebooks/` | `asro_pilot_study.ipynb` – complete pilot study (15 cells); `asro_pathology_check.ipynb` – pathology check (10 cells) |
| `results/pilot_study/` | Figures (`fig1a_stable_rank`, `fig1b_outliers`), CSV tables (A = concentration, B = harmful/useful, C = shifted images), `pilot_summary.md` |
| `results/pathology_check/` | CSV tables (P1 = concentration, P2 = accuracy, P3 = harmful/useful), `pathology_summary.md` |

## Licence
MIT – see [LICENSE](LICENSE).
