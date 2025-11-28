# DocuScan - Intelligent Document Digitizer

**DocuScan** is a high-performance document scanning engine built with **C++** and **OpenCV**. It replicates the core functionality of tools like Adobe Scan, allowing users to detect, crop, and digitize documents from a live video feed in real-time.

## 🚀 Key Features (Implemented)
- **Automatic Document Detection:** Uses Canny Edge Detection and contour analysis to locate paper boundaries in complex backgrounds.
- **Perspective Warping:** Automatically flattens angled documents into a top-down scanned view.
- **Image Enhancement:** Applies adaptive thresholding to remove shadows and improve text readability.
- **Real-Time Performance:** Optimized C++ pipeline processing video frames at ~30 FPS.

## 🛠️ Tech Stack
- **Language:** C++ (std:c++17)
- **Library:** OpenCV 4.x
- **Algorithm:** Perspective Transformation, Gaussian Blur, Canny Edge Detection

## 🚧 Status
*Code refactoring and documentation in progress. Full source code will be pushed shortly.*# opencv
