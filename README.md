# Anemia and Cataract Detection Using Deep Learning

A Flask-based web application that uses deep learning models to analyze ocular images for preliminary anemia and cataract classification.

## Overview

This project combines computer vision, deep learning, and web development to build an image-based screening application. Users can register, log in, upload ocular images, and receive model-generated classification results.

The application uses separate trained models for anemia and cataract detection and displays results with confidence scores and general health guidance.

## Features

- User registration and login system
- Secure password hashing
- Anemia classification from ocular images
- Cataract classification from ocular images
- Image upload and validation
- Prediction results with confidence scores
- General precautions and preventive guidance
- Flask-based web interface
- SQLite database for user information

## Technologies Used

**Programming Language**
- Python

**Machine Learning and Deep Learning**
- TensorFlow
- Keras
- MobileNetV3
- EfficientNet
- NumPy

**Image Processing**
- Pillow (PIL)

**Backend and Web Development**
- Flask
- HTML
- CSS
- JavaScript

**Database**
- SQLite

## Deep Learning Models

The application uses two separate model pipelines:

| Detection Task | Model Pipeline | Classification |
|---|---|---|
| Anemia Detection | MobileNetV3 preprocessing pipeline | Anemia / No Anemia |
| Cataract Detection | EfficientNet preprocessing pipeline | Normal / Cataract |

Both models process uploaded images resized to 224 × 224 pixels.

## Project Structure

```text
Project-Anemia-and-Cataract/
│
├── app.py
├── project_config.py
├── requirements.txt
├── Dockerfile
│
├── models/
│   ├── anemia_model_best.keras
│   └── efficientnet_cataract_best.keras
│
├── instance/
│   └── users.db
│
├── static/
│   └── uploads/
│
└── templates/
    ├── index.html
    ├── login.html
    ├── register.html
    ├── dashboard.html
    ├── anemia.html
    ├── cataract.html
    └── result.html
```

*The model filenames above are the expected filenames configured in the application. Use the actual filenames present in your models folder.*

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/abhishekkothawade-08/Project-Anemai-and-Catatract---main.git
cd Project-Anemai-and-Catatract---main
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the secret key

Set a secure Flask secret key using the `MEDISCAN_SECRET_KEY` environment variable before running the application.

### 5. Add trained models

Place the required trained model files inside the `models/` directory using the filenames configured in `project_config.py`.

### 6. Run the application

```bash
python app.py
```

Open the application at:

```text
http://localhost:5000
```

## Application Workflow

1. Register a new user account.
2. Log in to the application.
3. Open the anemia or cataract detection section.
4. Upload an appropriate ocular image.
5. The corresponding deep learning model processes the image.
6. View the predicted classification and confidence score.

## Important Disclaimer

This project is developed for academic and educational purposes. Its predictions are experimental and should not be considered a medical diagnosis. Users should consult qualified healthcare professionals for medical evaluation and confirmation.

## Project Contributor

**Abhishek Mahendra Kothawade**

Developed as part of a collaborative academic group project.

---

**Repository:** [Project Anemia and Cataract Detection](https://github.com/abhishekkothawade-08/Project-Anemai-and-Catatract---main)
