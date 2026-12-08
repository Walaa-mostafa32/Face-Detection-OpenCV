# Face-Detection-OpenCV

## Project Description
A simple real-time face detection project built using Python and OpenCV.

The project uses a webcam to detect human faces and draws green rectangles around detected faces. It also displays the total number of detected faces in real time.

## Technologies Used
- Python
- OpenCV
- Haar Cascade Classifier

## Features
- Real-time face detection using a webcam.
- Face detection using Haar Cascade.
- Displays rectangles around detected faces.
- Shows the number of detected faces.
- Press `Q` to exit the application.

## Installation

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Face-Detection-OpenCV.git
```

2. Install the required library:

```bash
pip install -r requirements.txt
```

## How to Run

```bash
python face_detection.py
```

Make sure your webcam is connected and accessible.

## How It Works
1. Opens the webcam using OpenCV.
2. Converts each frame into grayscale.
3. Detects faces using Haar Cascade.
4. Draws rectangles around detected faces.
5. Displays the number of detected faces.
