# Setup Instructions

## 1. Install Anaconda
Download and install Anaconda from the official website:

https://www.anaconda.com/products/individual

---

## 2. Open Anaconda Navigator
After installation, open **Anaconda Navigator**.

---

## 3. Create a New Environment
Create a new environment for the project.

- **Environment Name:** agriguide  
- **Python Version:** 3.8

---

## 4. Open Terminal

In **Anaconda Navigator**:

Click ▶ (Play Button) next to the environment → **Open Terminal**

---

## 5. Install Required Dependencies

Run the following commands **one by one in the terminal.**

### Install TensorFlow and Keras

```bash
pip install tensorflow==2.11.1
pip install keras==2.11.0
```

### Install Machine Learning Libraries

```bash
conda install -c anaconda scikit-learn
pip install numpy==1.21.1
pip install scikit-learn==0.23.2
```

### Install Computer Vision Libraries

```bash
pip install opencv-python
conda install -c anaconda scikit-image
```

### Install Deep Learning Libraries

```bash
pip install torch==2.0.1
pip install torchvision==0.15.2
```

### Install Web Framework

```bash
conda install -c anaconda flask
pip install flask==2.3.2
pip install werkzeug==2.3.7
```

### Install Data Processing Libraries

```bash
pip install pandas
```

### Install NLP Libraries

```bash
pip install textblob
pip install nltk
```

After installing NLTK, run Python and execute:

```python
import nltk
nltk.download('punkt_tab')
```

### Install Voice and Database Libraries

```bash
pip install pyttsx3
pip install pymysql==1.1.0
pip install mysqlclient==2.2.4
```

### Install Django (If Required)

```bash
pip install django==3.1.7
```

---

## 6. Run the Application

Navigate to the project directory and run:

```bash
python src/app.py
```

---

## 7. Open the Application

Open a browser and go to:

```
http://127.0.0.1:8000/
```

---

## 8. Notes

- Ensure all dependencies are installed successfully.
- If any package fails, reinstall using **pip** or **conda**.
- Make sure the trained models (`.pkl` and `.pth`) are present in their respective folders.