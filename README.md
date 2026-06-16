# motion-detector
# Motion Detection Security Camera

## Project Overview

This project is a simple Motion Detection Security Camera built using Python and OpenCV. It uses a webcam to monitor movement in real-time. Whenever motion is detected, the system highlights the moving object with a bounding box and automatically saves an image of the detected motion.

This project is useful for learning:

* Computer Vision
* Image Processing
* OpenCV Basics
* Security Surveillance Systems
* Motion Detection Algorithms

---

## Features

✅ Real-time webcam monitoring

✅ Motion detection using frame differencing

✅ Bounding box around moving objects

✅ Automatic image capture when motion is detected

✅ Lightweight and works without any dataset

---

## Technologies Used

* Python 3
* OpenCV (cv2)
* Time Module

---

## Project Structure

```text
Motion-Detection-Security-Camera/
│
├── motion_detection.py
├── README.md
├── requirements.txt
└── motion_images/
```

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/motion-detection-security-camera.git

cd motion-detection-security-camera
```

### 2. Install Dependencies

```bash
pip install opencv-python
```

Or

```bash
pip install -r requirements.txt
```

### requirements.txt

```text
opencv-python
```

---

## How It Works

### Step 1: Capture Frames

The webcam continuously captures frames.

```python
frame1
frame2
```

### Step 2: Frame Difference

The difference between two consecutive frames is calculated.

```python
diff = cv2.absdiff(frame1, frame2)
```

### Step 3: Convert to Grayscale

The image is converted to grayscale for easier processing.

```python
gray = cv2.cvtColor(diff, cv2.COLOR_BGR2GRAY)
```

### Step 4: Noise Reduction

Gaussian Blur removes small image noise.

```python
blur = cv2.GaussianBlur(gray, (5,5), 0)
```

### Step 5: Thresholding

Binary thresholding highlights moving regions.

```python
_, thresh = cv2.threshold(blur, 20, 255, cv2.THRESH_BINARY)
```

### Step 6: Contour Detection

Contours are detected from the thresholded image.

```python
contours, _ = cv2.findContours(...)
```

### Step 7: Motion Detection

If the contour area is larger than 2000 pixels, motion is considered detected.

```python
if cv2.contourArea(contour) < 2000:
    continue
```

### Step 8: Save Evidence

A timestamped image is automatically saved.

```python
cv2.imwrite(f"motion_{timestamp}.jpg", frame1)
```

---

## Running the Project

Execute the Python script:

```bash
python motion_detection.py
```

Press **ESC** to stop the application.

---

## Sample Output

When motion is detected:

* Green rectangle appears around the moving object.
* "Motion Detected" message is displayed.
* An image is saved automatically.

Example:

```text
motion_20260512-201530.jpg
motion_20260512-201545.jpg
```

---

## Applications

* Home Security
* Office Surveillance
* Smart Monitoring Systems
* Wildlife Observation
* Entry Monitoring

---

## Future Improvements

* Record video clips instead of images
* Email notifications
* Telegram/WhatsApp alerts
* Person detection using AI
* Face recognition
* Cloud storage integration
* Motion logging system

---

## Learning Outcomes

By completing this project, you will learn:

* Real-time video processing
* Frame differencing techniques
* Contour detection
* Image thresholding
* Motion detection fundamentals
* OpenCV programming

---

## Author

Anushka Thota

Built using Python and OpenCV as a Computer Vision learning project.
