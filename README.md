# PyTorch Speech Command Classifier

This repository contains a PyTorch-based speech command classification project for recognizing short spoken commands from audio data.

The project is organized for experimentation and iteration, with training and evaluation code under the `src` folder and exploratory work in the notebooks.

## Project overview

- Build a machine learning model to classify spoken commands
- Use PyTorch for model training and evaluation
- Work with processed audio datasets and notebook-based experiments
- Keep results and experiments organized in dedicated folders

## Repository structure

```text
.
├── data/
│   ├── processed/
│   └── raw/
├── notebooks/
│   └── 01_experiment.ipynb
├── results/
├── src/
│   ├── dataset.py
│   ├── evaluate.py
│   ├── model.py
│   ├── train.py
│   └── __init__.py
├── .gitignore
├── pytorchspeech.ipynb
├── README.md
├── requirements.txt
└── .venv/
```

## Setup

1. Create and activate a Python environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Place your raw audio dataset in `data/raw` and processed data in `data/processed`.

## Training

The training pipeline is intended to live in `src/train.py` and can be run from the project root:

```bash
python src/train.py
```

## Evaluation

Model evaluation can be performed using the logic in `src/evaluate.py`.

```bash
python src/evaluate.py
```

## Notebook workflow

Use the notebook files in the project for:

- exploratory analysis
- feature inspection
- model experimentation
- validation and result review

## Notes

This project is a starter template and can be expanded to support:

- MFCC feature extraction
- spectrogram preprocessing
- CNN or RNN model architectures
- train/validation/test splits
- confusion matrix and classification metrics

## License

This project currently does not include a license file. If you plan to share or publish it publicly, add an appropriate open-source license such as MIT or Apache 2.0.

## GitHub visibility

Because this file is located at the repository root and named `README.md`, GitHub will display it automatically on the repository landing page.
