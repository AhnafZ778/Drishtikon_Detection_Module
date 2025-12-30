# Drishtikon Detection Module

This repository contains the code and resources for the Drishtikon Detection Module, a project designed to detect and track human faces and heart rate using computer vision and microcontroller-based systems. The project integrates Python-based face tracking with Arduino-based eye and heart monitoring modules.

## Repository Structure

```
Eye_Arduino/
    eye.ino                        # Arduino code for eye movement detection
    haarcascade_frontalface_default.xml # Haar Cascade for face detection (used in Python)
    yolov8n.pt                     # YOLOv8 model weights for object detection
Heart_Arduino/
    heart_adi_final.ino            # Arduino code for heart rate monitoring
Python_code/
    Face_Trackv7.py                # Python script for face tracking and detection
```

## Components

### 1. Eye Arduino Module
- **File:** `Eye_Arduino/eye.ino`
- **Function:** Controls and reads data from sensors related to eye movement or gaze direction.
- **Dependencies:**
  - Arduino IDE
  - Compatible hardware (e.g., IR sensors, servos)

### 2. Heart Arduino Module
- **File:** `Heart_Arduino/heart_adi_final.ino`
- **Function:** Monitors and processes heart rate data using appropriate sensors.
- **Dependencies:**
  - Arduino IDE
  - Heart rate sensor (e.g., pulse sensor)

### 3. Python Face Tracking
- **File:** `Python_code/Face_Trackv7.py`
- **Function:** Detects and tracks faces using computer vision techniques. Utilizes:
  - `haarcascade_frontalface_default.xml` for Haar Cascade face detection
  - `yolov8n.pt` for YOLOv8-based object detection (if implemented)
- **Dependencies:**
  - Python 3.x
  - OpenCV
  - PyTorch (for YOLOv8)
  - Additional Python libraries as required (see script for details)

## Getting Started

### Hardware Requirements
- Arduino-compatible microcontrollers
- Eye movement sensors (e.g., IR, camera, or servos)
- Heart rate sensor
- Computer with Python 3.x installed

### Software Setup

#### Arduino Modules
1. Open the `.ino` files in the Arduino IDE.
2. Connect the appropriate sensors to your Arduino boards.
3. Upload the code to the respective Arduino boards.

#### Python Face Tracking
1. Install required Python packages:
   ```bash
   pip install opencv-python torch
   ```
2. Place the `haarcascade_frontalface_default.xml` and `yolov8n.pt` files in the `Eye_Arduino/` directory or update the script paths as needed.
3. Run the Python script:
   ```bash
   python Python_code/Face_Trackv7.py
   ```

## Usage
- Use the Arduino modules to collect eye movement and heart rate data.
- Use the Python script to detect and track faces in real-time video streams.
- Integrate the modules as needed for your application (e.g., health monitoring, attention tracking, etc.).

## Notes
- Ensure all hardware is properly connected and powered.
- Update serial port names in the Python or Arduino code as per your system configuration.
- The YOLOv8 model file (`yolov8n.pt`) is required for advanced object detection. Download or train as needed.

## License
This project is for educational and research purposes. Please check individual file headers for specific licensing information.

## Authors
- Ahnaf Bin Zakaria

## Acknowledgements
- OpenCV and PyTorch communities
- YOLOv8 by Ultralytics
- Arduino community
