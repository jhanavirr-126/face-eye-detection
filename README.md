# Real-Time Face and Eye Detection System
> Computer vision system for real-time face and eye detection using OpenCV and Haar Cascade classifiers.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## Overview

This project implements a real-time face and eye detection system using a live webcam feed. It uses OpenCV's pre-trained Haar Cascade classifiers to detect faces and eyes frame-by-frame, draws bounding boxes around detections, and displays a live count of faces on screen — simulating a basic surveillance-style monitoring system.

---

## Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.10 | Core language |
| OpenCV | Image processing and detection |
| Haar Cascade Classifiers | Pre-trained face and eye detection models |
| NumPy | Frame array manipulation |

---

## Features

- **Real-time face detection** — processes each webcam frame using Haar Cascade classifier
- **Eye detection** — detects eyes within each identified face region
- **Bounding box visualization** — draws labelled rectangles around detected faces and eyes
- **Live face count display** — overlays current face count on the video feed in real time
- **Graceful exit** — press `Q` to quit cleanly

---

## How It Works

1. Webcam feed is captured frame-by-frame using `cv2.VideoCapture`
2. Each frame is converted to grayscale for efficient detection
3. `CascadeClassifier` detects face regions using pre-trained XML models
4. Within each face region, eye detection is applied
5. Bounding boxes and labels are drawn using `cv2.rectangle` and `cv2.putText`
6. Live face count is displayed on the top-left corner of the feed

---

## Project Structure

```
face-eye-detection/
│
├── face_eye_detection.py          # Main detection script
├── haarcascade_frontalface_default.xml   # Face classifier (OpenCV built-in)
├── haarcascade_eye.xml            # Eye classifier (OpenCV built-in)
└── README.md
```

---

## How to Run

```bash
# Clone the repo
git clone https://github.com/jhanavirr-126/face-eye-detection.git
cd face-eye-detection

# Install dependency
pip install opencv-python numpy

# Run the detection system
python face_eye_detection.py

# Press Q to quit
```

---

## Key Learnings

- Applied classical computer vision techniques using pre-trained Haar Cascade models
- Understood real-time video frame processing pipeline using OpenCV
- Gained hands-on experience with detection, annotation, and display workflows
- Explored foundational concepts applicable to AI-based security and surveillance systems

---

## Future Improvements

- Integrate deep learning-based face detection (MTCNN / DNN module) for higher accuracy
- Add face recognition using FaceNet or DeepFace
- Extend to emotion detection using a CNN classifier
- Deploy as a web app using Flask + WebRTC

---

## Author

**Jhanavi R R**  
B.E. Computer Science & Data Science | KNS Institute of Technology, Bangalore  
GitHub: [github.com/jhanavirr-126](https://github.com/jhanavirr-126)  
Email: jhanavirr126@gmail.com
