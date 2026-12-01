# Practical Lab 3 — Dogs vs. Cats Classification

**Ved Vishal Patel · CSCN8010**

This lab compares a small CNN trained from scratch with ImageNet-pretrained VGG16. The Jupyter notebook explains the dataset, training and best-checkpoint selection, then compares the models on the same held-out test images.

## Run the notebook

1. In a Python 3.12 environment, run `python -m pip install -r requirements.txt`.
2. Download the labeled [Kaggle Dogs vs. Cats dataset](https://www.kaggle.com/competitions/dogs-vs-cats/data) and put its inner `train.zip` at `data/train.zip`. You can also extract the labeled JPEGs to `data/train/`. For a ZIP at another location, set the `DOGS_CATS_ZIP` environment variable before starting your kernel.
3. Open `Practical_Lab_3_Dogs_vs_Cats.ipynb` from the project folder in VS Code or Jupyter and choose **Run All**. VGG16 needs internet access on the first run to download the ImageNet weights.

For the recorded run, the image archive came from the [Kaggle mirror](https://www.kaggle.com/datasets/pushpakhinglaspure/cats-vs-dogs). The notebook indexes the labeled files by their original names and applies the [course’s prescribed split](https://github.com/CSCN8010/CSCN8010/blob/main/dl_class_notebooks/05A_asirra_the_dogs_vs_cats_dataset.ipynb), regardless of the mirror’s folder layout.

| Split | Image indices per class | Total |
| --- | --- | ---: |
| Train | 0–999 | 2,000 |
| Validation | 1000–1499 | 1,000 |
| Test | 1500–2499 | 2,000 |

The notebook recreates its saved weights in `checkpoints/`. This repository contains the notebook and setup files.

## Recorded test results

| Best checkpoint | Accuracy | Macro F1 | Average precision for dogs |
| --- | ---: | ---: | ---: |
| Vanilla CNN | 62.3% | 0.623 | 0.686 |
| Fine-tuned VGG16 | 90.2% | 0.902 | 0.971 |

The notebook includes the recorded plots, class reports, confusion matrices, precision–recall curves, and analysis of specific prediction errors.
