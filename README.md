# Histology-Based Virtual RNA Inference for Colorectal Cancer (CRC-VRI)

CRC-VRI is a deep learning-powered framework to infer spatial transcriptomic profiles directly from H&E-stained images of colorectal cancer tissue. By leveraging virtual RNA inference (VRI), this tool enables high-resolution, large-scale mapping of gene expression and tumor microenvironment (TME) features—removing the cost, throughput, and reproducibility barriers of current spatial transcriptomics technologies.

![VRI Framework Overview](logo/overview.jpg "Overview of VRI Framework")

## Key Features

- **Virtual RNA inference:** Predicts spot-level gene expression at near-cellular and tissue-compartment resolution from standard H&E images.
- **Large-scale CRC training dataset:** Built from >300,000 Visium spots and 45 patients, the largest matched CRC ST dataset available.
- **State-of-the-art models:** Employs UNI, ResNet-50, Vision Transformer, and Vision Mamba for robust performance.
- **Biological relevance:** Identifies cell-type proportions and gene signatures linked to multiple CRC tissue compartments and clinical outcomes, including metastasis.

## Performance Highlights

- Achieved median Spearman's ρ of 0.546 for predicted versus measured spot-level expression.
- VRI-derived signatures strongly concordant with those from direct spatial transcriptomics and accurately map tissue regions (tumor, interface, stroma, and more).
- Identified molecular pathways associated with metastasis risk, controlling for key clinical and pathological factors.

## Why use CRC-VRI?

CRC-VRI unlocks scalable, cost-effective, and reproducible spatial genomics—powering large molecular epidemiology studies and actionable insights in CRC. No spatial transcriptomics hardware is required; all you need are standard H&E slides.

---

## Getting Started

Installation and usage instructions to follow.

## Citation

If you use CRC-VRI, please cite:

> [https://doi.org/10.1016/j.modpat.2025.100866]

---

For questions or contributions, please open an issue or contact the maintainer.
