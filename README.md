<!-- Project landing page for the LesionBayes research release. -->

<p align="center">
  <img src="assets/lesionbayes-banner.svg" alt="LesionBayes — lesion-level Bayesian decision layers for brain tumour segmentation" width="100%">
</p>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python 3.13"></a>
  <a href="https://jupyter.org/"><img src="https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter notebook"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code%20license-MIT-2ea44f.svg" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Research-BraTS%202024-5B6DCD.svg" alt="BraTS 2024 research">
</p>

<h1 align="center">LesionBayes</h1>

<p align="center">
  <strong>Exact Bayes decision layers for lesion-wise brain tumour segmentation</strong><br>
  Post-treatment glioma and brain metastases · BraTS 2024
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#main-findings">Findings</a> ·
  <a href="#reproducibility">Reproducibility</a> ·
  <a href="#data-and-licensing">Data</a> ·
  <a href="#limitations">Limitations</a> ·
  <a href="#citation">Citation</a>
</p>

---

## Overview

A voxel-wise segmentation network does not, by itself, determine which predicted lesions should ultimately be reported. That final selection is a **decision-layer problem**.

LesionBayes studies a principled alternative to fixed lesion-size or confidence cut-offs. Given candidate-level posterior evidence, it derives and applies exact Bayes decisions for expected lesion-wise evaluation scores. The decision layer operates **after** the 3D segmentation network; it does not replace the segmentation backbone.

The release contains the executable research pipeline, result files, protocol locks, paper tables and figures, and code-cell fingerprints. The full project is currently distributed in the [research package ZIP](lesionbayes_github.zip).

### Decision pipeline

```mermaid
flowchart LR
    A["3D MRI"] --> B["Segmentation network"]
    B --> C["Predicted lesion candidates"]
    C --> D["Candidate-level posterior evidence"]
    D --> E["Decision layer"]
    E --> F["Reported lesion set"]
    F --> G["Official lesion-wise scorer"]
    G --> H["Patient-level statistical analysis"]
    E -. "Compared against" .-> I["MAP · size/confidence cut-offs · learned rejector"]
```

The study compares:
- **MAP:** the plain voxel-wise argmax segmentation.
- **Threshold rules:** tuned lesion-size and confidence thresholds.
- **Learned rejector:** a decision rule based on candidate match probability.
- **LesionBayes:** exact expected-score maximisation, including joint, risk-certified, and frozen variants.
- **Oracle:** an upper-bound reference, not a deployable method.

## Main findings

The primary confirmatory comparison is the patient-level difference in official lesion-wise Dice between the Bayes decision layer and MAP. A positive value favours the Bayes layer.

| Confirmatory study | Cohort | Patients | Bayes − MAP, Δ [95% CI] | p-value | Result |
|---|---:|---:|---:|---:|---|
| 1 | T | 92 | +0.0053 [ +0.0002, +0.0108 ] | 0.055 | Not significant |
| 2 | A | 111 | +0.0133 [ +0.0064, +0.0206 ] | <0.001 | Confirmed |
| 3 | R | 40 | +0.0242 [ +0.0146, +0.0350 ] | <0.001 | Confirmed |
| 4 | M | 83 | +0.0067 [ +0.0009, +0.0126 ] | 0.014 | Confirmed |
| 5 | U + O | 551 | +0.0068 [ +0.0020, +0.0122 ] | 0.008 | Confirmed |

**Interpretation:** the Bayes layer improved on MAP in four of the five confirmatory studies; Study 1 did not reach statistical significance. This is not evidence that it universally outperforms tuned confidence thresholds.

### Comparison with the tuned confidence threshold

The non-inferiority margin was 0.005 MEAN6. The tested hypothesis direction is preserved below because it differs in Studies 4 and 5.

| Study | Locked comparison | Estimate [95% CI] | p-value | Outcome |
|---|---|---:|---:|---|
| 1 | Bayes ≥ confidence − 0.005 | −0.0036 [−0.0084, +0.0010] | Not tested | Not tested |
| 2 | Frozen Bayes ≥ confidence − 0.005 | −0.0012 [−0.0071, +0.0045] | 0.20 | Not confirmed |
| 3 | Frozen Bayes ≥ confidence − 0.005 | −0.0157 [−0.0229, −0.0088] | 1.00 | Not confirmed |
| 4 | Confidence ≥ frozen Bayes − 0.005 | +0.0077 [ +0.0011, +0.0149 ] | <0.001 | Confirmed |
| 5 | Confidence ≥ refitted Bayes − 0.005 | +0.0016 [−0.0045, +0.0077] | 0.0183 | Confirmed |

