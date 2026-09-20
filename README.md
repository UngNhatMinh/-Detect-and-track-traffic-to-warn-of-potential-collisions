# 🚗 ADAS – Real-Time Traffic Object Detection & Collision Warning

A computer vision-based **Advanced Driver Assistance System (ADAS)** designed to detect and track traffic objects in real time, estimate their distance, calculate **Time-to-Collision (TTC)**, and provide collision risk warnings.

The system uses **YOLOv8** for object detection, **ByteTrack** for multi-object tracking, OpenCV for video processing, and Streamlit for an interactive web interface.

---

## 📌 Overview

This project focuses on developing a real-time traffic monitoring and collision warning system.

The system can:

* 🎯 Detect traffic objects using YOLOv8
* 🆔 Track objects across video frames using ByteTrack
* 📏 Estimate the distance between the camera and detected objects
* ⏱️ Calculate Time-to-Collision (TTC)
* ⚠️ Classify collision risk into **SAFE**, **WARNING**, and **DANGER**
* 🎥 Process uploaded videos
* 📊 Display real-time processing status and FPS
* 🎛️ Allow users to configure ROI and detection parameters
* 🚀 Support Skip Frame and image-size optimization
* 💻 Provide an interactive Streamlit interface

---

## ✨ Features

### 1. Object Detection

The system uses **YOLOv8** to detect common road objects.

Target classes:

| Class ID | Object     |
| -------: | ---------- |
|        0 | Person     |
|        2 | Car        |
|        3 | Motorcycle |
|        5 | Bus        |
|        7 | Truck      |

The default confidence threshold is **0.4**.

---

### 2. Multi-Object Tracking

Detected objects are assigned unique tracking IDs using **ByteTrack**.

Example:

```text
ID:1
ID:2
ID:3
```

This allows the system to maintain object identities across consecutive frames and build a history of their estimated distances.

---

### 3. Region of Interest (ROI)

The system uses a dynamic trapezoidal ROI to focus on the area in front of the vehicle.

The ROI can be adjusted through the Streamlit sidebar:

* Top Y
* Bottom Y
* Top Width
* Bottom Width

This helps reduce irrelevant detections outside the vehicle's expected driving area.

---

### 4. Distance Estimation

The system estimates the distance to an object based on its position inside the ROI and its bounding-box geometry.

The estimated distance is displayed directly on the video:

```text
2.4m
```

Distance estimation parameters include:

* Maximum ROI distance
* Virtual Scale
* Perspective Factor
* Danger Distance
* Warning Distance

> **Note:** The current distance estimation is a vision-based approximation and does not use LiDAR, stereo cameras, GPS, or other physical distance sensors.

---

### 5. Time-to-Collision (TTC)

The system estimates **Time-to-Collision** based on the change in estimated distance over time.

Conceptually:

```text
Relative Velocity = -ΔDistance / ΔTime

TTC = Current Distance / Relative Velocity
```

The system stores recent distance and timestamp history for each tracked object.

TTC is only calculated when the estimated relative velocity indicates that the object is approaching the camera.

Example:

```text
TTC: 1.2s
```

---

## ⚠️ Collision Warning System

The warning level is determined using both **estimated distance** and **TTC**.

### SAFE

The object is outside the warning thresholds.

```text
STATUS: SAFE
```

### WARNING

The estimated distance or TTC reaches the warning threshold.

```text
STATUS: WARNING
```

### DANGER

The estimated distance or TTC reaches the danger threshold.

```text
STATUS: DANGER
```

Default thresholds:

| Parameter        | Default |
| ---------------- | ------: |
| Danger Distance  |   2.0 m |
| Warning Distance |   4.0 m |
| Danger TTC       |   1.5 s |
| Warning TTC      |   3.0 s |

The system prioritizes the most critical detected object when generating the overall warning status.

---

## 🖥️ Streamlit Interface

The project includes a Streamlit application that allows users to process videos through a web interface.

### Main workflow

```text
Upload Video
     ↓
Configure Parameters
     ↓
Start Processing
     ↓
YOLOv8 Detection
     ↓
ByteTrack Tracking
     ↓
Distance Estimation
     ↓
TTC Calculation
     ↓
Collision Risk Assessment
     ↓
Output Video
```

The interface provides controls for:

### 🚀 Processing Optimization

* Skip Frame
* Image Size

### 🎯 ROI Configuration

* Top Y
* Bottom Y
* Top Width
* Bottom Width

### 📏 Distance & TTC

* Virtual Scale
* Perspective Factor
* Maximum Distance
* Danger Distance
* Warning Distance
* Danger TTC
* Warning TTC

---

## 🏗️ System Architecture

```text
                    Input Video
                         │
                         ▼
                 ┌──────────────┐
                 │    YOLOv8    │
                 │    Detect    │
                 └──────┬───────┘
                        │
                        ▼
                 ┌──────────────┐
                 │   ByteTrack  │
                 │    Track     │
                 └──────┬───────┘
                        │
                        ▼
                 ┌──────────────┐
                 │     ROI      │
                 │   Filtering  │
                 └──────┬───────┘
                        │
                        ▼
              ┌─────────────────────┐
              │ Distance Estimation │
              └──────────┬──────────┘
                         │
                         ▼
                  ┌────────────┐
                  │ TTC Calc.  │
                  └─────┬──────┘
                        │
                        ▼
              ┌────────────────────┐
              │ Collision Warning  │
              │ SAFE / WARNING /    │
              │ DANGER              │
              └─────────┬──────────┘
                        │
                        ▼
                 Output Video
```

