# Emotion Detector — Final Project

## Description

A Flask web application that detects emotions in text using the Watson NLP
EmotionPredict service (IBM Skills Network). The user enters a statement in
the web interface and the application returns the scores for anger, disgust,
fear, joy and sadness, together with the dominant emotion.

This is the final project for **Build & Deploy AI Applications with Python
& Flask** (Course 8 of the IBM Full Stack Software Developer Professional
Certificate).

## Project structure

```text
.
|-- EmotionDetection/
|   |-- __init__.py
|   `-- emotion_detection.py   # emotion_detector() using Watson NLP
|-- static/
|   `-- mywebscript.js
|-- templates/
|   `-- index.html
|-- test_emotion_detection.py  # unit tests for the five emotions
|-- server.py                  # Flask server (port 5000)
|-- 6b_deployment_test.png    # screenshot: valid input, deployed app
`-- 7c_error_handling_interface.png  # screenshot: blank input, error message
```

## Installation

```bash
python3 -m pip install requests flask
```

## Running the application

```bash
python3 server.py
```

Open http://localhost:5000/ in a browser, enter a statement and click **Run**.

## Verified results

- `emotion_detector('I think I am having fun')` returns joy `0.876574` and
dominant emotion `joy`.
- A blank input returns `Invalid text! Please try again!`.
- Unit tests: all 5 tests pass (`python3 -m unittest test_emotion_detection`).
- Static code analysis: `python3 -m pylint server.py` rates the code 10.00/10.

## Screenshots

- `6b_deployment_test.png` — deployed Flask application with a valid input.
- `7c_error_handling_interface.png` — error handling with a blank input.