Studies 4 and 5 also met their reported calibration and risk-certification criteria. Study 3 did not: the certified false-lesion share was 0.117 against a 0.10 criterion, and its reported ECE was 0.239.

### Transfer to published nnU-Net models

Exploratory pooled comparisons use the mean of whole tumour (WT), tumour core (TC), and enhancing tumour (ET). Values are patient-level mean differences with 95% confidence intervals; p-values are two-sided.

| Comparison | Project networks, gliomas (n=326) | Published nnU-Net, gliomas (n=326) | Published nnU-Net, metastases (n=551) |
|---|---:|---:|---:|
| Bayes − MAP | +0.0086 [ +0.0032, +0.0142 ], p=0.002 | +0.0066 [ +0.0014, +0.0129 ], p=0.022 | +0.0068 [ +0.0020, +0.0122 ], p=0.008 |
| Confidence − MAP | +0.0090 [ +0.0005, +0.0177 ], p=0.049 | +0.0127 [ +0.0057, +0.0198 ], p<0.001 | +0.0084 [ +0.0023, +0.0149 ], p=0.008 |
| Bayes − confidence | −0.0004 [−0.0073, +0.0064], p=0.92 | −0.0061 [−0.0129, +0.0012], p=0.10 | −0.0016 [−0.0077, +0.0044], p=0.61 |

These results are reported as exploratory transfer analyses and should not be interpreted as a universal ranking of decision rules.

## Repository contents

The GitHub repository currently contains the complete release as a ZIP archive. The archive expands into the following project layout:

| Path | Purpose |
|---|---|
| `lesionbayes-brats2024.ipynb` | Complete executable pipeline (Blocks 0–39), with outputs from the final run |
| `CODE_SHA256.tsv` | SHA-256 fingerprints for the notebook code cells |
| `results/` | Machine-readable results, per-scan/per-lesion exports, protocol locks, amendments, and study summaries |
| `paper/make_values.py` | Recomputes paper values and table cells from the result files |
| `paper/values.json` | Generated values used for the reported paper numbers |
| `paper/make_figures.py` | Regenerates paper figures 2–4 |
| `paper/fig1_setting.tex` | TikZ source for Figure 1 |
| `tables/paper/` | Generated LaTeX tables and figure assets |
| `requirements.txt` | Environment versions recorded for the final run |
| `LICENSE` | MIT license for the code |

## Reproducibility

### 1. Download and extract the release

Download [`lesionbayes_github.zip`](lesionbayes_github.zip), extract it, and enter the extracted project directory:

~~~bash
unzip lesionbayes_github.zip
cd lesionbayes-github
~~~

The archive contains the notebook, scripts, results, tables, figures, and the package-level README.

### 2. Recompute the paper values and figures

The following CPU-oriented commands regenerate the paper values and figures from the committed results:

~~~bash
python -I paper/make_values.py . paper/check lesionbayes-brats2024.ipynb
python -I paper/make_figures.py . paper/check
~~~

The first command writes `paper/check/values.json`; compare it with `paper/values.json`. The release README records that these files are identical for the final package. The second command regenerates figures 2–4.

### 3. Run the full training and evaluation pipeline

The complete notebook was run in Kaggle with **two NVIDIA T4 GPUs**, internet access, and persistent session storage. The seven segmenter training jobs required approximately **204 T4 GPU-hours** in total. Study 5 required approximately **7.3 hours on two T4 GPUs**; Studies 2–5 involve additional sessions and processing.

Use the notebook's own header for the staged execution, resume, environment, and data-preparation instructions. A full rerun is a substantial GPU workload; it is not required to regenerate the paper tables and figures from the released result files.

### Protocol and provenance controls

