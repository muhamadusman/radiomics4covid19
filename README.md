<div align="center">

# Radiomics for COVID-19

**Predicting mild or severe COVID-19 outcomes from chest x-rays and clinical data**

[![Paper](https://img.shields.io/badge/Paper-Medical%20Image%20Analysis-c0392b)](https://doi.org/10.1016/j.media.2021.102216)
[![arXiv](https://img.shields.io/badge/arXiv-2012.06531-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2012.06531)
[![Keras 2.1.5](https://img.shields.io/badge/Keras-2.1.5-d00000?logo=keras&logoColor=white)](https://keras.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f)](LICENSE.txt)

[Overview](#overview) · [Architecture](#architecture) · [Getting started](#getting-started) · [Model options](#model-options) · [Citation](#citation) · [Credits](#credits)

</div>

## Overview

Early in the pandemic, hospitals needed to identify patients at risk of a severe outcome, such as intensive care or death. Chest x-rays are fast, widely available and use less radiation than CT.

This repository contains the deep learning code used in our [Italian multicentre study](https://doi.org/10.1016/j.media.2021.102216) (Medical Image Analysis, 2021). The study collected data from 820 patients at six hospitals in spring 2020. The model classifies each patient as **mild** or **severe** using a chest x-ray, clinical information, or both.

<p align="center">
  <img src="images/overview.png" width="900" alt="Model overview. The image branch passes a chest x-ray through a ResNet50 pretrained on pneumonia x-rays and a dense layer. The clinical branch passes 34 clinical values through dense layers of 32, 16 and 12 units. Both branches are combined to predict a mild or severe outcome.">
  <br>
  <sub>Overview of the combined model. The x-ray and heatmap are illustrative examples from different patients.</sub>
</p>

> [!IMPORTANT]
> This is research code. It is not a medical device and is not intended for clinical use.

## Architecture

The figure below shows the detailed architecture, with example heatmaps of the regions that contribute most to the prediction. Some layer sizes in `main.py` differ from the figure.

<p align="center">
  <img src="articture.jpeg" width="850" alt="Detailed architecture. Clinical information passes through three dense layers and chest x-rays pass through ResNet-50 with dense and dropout layers. The two are concatenated and classified. Below are four chest x-rays with heatmaps over the lungs.">
</p>

## Getting started

### 1. Install

TensorFlow 1.4 needs an older Python version, such as 3.6.

```bash
git clone https://github.com/muhamadusman/radiomics4covid19.git
cd radiomics4covid19
pip install tensorflow==1.4 keras==2.1.5 scikit-learn==0.22.2 matplotlib==3.0.3 opencv-python numpy pandas h5py pydot
```

Plotting the model also requires [Graphviz](https://graphviz.org/download/).

### 2. Get the data

The study data is not included. It is available on request from the [dataset website](https://aiforcovid.radiomica.it/). Arrange your files like this:

```text
Data/
├── Clinical_Info.csv
└── data_files/
    ├── Train.csv
    ├── Val.csv
    └── Test.csv
```

- **`Train.csv`, `Val.csv` and `Test.csv`** need the columns `FileName` (image path), `Label` (0 or 1) and `ClassName`. Write each path with two folders and a three-letter extension, such as `Data/images/patient01.png`.
- **`Clinical_Info.csv`** needs the image name without its extension in the third column, followed by 34 numeric clinical values. It is required for every model option.

> [!WARNING]
> Image names must match the entries in `Clinical_Info.csv`. If you rename images, update the file too.

### 3. Add the pretrained weights

The ResNet50 weights were pretrained on the public [chest x-ray pneumonia dataset](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia). They are included as a split archive, which you can extract with [7-Zip](https://www.7-zip.org/):

```bash
7z x Weights-ReNet50-CDI.h5.7z.001
mkdir -p FineTune
mv Weights-ReNet50-CDI.h5 FineTune/PreTrained_weights.h5
```

### 4. Train and test

```bash
python main.py
```

The script trains the model, then tests the best version and prints a confusion matrix, precision, recall and accuracy.

| Folder | Contents |
| --- | --- |
| `Saved_Model/` | Best and final model weights |
| `Saved_Images/` | Model diagram and learning curves |
| `Results/` | Confusion matrix values |

If you run out of GPU memory, reduce `batch_size` at the top of `main.py`.

## Model options

Choose what the model uses by uncommenting one definition of `x` in `Train_Model`, and commenting out the others:

| Option | Input |
| --- | --- |
| Combined | Chest x-ray and clinical data |
| Clinical only | Clinical data |
| Images only (default) | Chest x-ray |

The earlier MATLAB implementation is in [`Old MATLAB version`](Old%20MATLAB%20version).

## Citation

If you use this code in your research, please cite our paper:

```bibtex
@article{soda2021aiforcovid,
  title     = {{AIforCOVID}: Predicting the clinical outcomes in patients with {COVID-19} applying {AI} to chest-{X}-rays. {An} {Italian} multicentre study},
  author    = {Soda, Paolo and D'Amico, Natascha Claudia and Tessadori, Jacopo and Valbusa, Giovanni and Guarrasi, Valerio and Bortolotto, Chandra and Akbar, Muhammad Usman and Sicilia, Rosa and Cordelli, Ermanno and Fazzini, Deborah and Cellina, Michaela and Oliva, Giancarlo and Callea, Giovanni and Panella, Silvia and Cariati, Maurizio and Cozzi, Diletta and Miele, Vittorio and Stellato, Elvira and Carrafiello, Gianpaolo and Castorani, Giulia and Simeone, Annalisa and Preda, Lorenzo and Iannello, Giulio and Del Bue, Alessio and Tedoldi, Fabio and Al{\'i}, Marco and Sona, Diego and Papa, Sergio},
  journal   = {Medical Image Analysis},
  volume    = {74},
  pages     = {102216},
  year      = {2021},
  publisher = {Elsevier},
  doi       = {10.1016/j.media.2021.102216}
}
```

## Credits

This repository is a fork of [IIT-PAVIS/radiomics4covid19](https://github.com/IIT-PAVIS/radiomics4covid19), developed by [Muhammad Usman Akbar](https://github.com/muhamadusman) and [Jacopo Tessadori](https://github.com/jtessadori) at the PAVIS research line of the Istituto Italiano di Tecnologia (IIT).

## License

Released under the [MIT License](LICENSE.txt). Copyright (c) 2020 IIT PAVIS.
