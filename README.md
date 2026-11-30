<div align="center">

# 🪷 Mudra Lens
### Real-Time Bharatanatyam Asamyuta Hasta Recognition Engine

[![Live Demo](https://img.shields.io/badge/Demo-Live%20Application-orange?style=for-the-badge&logo=render&logoColor=white)](https://mudra-lens.onrender.com)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0078D4?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/mediapipe)
[![Dataset](https://img.shields.io/badge/Dataset-GitHub-blue?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jisharajr/Bharatanatyam-Mudra-Dataset)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<br/>

**Mudra Lens** is an AI-powered computer vision system engineered for the real-time detection, classification, and interpretation of classical Indian dance gestures (*Bharatanatyam Asamyuta Hastas*). By combining in-browser landmark detection with deep convolutional feature extraction (EfficientNetB0), Mudra Lens delivers high-confidence mudra identification along with traditional Sanskrit nomenclature and artistic interpretations.

[Explore Live App ↗](https://mudra-lens.onrender.com) • [Dataset ↗](https://github.com/jisharajr/Bharatanatyam-Mudra-Dataset) • [Report Issue](https://github.com/LalithSrinivas29/mudra-lens/issues) • [Reference Chart](#-mudra-taxonomy--reference-chart)

<br/>

<img src="static/demo_preview.jpg" alt="Mudra Lens Live Interface Preview" width="850" style="border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,0.3);"/>

*Live inference engine tracking a single-hand gesture (Mushti Mudra) with landmark mesh overlay, confidence distribution, and contextual usage.*

</div>

---

## 🌟 Key Features

- **⚡ Client-Side Landmark Tracking:** Uses MediaPipe Hand Tracking in WebAssembly/JS to process video streams locally at high FPS with zero server latency overhead.
- **🧠 Transfer-Learned EfficientNetB0:** Fine-tuned deep convolutional neural network trained on distinct Asamyuta Hasta classes for robust feature extraction across varying lighting, hand shapes, and skin tones.
- **🎯 Dynamic Spatial Hand Cropping:** Dynamically normalizes hand positioning and orientation via bounding-box extraction prior to model feed, significantly reducing background noise.
- **📊 Real-Time Temporal Smoothing:** Multi-frame prediction smoothing and Top-K class probability distributions for jitter-free real-time feedback.
- **📖 Classical Semantics Engine:** Dynamic linkage to historical *Abhinaya Darpana* treatises, providing literal translations, associated symbolism, and traditional dance applications.
- **🔒 Privacy-Preserving Execution:** Live video feeds remain in the user's browser; only normalized hand region crops are transmitted to the inference backend.

---

## 🏛️ Mudra Taxonomy & Reference Chart

The classifier recognizes the fundamental single-hand gestures (*Asamyuta Hastas*) documented in classical Natya texts:

<div align="center">
  <img src="static/mudras_chart.jpg" alt="Bharatanatyam Asamyuta Hasta Reference Chart" width="750" style="border-radius: 6px;"/>
  <p><i>Official 28-Mudra Reference Chart (Asamyuta Hastas)</i></p>
</div>

---

## 📊 Dataset & Training

The model was trained on the open-source **[Bharatanatyam Mudra Dataset](https://github.com/jisharajr/Bharatanatyam-Mudra-Dataset)** on GitHub:

- **Source Repository:** [jisharajr/Bharatanatyam-Mudra-Dataset](https://github.com/jisharajr/Bharatanatyam-Mudra-Dataset)
- **Scope:** Single-hand gesture classes (*Asamyukta Hastas*) collected across 15+ volunteers in controlled studio environments with diverse camera angles, distances, and lighting conditions.
- **Preprocessing & Augmentation:** Images resized to 224x224x3, augmented with subtle rotations, illumination shifts, and scaling, and passed through transfer-learned feature layers of **EfficientNetB0**.
- **Model Checkpoint:** The top validation checkpoint is stored and versioned via Git LFS at model/best_mudra_efficientnetb0_finetuned.keras.

---

## ⚙️ Architecture & Pipeline

`
┌─────────────────┐       ┌────────────────────────┐       ┌──────────────────────┐
│  Webcam Stream  │ ───>  │ MediaPipe Hands (JS)   │ ───>  │ Normalized Hand Crop │
│  (Client Side)  │       │ 21 3D Landmark Points  │       │ (224x224 RGB Frame)  │
└─────────────────┘       └────────────────────────┘       └──────────┬───────────┘
                                                                      │
                                                           POST /api/predict
                                                                      │
┌─────────────────────────┐       ┌────────────────────────┐          │
│ Live UI Presentation    │ <───  │ FastAPI Backend Engine │ <────────┘
│ Top-K, Meanings, Latency│       │ EfficientNetB0 (.keras)│
└─────────────────────────┘       └────────────────────────┘
`

1. **Capture & Tracking:** The browser video stream is ingested into MediaPipe's client-side neural pipeline to locate 21 hand landmarks.
2. **Preprocessing:** An aspect-ratio-preserved bounding box isolates the hand area, resized to 224x224x3.
3. **Inference:** The FastAPI backend loads the checkpoint (est_mudra_efficientnetb0_finetuned.keras), executing non-blocking asynchronous classification.
4. **Postprocessing:** Output logits pass through Softmax, returning confidence vectors, top ranking, and descriptive metadata.

---

## 🛠️ Tech Stack

| Domain | Technologies |
|---|---|
| **Deep Learning** | TensorFlow 2.x, Keras, EfficientNetB0 |
| **Computer Vision** | Google MediaPipe, Pillow, NumPy |
| **Dataset** | [Bharatanatyam Mudra Dataset (GitHub)](https://github.com/jisharajr/Bharatanatyam-Mudra-Dataset) |
| **Backend Service** | FastAPI, Uvicorn, Python 3.11 |
| **Frontend Client** | Modern Vanilla JavaScript (ES6+), HTML5 Canvas, CSS3 Dark Theme |
| **Cloud Deployment** | Render, Git LFS, Docker |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Git & Git LFS installed

### 1. Clone the Repository
`ash
git clone https://github.com/LalithSrinivas29/mudra-lens.git
cd mudra-lens
`

### 2. Pull Git LFS Model Weights
`ash
git lfs install
git lfs pull
`

### 3. Environment Setup
`ash
# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
`

### 4. Run Development Server
`ash
uvicorn app:app --reload --host 127.0.0.1 --port 8000
`
Open **[http://localhost:8000](http://localhost:8000)** in your browser.

---

## 📡 API Reference

### Health Check
GET /api/health
`json
{
  "status": "ok",
  "classes": 27
}
`

### Classify Hand Gesture
POST /api/predict

**Payload:** multipart/form-data with ile: <binary image>

**Response:**
`json
{
  "top": [
    { "label": "Mushti", "confidence": 0.9412 },
    { "label": "Mukula", "confidence": 0.0321 },
    { "label": "Kangula", "confidence": 0.0105 }
  ],
  "probs": [0.001, 0.941, ...],
  "latency_ms": 38.5
}
`

---

## 📄 License & Acknowledgements

- **Dataset:** Sourced from the **[Bharatanatyam Mudra Dataset](https://github.com/jisharajr/Bharatanatyam-Mudra-Dataset)** on GitHub.
- **Natya Shastra / Abhinaya Darpana:** Traditional definitions and semantic descriptions referenced from classical Indian aesthetic texts.
- **Code License:** Distributed under the **MIT License**.

---

<div align="center">
  <sub>Developed by <a href="https://github.com/LalithSrinivas29">Lalith Srinivas</a></sub>
</div>