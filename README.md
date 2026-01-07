Real-Time Face Emotion Analysis
A real-time computer vision application that analyzes facial expressions from a webcam feed and predicts human emotions live on screen.
The system combines face detection with an emotion inference pipeline and overlays results directly onto the video stream.

📌 Project Overview
This project captures live video from a webcam, detects faces in each frame, and estimates emotional states such as happiness, sadness, anger, surprise, and neutrality.
The goal is to demonstrate how modern AI models can be integrated with computer vision to interpret human affect in real time.
The application is designed for experimentation, demos, and learning purposes in the areas of computer vision, deep learning, and human–computer interaction.

✨ Features
Live webcam feed using OpenCV
Real-time face detection
Emotion classification from facial cues
Visual overlays displaying detected emotions
Smooth frame processing with FPS monitoring
Screenshot capture with emotion overlays

🧠 Technologies Used
Python
OpenCV
MediaPipe (face detection / landmarks)
Hugging Face Transformers (emotion inference)
NumPy

▶️ How It Works
Webcam frames are captured in real time
Faces are detected from each frame
Facial regions are analyzed for expression patterns
An emotion model predicts the dominant emotion
The result is drawn as an overlay on the video stream

🚀 Getting Started (Windows)
1. Create a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

2. Install dependencies
python -m pip install -r requirements.txt

3. Run the application
python main.py

🎮 Controls
Key	Action
S	Save a screenshot with emotion overlay
Q	Quit the application
📁 Project Structure
├── main.py
├── face_detector.py
├── emotion_model.py
├── overlay_utils.py
├── assets/
├── requirements.txt
└── README.md

⚠️ Notes
Internet access is required on first run to download the emotion model
Ensure camera permissions are enabled
Close other applications using the webcam
Emotion predictions are estimations and may vary with lighting and camera quality

👤 Author
Developed by Devanand B
B.Tech CSE Student

📜 License

This project is released under the MIT License for educational and demonstration use
