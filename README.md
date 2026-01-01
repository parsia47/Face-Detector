# Face Detection Application

## Overview
This project is a real-time face detection application developed using **Python** and **OpenCV**. It utilizes a pre-trained **Haar Cascade classifier** to detect human faces from a live webcam feed and highlights them with bounding boxes.

## Features
- Real-time face detection using a webcam
- Uses OpenCV’s Haar Cascade model
- Converts frames to grayscale for improved detection accuracy
- Displays detected faces with rectangular overlays

## Technologies Used
- Python  
- OpenCV (cv2)

## How It Works
1. Captures live video from the system’s webcam  
2. Converts each frame to grayscale  
3. Applies Haar Cascade face detection  
4. Draws rectangles around detected faces in real time  

## How to Run
1. Install OpenCV:
   ```bash
   pip install opencv-python
