# Dataset manifest

`image_manifest.csv` records the 5,000 labeled JPEGs used in the notebook. Each row includes the original filename, dataset split, class label, image dimensions, format, color mode, and SHA-256 hash.

| Split | Image indices per class | Total images |
| --- | --- | ---: |
| Train | 0–999 | 2,000 |
| Validation | 1000–1499 | 1,000 |
| Test | 1500–2499 | 2,000 |

To train the models, follow the [project README](../README.md) to download the JPEG archive.
