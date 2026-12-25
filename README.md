<!-- LesionBayes research release -->
<p align="center">
  <img src="assets/lesionbayes-banner.svg" alt="LesionBayes — exact Bayes decision layers for lesion-wise brain tumour segmentation" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code%20license-MIT-16a085?style=for-the-badge" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Studies-5%20confirmatory-4169e1?style=for-the-badge" alt="Five confirmatory studies">
  <img src="https://img.shields.io/badge/Decision%20rule-Exact%20Bayes-7952b3?style=for-the-badge" alt="Exact Bayes decision rule">
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/Citation-CFF-orange?style=for-the-badge" alt="Citation file"></a>
</p>

<h1 align="center">Exact Bayes Decoding or a Tuned Threshold?</h1>
<p align="center"><strong>Lesion-level decision layers for brain tumour segmentation in five confirmatory studies</strong></p>
<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#method">Method</a> ·
  <a href="#results">Results</a> ·
  <a href="#reproducibility">Reproducibility</a> ·
  <a href="#data-and-licensing">Data & licensing</a> ·
  <a href="#limitations">Limitations</a>
</p>

---

## At a glance

<table>
  <tr>
    <td align="center" width="25%"><h2>5</h2><strong>confirmatory studies</strong><br><sub>protocols locked by SHA-256</sub></td>
    <td align="center" width="25%"><h2>4 / 5</h2><strong>Bayes vs MAP</strong><br><sub>studies with significant gains</sub></td>
    <td align="center" width="25%"><h2>204</h2><strong>T4 GPU-hours</strong><br><sub>seven segmenter training jobs</sub></td>
    <td align="center" width="25%"><h2>2</h2><strong>published nnU-Nets</strong><br><sub>exploratory transfer analysis</sub></td>
  </tr>
</table>

## Overview

A segmentation network produces voxel-wise predictions. It does not, by itself, determine which predicted lesions should ultimately be reported. That final selection is a **lesion-level decision problem**.

LesionBayes studies whether a decision layer based on exact expected-score calculations can improve lesion-wise segmentation evaluation. It derives expressions for the **expected lesion-wise Dice and HD95** of a kept set of predicted lesions, then compares Bayes decoding with MAP, tuned lesion-size and confidence thresholds, and a learned rejector.

The decision layer is applied **after** a 3D segmentation network. It does not replace the segmentation backbone.

## Method

<p align="center">
  <img src="assets/decision-pipeline.svg" alt="LesionBayes pipeline from MRI volumes to lesion-level Bayes decisions" width="100%">
</p>

The experimental comparisons include:

| Decision rule | Description |
|---|---|
| **MAP** | Plain voxel-wise argmax segmentation |
| **Size threshold** | Removes predicted lesions below a tuned size cutoff |
| **Confidence threshold** | Uses a tuned candidate-confidence cutoff |
| **Learned rejector** | Tunes a cutoff on candidate match probability |
| **LesionBayes** | Maximises exact expected lesion-wise evaluation scores |
| **Oracle** | Upper-bound reference; not a deployable decision rule |

## Results

### Confirmatory comparison against MAP

The primary effect is the patient-level difference in official lesion-wise Dice. A positive value favours the Bayes decision layer. Confidence intervals are 95% bootstrap intervals.

<p align="center">
  <img src="assets/confirmatory-forest.svg" alt="Forest plot of the five confirmatory Bayes versus MAP comparisons" width="100%">
</p>

| Study | Cohort | Patients | Δ Bayes − MAP [95% CI] | p-value | Interpretation |
|---|---|---:|---:|---:|---|
| 1 | T | 92 | +0.0053 [+0.0002, +0.0108] | 0.055 | Not significant |
| 2 | A | 111 | +0.0133 [+0.0064, +0.0206] | <0.001 | Confirmed |
| 3 | R | 40 | +0.0242 [+0.0146, +0.0350] | <0.001 | Confirmed |
| 4 | M | 83 | +0.0067 [+0.0009, +0.0126] | 0.014 | Confirmed |
| 5 | U + O | 551 | +0.0068 [+0.0020, +0.0122] | 0.008 | Confirmed |