---

## 🛠️ Technologies

* **Python**
* **YOLOv8**
* **Ultralytics**
* **ByteTrack**
* **OpenCV**
* **NumPy**
* **PyTorch**
* **Streamlit**
* **FFmpeg**

---

## 📂 Project Structure

A recommended project structure:

```text
ADAS-Traffic-Collision-Warning/
│
├── app.py
├── main.py
├── requirements.txt
├── README.md
│
├── models/
│   └── yolov8n.pt
│
├── input/
│   └── input.mp4
│
├── output/
│   └── adas_output.mp4
│
└── screenshots/
    └── demo.png
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ADAS-Traffic-Collision-Warning.git

cd ADAS-Traffic-Collision-Warning
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install ultralytics opencv-python numpy torch streamlit
```

If the project uses FFmpeg for video encoding, make sure FFmpeg is installed and available in the system PATH.

---

## ▶️ Running the Project

### Run the Streamlit application

```bash
streamlit run app.py
```

Then open the Streamlit URL displayed in the terminal.

Typically:

```text
http://localhost:8501
```

---

## 🎬 Using the Application

### Step 1 – Upload a video

Upload an:

```text
.mp4
.avi
.mov
```

video through the Streamlit interface.

### Step 2 – Configure the system

Adjust:

* ROI
* Detection image size
* Skip Frame
* Distance thresholds
* TTC thresholds

### Step 3 – Start processing

Click:

```text
▶️ BẮT ĐẦU XỬ LÝ VIDEO
```

The application will process the video and display the processing progress.

### Step 4 – View the result

The processed video contains information such as:

```text
ID:1
2.5m
TTC:2.1s

STATUS: WARNING
Closest: 2.5m
```

The output video can then be downloaded from the application.

---

## 🚀 Performance Optimization

The application provides two main parameters for improving processing speed.

### Skip Frame

Skip Frame allows YOLO tracking inference to run only on selected frames while reusing the latest tracking results for intermediate frames.

For example:

```text
Skip = 1
```

Processes every frame.

```text
Skip = 2
```

Runs inference approximately every second frame.

Higher values can improve processing speed but may reduce tracking smoothness and accuracy.

### Image Size

The detection image size can be configured as:

```text
320
480
640
```

Smaller image sizes generally reduce computational requirements, while larger image sizes can provide more detailed detection.

---

## 📊 Output Information

The processed video displays:

| Information | Description                          |
| ----------- | ------------------------------------ |
| ID          | Unique tracking ID                   |
| Distance    | Estimated distance to object         |
| TTC         | Estimated Time-to-Collision          |
| STATUS      | Overall collision risk               |
| Closest     | Distance to the most critical object |
| FPS         | Processing performance               |

---

## 🔬 Technical Details

### Distance Smoothing

To reduce fluctuations in estimated distance, the system maintains a short history for each tracking ID and calculates a moving average.

```python
distance_history[track_id]
```

This helps make the displayed distance more stable.

### TTC History

For each tracked object, the system stores:

```text
Distance history
Time history
```

The history is then used to estimate relative velocity and TTC.

### Critical Object Selection

When multiple objects are detected inside the ROI, the system determines the most critical object based primarily on the lowest valid TTC, while also considering distance.

This object determines the global warning status displayed on the screen.

---

## ⚠️ Limitations

This project is a computer vision prototype and has several limitations:

* Distance estimation is an approximation.
* The system does not use depth cameras or LiDAR.
* TTC accuracy depends on the quality of distance estimation.
* Camera position and perspective can significantly affect results.
* Poor lighting and occlusion may reduce detection and tracking performance.
* Skip Frame can cause less stable tracking when set too high.
* The current system is designed primarily for video-based demonstration rather than safety-certified automotive deployment.

Therefore, the system should **not be used as a real-world safety-critical ADAS without further calibration, validation, and sensor integration**.

---

## 🔮 Future Improvements

Potential improvements include:

* [ ] Camera calibration for more accurate distance estimation
* [ ] Monocular depth estimation
* [ ] Integration with stereo/depth cameras
* [ ] Improved vehicle-specific distance estimation
* [ ] Improved TTC estimation
* [ ] Object trajectory prediction
* [ ] Lane detection
* [ ] Lane-based collision risk assessment
* [ ] Real-time webcam/camera input
* [ ] Audio collision warnings
* [ ] Integration with GPS/IMU
* [ ] Model fine-tuning on traffic datasets
* [ ] Evaluation using real-world ADAS datasets

---

## 🎯 Project Objectives

The main objectives of this project are:

1. Apply deep learning to real-time traffic object detection.
2. Track multiple objects across video frames.
3. Estimate the distance of potentially dangerous objects.
4. Calculate Time-to-Collision.
5. Build a real-time collision warning mechanism.
6. Develop an interactive interface for testing and demonstration.
7. Explore optimization techniques for computer vision applications.

---

## 👨‍💻 Author

**Ung Nhat Minh**

Artificial Intelligence Student
Nguyen Tat Thanh University

### Areas of Interest

* Computer Vision
* Object Detection
* Object Tracking
* Deep Learning
* AI Applications

GitHub:

```text
https://github.com/UngNhatMinh
```

---

## 📜 License

This project is intended for **educational and research purposes**.

Please check the licenses of YOLOv8, Ultralytics, ByteTrack, and other third-party components before using the project for commercial purposes.
