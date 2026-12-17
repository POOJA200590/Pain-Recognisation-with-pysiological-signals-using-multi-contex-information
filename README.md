# Pain Recognition with Physiological Signals Using Multi-Level Context Information

A deep learning approach for automatic pain recognition using physiological signals and multi-level context information. Evaluated on the **BioVid Heat Pain (Part A)** and **Emopain 2021** datasets, achieving up to **87.8% accuracy** in Leave-One-Subject-Out (LOSO) cross-validation.

## Project Structure
- `PainRecognition/Main.py` – Main execution script
- `PainRecognition/Attention.py` – Attention mechanism implementation
- `PainRecognition/Dataset/` – Coordinate and test data (`BioVid_coords.csv`, `testData.csv`)
- `PainRecognition/model/` – Saved training histories and model weights (`.hdf5` / `.pckl`)

## Note on Large Files
Due to GitHub's 25 MB browser upload limit, larger model weight files (such as `resnet_weights.hdf5`) are not stored directly in this repository.
