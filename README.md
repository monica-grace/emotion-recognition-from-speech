# Emotion Recognition from Speech

Speech emotion recognition using a fine-tuned **Wav2Vec2** transformer on the
**RAVDESS** dataset. The notebook walks through loading audio, feature
extraction, model fine-tuning, evaluation, and inference on recorded clips.

## Overview

- **Model:** `Wav2Vec2` (Hugging Face `transformers`) fine-tuned for audio classification
- **Dataset:** [RAVDESS](https://zenodo.org/record/1188976) — Ryerson Audio-Visual Database of Emotional Speech and Song
- **Framework:** PyTorch
- **Audio processing:** `librosa` / `soundfile`
- **Metrics:** accuracy, precision/recall/F1, confusion matrix, ROC curves

## Repository contents

| File | Description |
|------|-------------|
| `emotion_recognition_from_speech.ipynb` | End-to-end training & evaluation notebook |
| `requirements.txt` | Python dependencies |

## Getting started

The notebook was developed in **Google Colab** (it uses `google.colab` helpers
for file upload and audio recording). You can run it on Colab directly, or
locally in Jupyter.

### Run on Google Colab (recommended)

1. Upload `emotion_recognition_from_speech.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Set the runtime to **GPU** (`Runtime → Change runtime type → GPU`).
3. Run the cells top to bottom. You'll be prompted to upload the RAVDESS audio data.

### Run locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook emotion_recognition_from_speech.ipynb
```

> The Colab-specific cells (`from google.colab import files/output`) won't run
> outside Colab — skip or adapt them when running locally.

## Dataset

Download RAVDESS from [Zenodo](https://zenodo.org/record/1188976). The speech
audio archive (`Audio_Speech_Actors_01-24.zip`) is sufficient for this notebook.
Datasets and trained weights are intentionally excluded from version control
(see `.gitignore`).

## License

Released under the [MIT License](LICENSE).
