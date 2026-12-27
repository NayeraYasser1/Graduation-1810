# AMN: Driver Safety Vision and Voice Prototypes

Early webcam and voice prototypes for AMN, our team's smart car assistant graduation project (2025 to 2026). I contributed to this part and to the mobile app.

## What is here

| File | What it does |
|---|---|
| `EAR.ipynb` | Warns a drowsy driver. It measures how open the eyes are from MediaPipe face landmarks and beeps after 20 frames below the limit. |
| `OD.ipynb` | Detects pedestrians with YOLOv8 and warns when one enters the lower 60% of the frame. |
| `first trial.py` | Detects a phone with YOLOv8 and gives a spoken warning after 30 seconds. It also counts phone use. |
| `voice_assistant_test.py` | Understands spoken commands such as "lock the car" or "SOS" and replies aloud. |
| `VA.ipynb` | An earlier voice assistant that can start the pedestrian detector. |
| `Object Detection.ipynb` | First object detection trials with SSD MobileNet and YOLOv5. |

## Run it

You need a webcam. The voice scripts also need a microphone and an internet connection.

```bash
pip install opencv-python mediapipe ultralytics numpy pyttsx3 SpeechRecognition gTTS pygame pyaudio keyboard
python "first trial.py"
python voice_assistant_test.py
```

Open the notebooks in Jupyter to run the others.

## Limits

- These are prototypes tested on a webcam, not in a moving car.
- The warning zone is a fixed part of the image, not a measured distance.
- The voice assistant gives spoken replies only. It is not connected to a real car.

## Author

Nayera El-Mahdy, [LinkedIn](https://www.linkedin.com/in/nayera-el-mahdy/)
