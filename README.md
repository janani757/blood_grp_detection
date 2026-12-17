# Blood Group Detection Using Deep Learning

A web-based Blood Group Detection system developed using Deep Learning and Computer Vision techniques. The application analyzes fingerprint images and predicts one of the eight blood groups through a trained deep learning model.

## Features

- User Registration and Login
- Fingerprint Image Upload
- Deep Learning-Based Blood Group Prediction
- Prediction Confidence Score
- Image Processing using OpenCV
- Document Scanning
- Prediction History
- User Feedback and Prediction Correction
- Statistics and Analytics Dashboard
- REST API using FastAPI

## Supported Blood Groups

- A+
- A-
- B+
- B-
- AB+
- AB-
- O+
- O-

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Deep Learning | TensorFlow, Keras |
| Image Processing | OpenCV, Pillow, NumPy |
| Machine Learning | Scikit-learn, SciPy |
| Frontend | HTML, CSS, JavaScript, Jinja2 |
| Database | MongoDB, PyMongo |
| API Server | Uvicorn |

## Project Structure

```text
blood_grp_detection/
│
├── main.py
├── ensemble_predict.py
├── requirements.txt
├── blood_model.h5
│
├── models/
├── modules/
│   ├── mongodb_database.py
│   ├── predict.py
│   ├── simple_advanced_predictor.py
│   └── train.py
│
├── templates/
├── static/
└── dataset/
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/janani757/blood_grp_detection.git
cd blood_grp_detection
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Database

The project currently uses MongoDB. Configure the MongoDB connection settings using the environment variables described in `MONGODB_SETUP.md`.

### 5. Run the Application

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Open in your browser:

```text
http://127.0.0.1:8000
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Login page |
| GET | `/signup` | Registration page |
| POST | `/signup` | Register a user |
| POST | `/login` | Authenticate user |
| GET | `/dashboard` | Detection dashboard |
| POST | `/predict` | Predict blood group |
| POST | `/scan-document` | Scan a document |
| POST | `/feedback` | Submit prediction feedback |
| GET | `/history` | View prediction history |
| GET | `/stats` | View system statistics |
| GET | `/health` | Check application health |

## Disclaimer

This project is developed for academic and research purposes only. Fingerprint-based blood group prediction is not a clinically validated method for determining blood type. Do not use its predictions for blood transfusion, medical diagnosis, or treatment decisions. Always confirm blood type through an accredited laboratory test.

## Author

**Janani K**

GitHub: [@janani757](https://github.com/janani757)