Study 3 uses MEAN5; Studies 1, 2 and 4 use MEAN6; Study 5 uses MEAN3. The outcomes therefore should be interpreted in the context of each study's locked endpoint.

### Comparison with tuned confidence thresholds

The results do **not** establish a universal advantage over tuned confidence thresholds. The non-inferiority margin was 0.005.

| Study | Locked comparison | Estimate [95% CI] | p-value | Outcome |
|---|---|---:|---:|---|
| 1 | Bayes ≥ confidence − 0.005 | −0.0036 [−0.0084, +0.0010] | Not tested | Not tested |
| 2 | Frozen Bayes ≥ confidence − 0.005 | −0.0012 [−0.0071, +0.0045] | 0.20 | Not confirmed |
| 3 | Frozen Bayes ≥ confidence − 0.005 | −0.0157 [−0.0229, −0.0088] | 1.00 | Not confirmed |
| 4 | Confidence ≥ frozen Bayes − 0.005 | +0.0077 [+0.0011, +0.0149] | <0.001 | Confirmed |
| 5 | Confidence ≥ refitted Bayes − 0.005 | +0.0016 [−0.0045, +0.0077] | 0.018 | Confirmed |

Studies 4 and 5 met their reported calibration and risk-certification criteria. Study 3 did not: its certified false-lesion share was 0.117 against a 0.10 criterion, and its reported ECE was 0.239.

### Transfer to published nnU-Net models

Exploratory pooled comparisons use the mean of whole tumour (WT), tumour core (TC), and enhancing tumour (ET). Values are patient-level mean differences with 95% confidence intervals; p-values are two-sided.

| Comparison | Project networks, gliomas (n=326) | Published nnU-Net, gliomas (n=326) | Published nnU-Net, metastases (n=551) |
|---|---:|---:|---:|
| Bayes − MAP | +0.0086 [+0.0032, +0.0142], p=0.002 | +0.0066 [+0.0014, +0.0129], p=0.022 | +0.0068 [+0.0020, +0.0122], p=0.008 |
| Confidence − MAP | +0.0090 [+0.0005, +0.0177], p=0.049 | +0.0127 [+0.0057, +0.0198], p<0.001 | +0.0084 [+0.0023, +0.0149], p=0.008 |
| Bayes − confidence | −0.0004 [−0.0073, +0.0064], p=0.92 | −0.0061 [−0.0129, +0.0012], p=0.10 | −0.0016 [−0.0077, +0.0044], p=0.61 |

These comparisons are exploratory transfer analyses, not evidence of a universal ranking of decision rules.

## Reproducibility

### Download the research package

The complete notebook, scripts, result files, protocol locks, tables and figures are distributed in the release archive:

<p align="center">
  <a href="lesionbayes_github.zip"><img src="https://img.shields.io/badge/Download-Complete%20Research%20Package-176b63?style=for-the-badge&logo=github" alt="Download complete research package"></a>
</p>

After downloading, extract the archive and enter the project directory:

~~~bash
unzip lesionbayes_github.zip
cd lesionbayes-github
~~~

### Regenerate paper values and figures (CPU)

~~~bash
python -I paper/make_values.py . paper/check lesionbayes-brats2024.ipynb
python -I paper/make_figures.py . paper/check
~~~

The first command writes `paper/check/values.json`; compare it with `paper/values.json`. The release README reports that the two files are identical for the final package. The second command regenerates figures 2–4.

### Run the full pipeline

The final notebook run used Kaggle with **two NVIDIA T4 GPUs**, internet access and persistent session storage. Training the seven segmenters took approximately **204 T4 GPU-hours**. Study 5 (Blocks 35–39) took approximately **7.3 hours on two T4 GPUs**. Studies 2–5 require additional sessions and processing.

Use the notebook header for staged execution, resume instructions, environment setup, and data preparation. A full rerun is a substantial GPU workload; it is not required to regenerate the paper tables and figures from the included results.

### Protocols and provenance

- Confirmatory protocols were locked by SHA-256 before the outcome labels tested by those protocols were used.
- The release includes protocol lock files, amendments, experiment registries, provenance records and code-cell SHA-256 fingerprints.
- Paper values are generated from machine-readable result files rather than manually typed into the README.
- In notebook status panels, red means a criterion was **not met**, not that the cell failed or remains unfinished.
- Some comments use “registered” or “pre-registered” to describe a SHA-256 protocol lock; the project does **not** claim registration in a public study registry.