- Confirmatory study protocols were locked by SHA-256 before the outcome labels tested by those protocols were used.
- The release includes protocol lock files, amendments, experiment registries, result provenance, and code-cell SHA-256 fingerprints.
- The reported paper values are generated from machine-readable result files rather than manually typed into the README.
- In the notebook's status panels, **red means a criterion was not met**, not that a code cell failed or remains unfinished. The notebook includes a reading note for a stale Study 2 status panel.

Terminology note: some notebook comments use “registered” or “pre-registered” to describe a protocol locked by SHA-256 before use of the relevant labels. The project does **not** claim registration in a public trial or study registry.

## Data and licensing

No full MRI datasets, segmentation labels, or model weights are included in this repository.

| Resource | Role in the study | Access / terms stated in the release |
|---|---|---|
| BraTS 2024 GLI and MET | Glioma and metastasis cohorts | Synapse `syn53708249`; BraTS terms |
| RHUH-GBM | Post-treatment glioma cohort | TCIA; DOI: [10.7937/4545-c905](https://doi.org/10.7937/4545-c905); CC BY 4.0 for the images and segmentations used |
| MU-Glioma-Post | Post-treatment glioma cohort | TCIA; DOI: [10.7937/7K9K-3C83](https://doi.org/10.7937/7K9K-3C83); CC BY 4.0 for the images and segmentations used |
| PROTEAS | Brain-metastasis input check | DOI: [10.5281/zenodo.17253793](https://doi.org/10.5281/zenodo.17253793); CC BY 4.0 |
| Published BraTS 2024 nnU-Net models | Transfer experiments | `MIC-DKFZ/nnUNet_brats2024-gli` and `MIC-DKFZ/nnUNet_brats2024-met`; CC BY-NC 4.0 |

The four derived axial slices described in the package README are included with their stated attribution. Dataset mirrors used by the notebook are pinned by revision and checked with SHA-256.

**License scope:** the repository's MIT license applies to the project's code. It does not relicense the datasets, third-party model weights, or other assets; their original terms continue to apply. The UCSF-BMSR scans within the metastasis cohort have separate research-use terms.

## Limitations

Please read these points before interpreting or citing the results:

1. **No universal advantage over tuned confidence thresholds is established.** The Bayes layer improves on MAP in four of five confirmatory studies, but the confidence-threshold comparisons are mixed.
2. **PROTEAS was excluded.** It failed the pre-specified label-free crop-coverage input check; its labels were not read.
3. **BraTS-PED was excluded.** It failed the label-free input check. Its extension results are marked invalid in the generated summary.
4. **RHUH-GBM has a documented analysis history.** Two earlier analyses are archived as invalid after background-handling problems. The third analysis is the valid one, but is not strictly prospective because outcomes from the first analysis had already been seen.
5. **External-site generalisation is limited.** Study 4 uses new patients from a site that also supplied training scans. Study 5 uses out-of-fold predictions at hospitals that supplied training scans.
6. **Architecture coverage is limited.** The segmenters are U-Net-type networks. The project does not report comparisons on the BraTS challenge's hidden test cases.
7. **The prepared Study 1 input copy is not fully rebuildable from this release.** The script that created that prepared copy is not included; the package documents the preparation and its verification.

## Provenance

The released notebook contains outputs from the final run on **25 December 2026**. Its recorded notebook SHA-256 is:

~~~text
330d951415aa2c573c096e55931955658ff8c118b73d23e16c9eddd4d6f67901
~~~

For this release, the notebook header was rewritten, a reading note was added after Block 23, and the Kaggle username in the outputs was replaced by `kaggle-user`. The package README states that the code cells and all other outputs remain unchanged.

## Citation

The associated manuscript is:

> P. P. Yadav, E. Pramanick, and A. Swetapadma, “Exact Bayes Decoding or a Tuned Threshold? Lesion-Level Decision Layers for Brain Tumor Segmentation in Five Confirmatory Studies.” Manuscript; publication reference to be added when available.

A machine-readable software citation is provided in [`CITATION.cff`](CITATION.cff). Please also cite the relevant BraTS challenge papers, dataset papers (Cepeda et al. for RHUH-GBM; Mahmoud et al. for MU-Glioma-Post; Rudie et al. for UCSF-BMSR), and nnU-Net publications when using those data or models.

---

<p align="center">
  <sub>LesionBayes · Research code and reproducibility artifacts · MIT code license</sub>
</p>
