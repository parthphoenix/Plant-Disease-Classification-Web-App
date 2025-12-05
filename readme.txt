🌱 Plant Disease Prediction using Deep Learning

A Streamlit-based web application that uses a Convolutional Neural Network (CNN) to classify plant leaf diseases across 38 categories. The model predicts diseases from uploaded images and provides instant results, helping support agriculture, research, and automation.

🚀 Features

🔍 Image Classification using a trained TensorFlow CNN model

🖼️ Upload leaf images (JPG/PNG) for real-time disease prediction

🎯 38 plant disease classes supported

⚙️ Dockerized for easy deployment

🧩 Clean and modular code structure

🌐 Web UI built using Streamlit

🧠 Model Overview

The project uses a custom-trained CNN model saved as:

trained_model/plant_disease_prediction_model.h5


Class labels are loaded from:

class_indices.json


The app performs:
✔ Image loading
✔ Resizing to 224×224
✔ Normalization
✔ Prediction using the loaded model

📁 Project Structure
📦 plant-disease-prediction
│
├── main.py                     # Streamlit application
├── requirements.txt            # Python dependencies
├── Dockerfile                  # Docker configuration
├── class_indices.json          # Class name mapping
├── config.toml                 # Streamlit server config
├── credentials.toml            # Streamlit credentials
├── trained_model/
│      └── plant_disease_prediction_model.h5
└── README.md

🖥️ How It Works
1️⃣ Upload an image

Users upload a plant leaf image (JPG/JPEG/PNG).

2️⃣ Preprocessing

The image is resized to 224×224, converted to an array, normalized, and passed to the model.

3️⃣ Prediction

The model predicts the disease class and displays the result instantly.

▶️ Running the App Locally
1. Install Dependencies
pip install -r requirements.txt

2. Run Streamlit App
streamlit run main.py

🐳 Running with Docker
1. Build the Docker Image
docker build -t plant-disease-prediction .

2. Run the Container
docker run -p 80:80 plant-disease-prediction


Your app will be available at:
👉 http://localhost

📦 Requirements

See requirements.txt:

numpy==1.26.3
streamlit==1.30.0
tensorflow==2.15.0.post1


