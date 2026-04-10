# MRI Brain Tumor Dataset — Cross-Validation Folds

[![Paper](https://img.shields.io/badge/Paper-Information%20Systems%20Frontiers-blue)](https://doi.org/10.1007/s10796-025-10683-2)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

This repository contains the **predefined cross-validation fold splits** used in the paper:

> **Fuzzy Decision Trees for Explainable Brain Tumor Classification: A Comparative Study with Deep Neural Networks and Classical Binary Decision Trees**  
> Pietro Ducange, Michela Fazzolari, Francesco Marcelloni, Giustino Claudio Miglionico, Fabrizio Ruffini  
> *Information Systems Frontiers*, 2026  
> DOI: [10.1007/s10796-025-10683-2](https://doi.org/10.1007/s10796-025-10683-2)

---

## Purpose

The fold splits in this repository enable **full reproducibility** of the experimental results reported in the paper. They define which patient images belong to the training and test sets in each of the five folds of the cross-validation procedure.

Sharing the exact splits is essential because the fold construction followed two non-trivial constraints:

- **Patient-level partitioning**: images from the same patient appear in one fold only, preventing data leakage across train/test boundaries;
- **Stratified class distribution**: the proportion of meningioma, glioma, and pituitary tumor images in each fold mirrors the overall dataset distribution.

---

## Source Dataset

The folds are defined over the **Brain Tumor Public Dataset** introduced in:

> Cheng, J. et al. (2015). *Enhanced performance of brain tumor classification via tumor region augmentation and partition.* PLoS ONE, 10(10), e0140381.

| Property | Value |
|---|---|
| Patients | 233 |
| Total MRI slices | 3,064 |
| Image resolution | 512 × 512 px |
| Slice thickness | 1–6 mm |
| Inter-slice spacing | 6 mm |
| MRI type | T1-weighted and Contrast-Enhanced |
| Source hospitals | Two Chinese hospitals (2005–2010) |
| Tumor classes | Meningioma (708), Glioma (1,426), Pituitary Tumor (930) |
| Segmentation | Manual, by three expert radiologists |

---

## Fold Composition

| Fold | Patients | Meningioma | Glioma | Pituitary Tumor | Total Images |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 47 | 131 | 279 | 216 | 626 |
| 2 | 47 | 145 | 316 | 184 | 645 |
| 3 | 47 | 194 | 256 | 150 | 600 |
| 4 | 46 | 129 | 322 | 181 | 632 |
| 5 | 46 | 109 | 253 | 199 | 561 |
| **Total** | **233** | **708** | **1,426** | **930** | **3,064** |

---

## Citation

If you use these fold splits in your work, please cite the original paper:

```bibtex
@article{ducange2026fuzzy,
  title={Fuzzy Decision Trees for Explainable Brain Tumor Classification: A Comparative Study with Deep Neural Networks and Classical Binary Decision Trees},
  author={Ducange, Pietro and Fazzolari, Michela and Marcelloni, Francesco and Miglionico, Giustino Claudio and Ruffini, Fabrizio},
  journal={Information Systems Frontiers},
  pages={1--29},
  year={2026},
  publisher={Springer}
}
```
