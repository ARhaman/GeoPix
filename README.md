# GeoPix: Facies-to-Property Translation for Subsurface Reservoir Characterization

Generative adversarial networks (Pix2Pix) that translate geological facies images into high-resolution porosity and permeability maps.

<!-- Add once you confirm the notebook path:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ARhaman/GeoPix/blob/main/NOTEBOOK.ipynb)
-->
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

The GeoPix framework applies the Pix2Pix conditional GAN to subsurface reservoir characterization, generating property maps such as porosity and permeability directly from facies images. The goal is faster, higher-resolution property prediction than conventional geostatistical workflows allow.

**Data:** [TODO — state the source: Petrel-derived models, number of samples, grid dimensions, and whether the data can be shared. If it cannot be redistributed, say so explicitly and describe how to obtain equivalent data.]

## Network architecture

**Generator** — A U-Net-based encoder-decoder that maps facies input images to property maps. Skip connections between corresponding encoder and decoder layers preserve spatial detail that a plain bottleneck would discard.

**Discriminator** — A PatchGAN convolutional network that evaluates realism at the patch level rather than judging the whole image at once, which enforces both global structure and local texture.

### Architecture of the GeoPix framework

![Pix2Pix GAN architecture](https://raw.githubusercontent.com/ARhaman/GeoPix/main/Figuers/Pix2Pix%20GAN%20rchitecture.png)

### Full pipeline: acquisition, annotation, training, evaluation

![GeoPix framework](Figuers/Modified_GeoPix_Figure%201.png)

Preprocessing: images resized to 256×256 and normalized. Data split 70% training / 15% validation / 15% testing.

## Results

Best result for each property-to-property translation task:

| Task | PA | mPA | mIoU | FWIoU |
|---|---|---|---|---|
| Facies → Porosity | 0.58 | 0.58 | 0.39 | 0.41 |
| Porosity → Facies | **0.94** | 0.40 | 0.34 | **0.91** |
| Facies → Permeability | 0.70 | 0.47 | 0.36 | 0.56 |
| Facies → Sw | **0.98** | 0.33 | 0.33 | **0.97** |

PA = pixel accuracy, mPA = mean pixel accuracy, mIoU = mean intersection over union, FWIoU = frequency-weighted IoU.

Porosity → Facies and Facies → Sw reach high overall accuracy, but the gap between PA and mPA across all four tasks reflects class imbalance: performance on dominant classes is considerably stronger than on rare ones. Facies → Porosity is the most balanced task and the hardest overall.

<!-- Add one example-output figure here. Open the Examples_of_Results/ folder,
     copy the exact filename, and use: ![Example predictions](Examples_of_Results/EXACT_FILENAME.png)
     Replace spaces in the filename with %20. -->

## Repository structure

```
GeoPix/
├── Figuers/                 # Architecture and framework figures (name is misspelled)
├── Examples_of_Results/     # Example output images
├── model/                   # Model architecture files
├── data/                    # Training and testing datasets
├── docs/                    # Supplementary guidance materials
├── requirements.txt         # Python dependencies
└── README.md
```

[TODO — verify every entry above exists at the repo root. Delete any that does not.]

## How to run

**1. Clone the repository**

```bash
git clone https://github.com/ARhaman/GeoPix.git
cd GeoPix
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Train the model**

```bash
python train.py --dataset your_dataset --epochs 100
```

**4. Generate predictions**

```bash
python generate.py --input facies_image.png --output predicted_property.png
```

[TODO — confirm `train.py` and `generate.py` exist. If the workflow runs through Jupyter notebooks instead, replace steps 3 and 4 with the notebook names and the order to run them.]

## How to cite

If you use this code, please cite:

> Al-Fakih, A., Koeshidayatullah, A., Saraih, N. A., Mukerji, T., Kanfar, R., Alali, A., & Kaka, S. I. (2026).
> Pix2Geomodel: A next-generation reservoir geomodeling with property-to-property translation.
> *Geoenergy Science and Engineering*, 258, 214342.
> https://doi.org/10.1016/j.geoen.2025.214342

```bibtex
@article{alfakih2026pix2geomodel,
  title   = {Pix2Geomodel: A next-generation reservoir geomodeling with property-to-property translation},
  author  = {Al-Fakih, Abdulrahman and Koeshidayatullah, Ardiansyah and Saraih, Noaman A. and Mukerji, Tapan and Kanfar, Rayan and Alali, Abdullah and Kaka, SanLinn I.},
  journal = {Geoenergy Science and Engineering},
  volume  = {258},
  pages   = {214342},
  year    = {2026},
  doi     = {10.1016/j.geoen.2025.214342}
}
```

## License

MIT — see [LICENSE](LICENSE).

## Contact

Abdulrahman Al-Fakih — College of Petroleum Engineering and Geosciences, KFUPM
[your KFUPM email] · [ORCID](https://orcid.org/0000-0001-7583-768X) · [Google Scholar](https://scholar.google.com/citations?user=39TVhfcAAAAJ&hl=en)

<!--
Checklist before committing — delete this block after:
1. Image paths use the CURRENT folder name (Figuers/) and the current filenames,
   including the 'rchitecture' typo. They render as-is. If you rename the folder
   or the files, update lines 24, 28 and the structure block together, or the
   figures will break again.
2. Confirm the two image filenames match exactly, including underscores vs spaces.
3. Two [TODO] markers remain: the Data paragraph and the repo-structure /
   How-to-run verification. Fill or delete both. A missing section beats a false one.
4. Metrics are from Table 5 of the published paper — check them against the
   final version before committing.
4. Replace [your KFUPM email]. Do not restore the phone number or personal Gmail.
5. Add LICENSE (MIT) if not present.
6. Set the repo description and topics: gan, pix2pix, reservoir-characterization,
   geomodeling, petrophysics, deep-learning, geoscience.
7. Publish a release from your existing tag.
-->
