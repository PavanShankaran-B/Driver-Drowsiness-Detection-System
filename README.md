Driver Drowsiness Detection System

Overview
This project detects driver fatigue in real time using computer vision. 
It monitors eye closure, yawning, blink rate, and head tilt using facial landmarks and alerts the driver with voice notifications.

Technologies Used
- Python
- OpenCV
- MediaPipe
- NumPy
- SciPy

Features
- Real-time webcam monitoring
- Eye Aspect Ratio (EAR) for eye closure detection
- Mouth Aspect Ratio (MAR) for yawning detection
- Head tilt detection
- Voice alerts for drowsiness
- Event logging using CSV

How It Works
1. Webcam captures live video.
2. MediaPipe Face Mesh detects facial landmarks.
3. EAR and MAR values are calculated.
4. If thresholds are crossed, the system triggers a voice alert.

Run the Project

Install dependencies:

```bash
pip install opencv-python mediapipe numpy scipy
