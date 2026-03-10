# Agri Guide – Intelligent Agriculture Advisory System

## Project Overview

Agri Guide is a web-based agricultural advisory platform that helps farmers make informed farming decisions using Machine Learning and Deep Learning.
The system provides crop recommendations, fertilizer advice, plant disease detection, and chatbot-based support.

---

## Features

### Crop Recommendation

Suggests the most suitable crop based on soil parameters such as:

* Nitrogen (N)
* Phosphorus (P)
* Potassium (K)
* pH
* Temperature
* Humidity
* Rainfall

### Fertilizer Advisory

Provides fertilizer suggestions by comparing soil nutrient values with recommended crop nutrient requirements.

### Plant Disease Detection

Uses a deep learning model (ResNet) to detect plant diseases from leaf images.

### Chatbot Support

An NLP-based chatbot answers common agricultural questions and provides farming guidance.

---

## Technologies Used

| Technology              | Purpose                 |
| ----------------------- | ----------------------- |
| Python                  | Backend development     |
| Flask                   | Web framework           |
| XGBoost                 | Crop prediction model   |
| ResNet CNN              | Plant disease detection |
| NLTK                    | Chatbot NLP processing  |
| HTML/CSS                | User interface          |

---

## System Architecture

The system contains the following components:

1. User Interface
2. Flask Backend
3. Crop Recommendation Module
4. Fertilizer Advisory Module
5. Plant Disease Detection Module
6. Chatbot Module
7. Knowledge Base

Architecture diagram is available in:

```
docs/architecture.png
```

---

## Project Structure

```
AgriGuide/
│
├── src/
│   ├── Chatbot/
│   ├── Crop_Recommendation/
│   ├── Plant_Disease/
│   ├── app.py
│   └── config.py
│
├── docs/
│   ├── Base Paper.pdf
│   ├── relatedpdfs.pdf
│   └── PPT
│
├── README.md
├── requirements.txt
├── demo_video_link.txt
├── architecture.png
└── setup_instructions.md
```

---

## Installation & Setup

### Step 1 – Clone Repository

```
git clone <https://github.com/Dhatri-tatavarthi36/AgriGuide-AI-Farming-Assistant.git>
```

### Step 2 – Install Dependencies

```
pip install -r requirements.txt
```

### Step 3 – Run the Application

```
python src/app.py
```

---

## Datasets Used

* Crop Recommendation Dataset
* Plant Disease Image Dataset
* Soil Nutrient Data

---

## Demo Video

Demo video link is provided in:

```
demo_video_link.txt
```

---

## Authors

Dhatri Tatavarthi, 
Vamsi Priya K,
S Ashritha, 
S R Thrisha

