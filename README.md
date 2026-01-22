# Plant Disease Classification Using Vision Transformer

An evaluation of Vision Transformer (ViT) for plant disease classification on the PlantSeg dataset.

## Project Overview

This project implements a Vision Transformer (ViT) model for classifying plant diseases using the PlantSeg dataset, a large-scale real-world plant disease dataset containing 11,458 images across 35 plant species and 252 disease categories.

## Project Structure
```
plant-disease-vit/
├── configs/              # Configuration files
├── data/                 # Dataset (raw & processed)
├── notebooks/            # Jupyter notebooks
├── src/                  # Source code
├── models/               # Saved model checkpoints
├── outputs/              # Results, figures, logs
└── docs/                 # Documentation
```

## Dataset

**PlantSeg Dataset (2024)**
- Source: https://zenodo.org/records/13762907
- Images: 11,458
- Classes: 252 disease categories
- Plants: 35 species

## Installation
```bash
git clone https://github.com/maliciit-sys/plant-disease-vit.git
cd plant-disease-vit
pip install -r requirements.txt
```

## Author

GitHub: [maliciit-sys](https://github.com/maliciit-sys)

## License

MIT License
