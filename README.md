# Visual Defect Detection using OpenCV

## Overview

This project implements a **Visual Quality Inspection System** using **Python and OpenCV**.
The system analyzes images of objects and detects possible **defects or markings** using image processing techniques such as **thresholding, edge detection, and contour detection**.

It is designed as a **simple automated inspection system** that can help small production lines identify defects in products using computer vision.

## Features

* Detects defects from images automatically
* Highlights detected defects on the original image
* Displays intermediate image processing steps
* Saves output images with highlighted defects
* Simple and lightweight implementation using OpenCV

## Technologies Used

* **Python**
* **OpenCV**
* **NumPy**

## Project Structure

```
defect-detection-opencv-python/
│
├── images/                     # Input images for inspection
│   ├── s1.jpg
│   ├── s2.jpg
│   └── ...
│
├── Output Images/              # Saved images with highlighted defects
│
├── OMR_Main.py                 # Main Python script
├── README.md                   # Project documentation
└── .gitignore
```

## System Workflow

```
Input Image
     ↓
Convert to Grayscale
     ↓
Gaussian Blur (Noise Reduction)
     ↓
Thresholding
     ↓
Morphological Operations
     ↓
Edge Detection (Canny)
     ↓
Contour Detection
     ↓
Highlight Defects
     ↓
Display & Save Results
```

## Installation

### 1. Clone the Repository

```
git clone https://github.com/your-username/defect-detection-opencv-python.git
```

### 2. Navigate to the Project Folder

```
cd defect-detection-opencv-python
```

### 3. Create Virtual Environment (optional but recommended)

```
python -m venv venv
```

### 4. Activate Virtual Environment

**PowerShell**

```
.\venv\Scripts\Activate.ps1
```

**Git Bash**

```
source venv/Scripts/activate
```

### 5. Install Dependencies

```
pip install opencv-python numpy
```

## How to Run the Project

Run the main script:

```
python OMR_Main.py
```

The program will display the available images.

Example:

```
Available Images
-> s1.jpg
-> s2.jpg

Select a file from the directory (q- quit):
```

Enter the image filename to process it.

## Output

The program will show:

* Original image
* Image processing steps
* Highlighted defects

Example output message:

```
Number of Contours found = 6
MARKINGS DETECTED
```

An image with highlighted defects will also be saved in the **Output Images** folder.

## Example Results

The system detects contours corresponding to defects and highlights them on the original image.

## Applications

* Manufacturing quality inspection
* PCB defect detection
* Product surface inspection
* Packaging inspection
* Small production line automation

## Limitations

* Works only with static images
* Detection depends on threshold values
* Not suitable for complex defects

## Future Improvements

* Real-time defect detection using webcam
* Integration with conveyor belt systems
* Deep learning based defect detection (CNN / YOLO)
* Improved defect classification

## Author

Developed as a **computer vision project for visual quality inspection using OpenCV**.
