# Mudra Lens: Bharatanatyam Asamyuta Hasta Classifier

> 🌐 **Live Demo:** [mudra-lens.onrender.com](https://mudra-lens.onrender.com)

Web app for the CSE4006 project. Classifies hand mudras from a **live webcam** or an **uploaded image** using deep learning and computer vision.

- **Model:** EfficientNetB0 (fine-tuned), 27 classes, 224x224 input
- **Backend:** FastAPI + TensorFlow (pp.py), serves /api/predict
- **Frontend:** static/index.html, plain HTML/CSS/JS with client-side MediaPipe hand tracking

---

## 🪷 Mudra Reference Chart

Below is the reference chart of the 28 Bharatanatyam Asamyuta Hasta (single-hand gestures):

<p align="center">
  <img src="static/mudras_chart.jpg" alt="Bharatanatyam Asamyuta Hasta Mudras" width="700"/>
</p>

---

## 🚀 Deployment

The project is deployed on **Render** as a web service over HTTPS (allowing browser webcam permissions):
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn app:app --host 0.0.0.0 --port $PORT`

---

## 💻 Run Locally

`ash
# Clone the repository
git clone https://github.com/LalithSrinivas29/mudra-lens.git
cd mudra-lens

# Set up virtual environment
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the app
uvicorn app:app --reload --port 8000
`

Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## 📁 Repository Structure

| File | Purpose |
|---|---|
| pp.py | FastAPI server, model loading, preprocessing, /api/predict |
| classes.json | Class names (in model output order), meanings, and usage text |
| static/index.html | Interactive web interface and MediaPipe hand detection |
| static/mudras_chart.jpg | Mudra reference chart |
| model/best_mudra_efficientnetb0_finetuned.keras | Trained checkpoint (tracked with Git LFS) |
| Dockerfile | Container specification |
| equirements.txt | Python dependencies |

---

## 📝 Notes

- classes.json order matches training order (alphabetical folder order).
- The "Auto-crop to hand" toggle in the UI crops a square around the detected hand before classification for improved accuracy.