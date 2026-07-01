# Document Scanner — Real-Time OpenCV Pipeline

![Document Scanner Preview](Documnet%20Scanner.jpg)

![Scanner in Action](DOCUMENT%20SCANNER-1.jpg)

---

## Overview

This project implements a **real-time document scanner** entirely in Python using OpenCV. It detects the largest rectangular document in a camera feed or static image, applies a perspective transform to produce a flat, top-down view, and optionally enhances the result with adaptive thresholding to produce a clean, print-ready scan — all without any cloud services or external APIs.

The pipeline mirrors the behavior of mobile scanning apps (e.g., Microsoft Lens, Adobe Scan) but runs locally and is fully transparent: every intermediate processing stage is displayed simultaneously in a single stacked window so you can observe — and tune — exactly what the algorithm is doing at each step.

---

## How It Works

The scanner processes each frame through the following sequential stages:

| Stage | Output Window Label | Description |
|---|---|---|
| 1 | **Original** | Raw resized frame from webcam or image file |
| 2 | **Gray** | Grayscale conversion via `cv2.cvtColor` |
| 3 | **Threshold** | Canny edge map with tunable low/high thresholds |
| 4 | **Contours** | All detected contours drawn in green |
| 5 | **Biggest Contour** | The largest 4-sided contour — the document boundary |
| 6 | **Warp Perspective** | Rectified, top-down color view of the document |
| 7 | **Warp Gray** | Grayscale version of the warped document |
| 8 | **Adaptive Threshold** | Binarized scan-quality output using adaptive thresholding |

The eight panels are rendered in a 2×4 grid so you can monitor the full pipeline in real time.

---

## Features

- **Real-time processing** — runs continuously from a webcam feed at interactive frame rates
- **Static image mode** — switch to a single image file by toggling one variable
- **Interactive threshold tuning** — a live Trackbar window exposes Canny `Threshold1` and `Threshold2` so you can adapt to different lighting conditions without restarting
- **One-key save** — press `s` to write the current warped scan to `Scanned/myImageN.jpg` with an on-screen confirmation overlay
- **Debug view** — all eight intermediate stages render simultaneously, making it straightforward to diagnose detection failures
- **Border crop** — 20-pixel margins are removed from the warped output to eliminate edge artifacts before the final adaptive threshold pass

---

## Project Structure

```
Document-Scanner/
├── DocumentScannerMain.py   # Entry point — capture loop, display, save logic
├── utlis.py                 # Helper functions: contour finding, reordering, warp, stack
├── 1.jpg                    # Sample document image for static-image mode
├── Documnet Scanner.jpg     # Preview screenshot
└── DOCUMENT SCANNER-1.jpg  # Pipeline output screenshot
```

---

## Requirements

- Python 3.7+
- OpenCV (`cv2`)
- NumPy

Install dependencies:

```bash
pip install opencv-python numpy
```

---

## Usage

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Document-Scanner.git
cd Document-Scanner
```

### 2. Configure the input source

Open [DocumentScannerMain.py](DocumentScannerMain.py) and set the input mode at the top of the file:

```python
webCamFeed = True        # True = use webcam, False = use pathImage
pathImage  = "1.jpg"    # Path to image file (used only when webCamFeed = False)
cap = cv2.VideoCapture(1)  # Change index if your webcam is on a different port
```

### 3. Run the scanner

```bash
python DocumentScannerMain.py
```

### 4. Tune the thresholds

A **Trackbars** window will open alongside the main result window. Adjust `Threshold1` and `Threshold2` until the document edges are cleanly detected in the **Threshold** panel.

### 5. Save a scan

With the **Result** window focused, press **`s`** to save the current scan. Files are written to a `Scanned/` directory (create it manually before saving if it does not exist).

---

## Key Functions (`utlis.py`)

| Function | Purpose |
|---|---|
| `stackImages(imgArray, scale, labels)` | Tiles a 2D list of images into a single display window with optional label overlays |
| `biggestContour(contours)` | Iterates all contours and returns the largest quadrilateral with area > 5 000 px² |
| `reorder(myPoints)` | Sorts the four corner points into a consistent top-left → top-right → bottom-left → bottom-right order for the perspective transform |
| `drawRectangle(img, biggest, thickness)` | Draws the four sides of the detected document boundary |
| `initializeTrackbars()` | Creates the Canny threshold trackbar window |
| `valTrackbars()` | Reads current trackbar values and returns them as a tuple |

---

## Core OpenCV Concepts Demonstrated

- **Grayscale conversion** — `cv2.cvtColor`
- **Gaussian blur** — `cv2.GaussianBlur` for noise reduction before edge detection
- **Canny edge detection** — `cv2.Canny` with interactive thresholds
- **Morphological operations** — dilation followed by erosion to close gaps in edges
- **Contour detection** — `cv2.findContours` with `RETR_EXTERNAL`
- **Perspective transform** — `cv2.getPerspectiveTransform` + `cv2.warpPerspective`
- **Adaptive thresholding** — `cv2.adaptiveThreshold` for lighting-invariant binarization
- **Image stacking** — concatenating multiple frames into a single display grid

---

## Demo

[![Watch the full walkthrough on YouTube](Documnet%20Scanner.jpg)](https://youtu.be/ON_JubFRw8M)

*Click the image above to watch the video walkthrough.*

---

## Related Resources

- [OpenCV Python Complete Course](https://www.youtube.com/watch?v=CJXIjApHYVs&list=PLMoSUbG1Q_r_sc0x7ndCsqdIkL7dwrmNF)
- [How to Install OpenCV in Python](https://youtu.be/CJXIjApHYVs)
- [Joining Images in OpenCV](https://youtu.be/Wv0PSs0dmVI)
- [Color Detection](https://youtu.be/Tj4zEX_pdUg)
- [Contour Detection](https://youtu.be/Fchzk1lDt7Q)
- [Warp Perspective](https://youtu.be/Tm_7fGolVGE)

---

## License

This project is intended for educational purposes. Feel free to use, modify, and distribute it with attribution.

<!--
NOTE: The following affiliate product links have been removed to comply with GitHub's
acceptable-use policies, which prohibit affiliate marketing and spam content in repositories.
If you wish to reference hardware recommendations, please link to the manufacturer's official
product pages or a neutral retailer page without tracking parameters.

Recommended Webcam for Computer Vision:
https://amzn.to/2MNtVKZ

Budget Webcam:
https://amzn.to/2ZP47Ug
-->
