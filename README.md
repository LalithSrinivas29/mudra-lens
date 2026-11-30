---
title: Mudra Lens
emoji: 🪷
colorFrom: red
colorTo: yellow
sdk: docker
app_port: 7860
pinned: false
---

# Mudra Lens: Bharatanatyam Asamyuta Hasta Classifier

Web app for the CSE4006 project. Classifies a hand mudra from a **live webcam** or an **uploaded image**.

- **Model:** EfficientNetB0 (fine-tuned), 27 classes, 224x224 input, trained in the Kaggle notebook
- **Backend:** FastAPI + TensorFlow (`app.py`), serves `/api/predict`
- **Frontend:** `static/index.html`, plain HTML/CSS/JS. Hand tracking (MediaPipe) runs in the browser, so the server only runs the classifier

## 1. Get the model file

In your Kaggle notebook, the best checkpoint is saved as `best_mudra_efficientnetb0_finetuned.keras`
(Output tab -> download). Put it here:

```
model/best_mudra_efficientnetb0_finetuned.keras
```

Optional: shrink it (drops optimizer state) by running this in the notebook first:

```python
best_model = keras.models.load_model("best_mudra_efficientnetb0_finetuned.keras")
best_model.save("mudra_model.keras", include_optimizer=False)
```
then use `mudra_model.keras` and set `MODEL_PATH=model/mudra_model.keras`.

## 2. Run locally (WSL / Linux / macOS)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

Open http://localhost:8000. The browser allows the camera on `localhost` without HTTPS.
The server must use the same TensorFlow version as the notebook (2.20.0, pinned in `requirements.txt`).

## 3. Deploy free on Hugging Face Spaces

1. Create a new Space -> SDK **Docker** -> blank template.
2. Push this folder to the Space repo. The `.keras` file is over 10 MB, so track it with Git LFS:
   `git lfs install && git lfs track "*.keras"`.
3. The Space builds from the `Dockerfile` and serves on port 7860 over HTTPS, which the webcam needs.

## Files

| File | Purpose |
|---|---|
| `app.py` | FastAPI server, model loading, preprocessing, `/api/predict` |
| `classes.json` | Class names (in model output order), meanings, usage text |
| `static/index.html` | The whole UI |
| `Dockerfile` | For Hugging Face Spaces / any container host |

## Notes

- `classes.json` order **must** match training order (alphabetical folder order, as printed in the notebook). If you retrain with different classes, update it.
- The meanings in `classes.json` are brief summaries; check them against *Abhinaya Darpana* or your guide before the demo.
- The "Auto-crop to hand" toggle crops a square around the detected hand before classifying. Compare it on and off with your own photos and keep whichever works better for your dataset's framing.
