# PhotonVision Colour & Shape Recognition

PhotonVision is capable of recognizing both shapes and colours.

# Colored Shape Detection in Photon Vision

## Overview
Colored Shape detection in Photon Vision allows teams to identify and track specific colored shapes using computer vision techniques. This feature is important for detecting objects of interest accurately is essential for automation and navigation. 

## Reflective & Colored Thresholding
Photon Vision enables both reflective thresholding (for retroreflective tape) and colored thresholding (for distinct-colored targets). This is done using:

* HSV (Hue, Saturation, Value) filtering to isolate specific colors

* Intensity adjustments for reflective surfaces

* Dynamic range tuning to adapt to different lighting conditions

## Contour Filtering and Grouping

After thresholding, Photon Vision extracts contours that match the specified color and shape. Contour filtering helps remove noise and unwanted artifacts by:

* Setting size constraints on detected contours

* Eliminating contours with irregular aspect ratios

* Grouping similar contours together to form larger objects

## Shape Detection and Classification

The system analyzes contours to determine if they match predefined shapes (e.g., rectangles, circles, or custom polygons). By applying edge detection and geometric analysis, Photon Vision can classify shapes efficiently.

## 3D Tuning for Depth Estimation

For advanced applications, Photon Vision supports 3D tuning, which enhances object detection by:

* Using camera calibration data to determine real-world dimensions

* Providing depth information based on known target sizes

* Allowing pose estimation for precise robot positioning

## Implementation Steps

* Calibrate the Camera – Ensure the camera is calibrated for accurate color detection.

* Set Color Thresholds – Use the HSV tuning tool to isolate target colors.

* Enable Contour Filtering – Adjust parameters to remove noise and unwanted objects.

* Define Shape Parameters – Specify shape constraints for detection.

* Enable 3D Processing (if needed) – Activate depth estimation for accurate tracking.


# Setting up PhotonVision with shapes and colors
<img width="1132" alt="Screenshot 2025-02-24 at 4 25 31 PM" src="https://github.com/user-attachments/assets/0483b796-a915-48d8-a0bb-1a51def89164" />
<img width="1140" alt="Screenshot 2025-02-24 at 4 25 21 PM" src="https://github.com/user-attachments/assets/86f16348-9ef6-4f53-b893-a2ac0b871732" />
<img width="1439" alt="Screenshot 2025-02-24 at 4 25 06 PM" src="https://github.com/user-attachments/assets/30743f06-a30e-4ffc-8703-64e8fe887c3a" />