## Data and licensing

No full MRI datasets, segmentation labels, or model weights are included.

| Resource | Role | Access and terms |
|---|---|---|
| BraTS 2024 GLI and MET | Glioma and metastasis cohorts | Synapse `syn53708249`; BraTS terms |
| RHUH-GBM | Post-treatment glioma | TCIA; [DOI: 10.7937/4545-c905](https://doi.org/10.7937/4545-c905); CC BY 4.0 for images and segmentations used |
| MU-Glioma-Post | Post-treatment glioma | TCIA; [DOI: 10.7937/7K9K-3C83](https://doi.org/10.7937/7K9K-3C83); CC BY 4.0 for images and segmentations used |
| PROTEAS | Brain-metastasis input check | [DOI: 10.5281/zenodo.17253793](https://doi.org/10.5281/zenodo.17253793); CC BY 4.0 |
| Published BraTS 2024 nnU-Net models | Transfer experiments | `MIC-DKFZ/nnUNet_brats2024-gli` and `MIC-DKFZ/nnUNet_brats2024-met`; CC BY-NC 4.0 |

The four derived axial slices described in the package README are included with their stated attribution. Dataset mirrors used by the notebook are pinned by revision and checked with SHA-256.

**License scope:** the MIT license applies to this project's code. It does not relicense datasets, third-party model weights or other assets. Their original terms continue to apply. UCSF-BMSR scans within the metastasis cohort have separate research-use terms.

## Limitations and exclusions

1. **No universal advantage over tuned confidence thresholds is established.** LesionBayes improves on MAP in four of five confirmatory studies, but confidence-threshold comparisons are mixed.
2. **PROTEAS was excluded.** It failed the pre-specified label-free crop-coverage input check. Its labels were not read.
3. **BraTS-PED was excluded.** It failed the label-free input check; its extension results are marked invalid in the generated summary.
4. **RHUH-GBM has a documented analysis history.** Two earlier analyses are archived as invalid after background-handling problems. The third analysis is the valid one, but it is not strictly prospective because outcomes from the first analysis had already been seen.
5. **External-site generalisation is limited.** Study 4 uses new patients from a site that also supplied training scans. Study 5 uses out-of-fold predictions at hospitals that supplied training scans.
6. **Architecture coverage is limited.** The segmenters are U-Net-type networks. The project does not report comparisons on the BraTS challenge's hidden test cases.
7. **Study 1 prepared inputs are not fully rebuildable from this release.** The script that built the prepared copy is not included; preparation and verification are documented.

## Repository contents

The archive expands to the following layout:

~~~text
lesionbayes-github/
├── lesionbayes-brats2024.ipynb   # full pipeline, Blocks 0–39
├── CODE_SHA256.tsv               # code-cell fingerprints
├── requirements.txt              # recorded environment
├── paper/
│   ├── make_values.py             # regenerate paper numbers
│   ├── make_figures.py            # regenerate figures 2–4
│   └── values.json                # final generated values
├── results/
│   ├── study2/ ... study5/        # study-level outputs and protocol locks
│   └── test/                      # test and review artifacts
└── tables/paper/                  # LaTeX tables and figures
~~~

The original package README contains the detailed file inventory, cohort naming map, data provenance and status-panel notes.

## Citation

**Manuscript**

> P. P. Yadav, E. Pramanick, and A. Swetapadma, “Exact Bayes Decoding or a Tuned Threshold? Lesion-Level Decision Layers for Brain Tumor Segmentation in Five Confirmatory Studies.” Manuscript; publication reference to be added when available.

A machine-readable software citation is provided in [`CITATION.cff`](CITATION.cff). When using the data or pretrained models, also cite the BraTS 2024 challenge papers, RHUH-GBM (Cepeda et al., 2023), MU-Glioma-Post (Mahmoud et al., 2025), UCSF-BMSR (Rudie et al., 2024), and nnU-Net (Isensee et al., 2021 and 2024), as appropriate.

---

<p align="center">
  <sub>LesionBayes · Scientific reproducibility over leaderboard claims · MIT code license</sub>
</p>
