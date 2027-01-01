# 🛰️ Space Debris Detection and Analysis

An AI-powered application for detecting and analyzing space debris in images and videos using deep learning and machine learning. The application provides an interactive interface built with Streamlit for identifying potential space objects and analyzing detection results.

## 🚀 Live Application

**[Space Debris Detection – Try the Live Application](https://spacedebrispro.streamlit.app/)**

## ✨ Features

- **Image Detection:** Upload images to detect and identify space debris.
- **Video Detection:** Analyze uploaded videos for detecting space objects.
- **Real-Time Webcam Detection:** Use browser-based webcam streaming through WebRTC.
- **YOLO-Based Object Detection:** Uses trained YOLO models for identifying space objects.
- **Machine Learning Integration:** Incorporates a Random Forest model for additional analysis.
- **Interactive Dashboard:** Streamlit-based interface for uploading media and viewing detection results.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Deep Learning:** YOLOv8
- **Machine Learning:** Random Forest
- **Web Framework:** Streamlit
- **Computer Vision:** OpenCV
- **Webcam Streaming:** WebRTC
- **Model Training:** Google Colab
- **Model Formats:** PyTorch (`.pt`), Pickle (`.pkl`)

## 📂 Project Structure

```text
Space-Debris-Detection/
│
├── app.py
├── requirements.txt
├── packages.txt
├── best.pt
├── best3.pt
├── random_forest_model.pkl
│
├── training/
│   └── yolov8_training.ipynb
│
├── .gitignore
└── README.md
```

## 🧠 Model Training

The YOLOv8s object detection model was trained using Google Colab.

**Training Configuration:**

| Parameter | Value |
|---|---|
| Model | YOLOv8s |
| Epochs | 50 |
| Image Size | 640 × 640 |
| Batch Size | 10 |
| Framework | Ultralytics YOLOv8 |
| Training Platform | Google Colab |

The training notebook is available in the `training/` directory.

**Dataset:** The training dataset is referenced through the `data.yaml` configuration file and is not included in this repository.

## 💻 Run Locally

### Prerequisites

- Python 3.11
- pip package manager
- Git

### Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd Space-Debris-Detection
```

**2. Install dependencies**

```bash
python -m pip install -r requirements.txt
```

**3. Run the Streamlit application**

```bash
python -m streamlit run app.py
```

**4. Open the application**

Visit:

```text
http://localhost:8501
```

## 📦 Required Model Files

Ensure the following trained model files are present in the project root directory:

- `best.pt` – Trained YOLO object detection model.
- `best3.pt` – Additional trained YOLO model.
- `random_forest_model.pkl` – Serialized Random Forest model.

## 📷 Webcam Detection

The webcam detection feature uses browser-based WebRTC technology.

To use this feature:

1. Open the deployed application using its HTTPS URL.
2. Navigate to the webcam detection section.
3. Allow camera permissions when prompted.
4. Start the webcam stream to perform detection.

If WebRTC connectivity issues occur due to network restrictions, Cloudflare TURN credentials can be configured through Streamlit Secrets.

**Note:** Never commit API tokens or private credentials to the GitHub repository.

## 🎯 Project Objective

The primary objective of this project is to develop an AI-powered system that can assist in detecting and analyzing space debris using computer vision and machine learning techniques.

By combining deep learning-based object detection with machine learning models, the application provides an interactive platform for exploring automated space object detection and analysis.

---

**Developed using Python, YOLOv8, Random Forest, OpenCV and Streamlit.**