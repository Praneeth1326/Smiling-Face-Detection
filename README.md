# Smiling-Face-Detection
Auto Selfie on Smile Detection

This project automatically takes a selfie when it detects a smile using MediaPipe Face Mesh and OpenCV.
A camera feed is analyzed in real-time, and when the distance between the mouth corner landmarks increases (indicating a smile), a selfie is saved and a shutter sound is played.

📂 Project Structure
.
├── auto_selfie.py             # Main script
├── clicksound.mp3             # Camera shutter sound file (add your own)
└── README.md                  # Documentation

⚙️ Requirements

Python 3.7+

OpenCV

MediaPipe

winsound (works on Windows only; for Linux/Mac you can use playsound)

Install dependencies:

pip install opencv-python mediapipe

▶️ Steps to Run

Clone the repository

git clone https://github.com/your-username/auto-selfie.git
cd auto-selfie


Add the sound file

Place a clicksound.mp3 file in the project folder.
(You can use any camera shutter sound.)

Run the script

python auto_selfie.py


How it works

Webcam opens in a window.

Smile is detected by measuring the distance between mouth corner landmarks (43 & 287).

If the distance is greater than 90, a selfie is captured and saved as selfie.png.

A shutter sound is played after each capture.

Press Esc to exit.

🛠️ Notes

You can tweak the smile detection threshold in:

if dist > 90:


Change the filename if you want to save multiple selfies instead of overwriting.

For non-Windows systems, replace winsound with:

pip install playsound


and update the code to use playsound("clicksound.mp3").
