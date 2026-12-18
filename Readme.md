# Flask Image Recognition: Quality, CI & Security

> **Fork note:** forked from [Sachin-crypto/Flask_Image_Recognition](https://github.com/Sachin-crypto/Flask_Image_Recognition). The original app predicts hand-sign digits with a Keras model. This fork is where I modernized it and added a full quality, CI and security pipeline.

## What I added (Ayman Sarjeel Ahmed, Oct–Nov 2026)

**Modernization**
- Upgraded the app and dependencies to **Python 3.11 and Keras 3**
- Added docstrings and input validation; re-encoded `requirements.txt` for Linux CI

**Quality & CI**
- **GitHub Actions** pipeline running **Pylint** and **pytest** on every push
- **pre-commit** hooks for formatting and linting
- Unit, integration and acceptance tests (happy, sad and edge cases)

**Security (SonarQube Cloud)**
- Added a **SonarQube Cloud** scan workflow and scanner config
- Fixed the findings it reported:
  - Enabled **CSRF protection** with Flask-WTF (python:S4502)
  - Made Flask **debug mode opt-in** via `FLASK_DEBUG` (python:S4507)
- Hardened the CI workflows: install from wheels only and **pin the scan action to a commit SHA**

## Run locally

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

## Run the tests

```bash
pytest -v
```

---

*(Original README continues below.)*

# Hand Digit Image Recognition

This web app is made using Flask framework and is all about predicting the hand sign digit images based on the deep learning model trained using transfer learning.

![Python](https://img.shields.io/badge/python-8338ec)
![Keras](https://img.shields.io/badge/keras-219ebc)
![Numpy](https://img.shields.io/badge/numpy-ffafcc)
![Pillow](https://img.shields.io/badge/pillow-00bbf9)
![Flask](https://img.shields.io/badge/flask-f72585)
![Bootstrap](https://img.shields.io/badge/bootstrap-57cc99)

# Glimpse

https://user-images.githubusercontent.com/72191416/201943098-c8f5fd8b-ec7d-4e5d-883d-8b69109b946f.mp4

# Dependencies

- Flask
- TensorFlow (Keras)
- Numpy
- Pillow (PIL)

## UI Framework

- Bootstrap

# Get Started

Clone the repository in your project directory.

```commandline
git clone https://github.com/Sachin-crypto/Flask_Image_Recognition.git
```
OR

Download as **[ZIP](https://github.com/Sachin-crypto/Flask_Image_Recognition/archive/refs/heads/main.zip)** file and extract it in your project directory.

# Install Dependencies

Install the dependencies from the **requirements.txt** file.

```commandline
pip install -r requirements.txt
```

# Run

**cd** into the current directory and run the script.

```commandline
flask --app app.py run --debug
```
Click [here](https://geekpython.in/run-flask-app-from-the-command-line-in-windows) to get the detailed guide on running the Flask app from the command line.

# Test

- Choose an image from the test images folder.
- You will see a preview of the uploaded image.
- Click on **Submit** button and see the magic.
