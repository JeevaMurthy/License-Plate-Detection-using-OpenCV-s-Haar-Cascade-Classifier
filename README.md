# 🚘 License Plate Detection using OpenCV's Haar Cascade Classifier

## 📌 Overview
This project demonstrates **automatic license plate detection** from images or webcam feed using **OpenCV's Haar Cascade Classifier**.  
Haar Cascades are fast, lightweight, and efficient for real-time object detection, making them suitable for applications like ANPR (Automatic Number Plate Recognition) and surveillance systems.

The model detects **license plates only** — it does NOT perform OCR (text reading). OCR can be added later using Tesseract.

---

## 🧠 How It Works
The system uses three major steps:

### 1️⃣ Load Haar Cascade Model  
A pre-trained XML classifier:  
`haarcascade_russian_plate_number.xml`  
(or any custom-trained plate detector)

### 2️⃣ Detect License Plate Region  
OpenCV’s `detectMultiScale()` is used to locate rectangular regions containing license plates.

### 3️⃣ Display Results  
Bounding boxes are drawn around detected plates in real-time or on an input image.

---

## 📁 Project Structure
```
License-Plate-Detection/
│── ws_05.ipynb                        # Main Jupyter Notebook
│── haarcascade_russian_plate_number.xml
│── images/
│     └── sample_plate.jpg
│── results/
│     └── output_detection.jpg
│── README.md
```

---

## 🛠 Requirements

Install required dependencies:

```bash
pip install opencv-python numpy
```

If using Jupyter Notebook:

```bash
pip install notebook
```

---

## ▶️ Usage (Notebook)
Open the notebook:

```bash
jupyter notebook ws_05.ipynb
```

Run the cells in order to:
- Load the Haar model  
- Load an image  
- Detect and display the license plate  

---

## 🧪 Example Code (Image Detection)

```python
import cv2

# Load Haar cascade file
plate_cascade = cv2.CascadeClassifier("haarcascade_russian_plate_number.xml")

# Load image
img = cv2.imread("images/sample_plate.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Detect plates
plates = plate_cascade.detectMultiScale(gray, 1.1, 4)

# Draw boxes
for (x, y, w, h) in plates:
    cv2.rectangle(img, (x, y), (x + w, y + h), (0, 255, 0), 3)

# Display
cv2.imshow("License Plate Detection", img)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

---

## 🎥 Example Code (Webcam Real-Time Detection)

```python
import cv2

plate_cascade = cv2.CascadeClassifier("haarcascade_russian_plate_number.xml")
cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    
    plates = plate_cascade.detectMultiScale(gray, 1.1, 4)
    
    for (x, y, w, h) in plates:
        cv2.rectangle(frame, (x, y), (x+w, y+h), (255, 0, 0), 3)

    cv2.imshow("License Plate Detection", frame)
    
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

---

## 📊 Output
- Detected license plate region is highlighted in a rectangle.  
- Works for images and live webcam video.  

---

## 🎯 Applications
- Automatic Number Plate Recognition (ANPR)  
- Parking management  
- Toll booth automation  
- Traffic monitoring  
- Security surveillance  

---

## 🔮 Future Improvements
- Add OCR using **Tesseract** to read plate numbers  
- Improve accuracy using **YOLOv8 / SSD models**  
- Train custom Haar cascade for country-specific plates  
- Preprocessing (thresholding, denoising) before OCR  

---


