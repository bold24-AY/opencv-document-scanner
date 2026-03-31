# Robust Document Scanner with OpenCV

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)

## 👤 Author Information
**Name**: Ayush Thakur  
**Registration Number**: 23BAI10783  

---

## 📖 Project Overview
This project implements a robust document scanning pipeline using OpenCV. The goal is to detect and extract documents from images, even those with heavy salt-and-pepper noise, uneven lighting, or skewed perspectives.

The pipeline utilizes advanced image processing techniques to ensure high-fidelity document extraction and a professional "scanned" output.

## 🚀 Key Features
- **Salt-and-Pepper Noise Removal**: Median blurring to effectively clean noisy images without losing edge details.
- **Robust Edge Detection**: Canny edge detection followed by morphological dilation/erosion to bridge broken lines.
- **Intelligent Contour Filtering**: Selection of 4-point convex quads to isolate the document.
- **Perspective Warping**: 4-point transform to straighten the document at its original resolution.
- **Adaptive Thresholding**: Clean black-and-white output that adjusts to local lighting variations.

---

## 📸 Processing Gallery

### 1. Clean Document
| Input | Final Scanned Output |
| :---: | :---: |
| ![Original](images/clean.jpg) | ![Scanned](outputs/output_clean.jpg) |

### 2. Moderately Noisy Document
| Input | Final Scanned Output |
| :---: | :---: |
| ![Original](images/noisy1.jpg) | ![Scanned](outputs/output_noisy1.jpg) |

### 3. Heavily Noisy Document
| Input | Final Scanned Output |
| :---: | :---: |
| ![Original](images/noisy2.jpg) | ![Scanned](outputs/output_noisy2.jpg) |

### 4. Real-world Skewed Notebook
| Input | Final Scanned Output |
| :---: | :---: |
| ![Original](images/skewed_notebook.jpg) | ![Scanned](outputs/output_skewed_notebook.jpg) |

---

## 🛠️ Installation & Usage

1. **Clone the project**:
   ```bash
   git clone https://github.com/bold24-AY/opencv-document-scanner.git
   cd opencv-document-scanner
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Notebook**:
   Open `notebooks/document_scanner.ipynb` in Jupyter and run all cells.

---

## 🧠 Technical Pipeline Breakdown

1. **Preprocessing**: 
   - Grayscale conversion.
   - **Median Blur (Kernel: 7)** to eliminate salt-and-pepper spikes.
   - **Gaussian Blur** for secondary smoothing.
2. **Edge Processing**:
   - **Canny Edge Detection** tuned for high sensitivity.
   - **Morphological Closing**: Dilating and then eroding to connect gaps in document boundaries.
3. **Geometry Isolation**:
   - `findContours` with `RETR_EXTERNAL`.
   - Filtering for contours with exactly 4 points and high convexity.
4. **Warping**:
   - Calculating perspective transform matrix and applying `warpPerspective` on original high-res image.
5. **Enhancement**:
   - **Adaptive Gaussian Thresholding** to create the final digital scan look.
