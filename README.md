# Digital Image Processing

## Overview

This project focuses on researching and implementing the fundamental stages of Digital Image Processing using Python.

The project demonstrates how a digital image can be acquired, processed, enhanced, and analyzed through different image processing techniques.

The implementation uses Python libraries such as OpenCV, NumPy, and Matplotlib to apply image processing operations and visualize their results.

## Objectives

The main objectives of this project are:

- Understand the fundamental stages of Digital Image Processing.
- Learn how digital images are represented and processed.
- Apply image enhancement techniques.
- Reduce image noise using filtering methods.
- Explore image segmentation and feature extraction.
- Understand how image processing techniques contribute to object recognition and interpretation.
- Compare the results of different image processing operations.

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
Digital-Image-Processing/
│
├── Digital_Image_Processing.ipynb
│
├── images/
│   └── original.jpg
│
├── results/
│   ├── grayscale.jpg
│   ├── brightness.jpg
│   ├── contrast.jpg
│   ├── histogram_equalization.jpg
│   ├── noisy_image.jpg
│   ├── gaussian_filtered.jpg
│   └── median_filtered.jpg
│
└── README.md
```

## Implemented Stages

### 1. Image Acquisition

This stage involves loading the original image into Python and examining its basic properties, including:

- Image dimensions
- Image height and width
- Number of color channels

### 2. Image Enhancement

Several techniques are applied to improve the visual appearance of the image:

- Grayscale Conversion
- Brightness Adjustment
- Contrast Adjustment
- Histogram Equalization

### 3. Image Restoration

This stage focuses on reducing noise and improving image quality using:

- Gaussian Noise
- Gaussian Filter
- Median Filter

The results are compared with the original and noisy images.

## Future Implementation

The following stages will be implemented as the project progresses:

- Color Image Processing
- Image Segmentation
- Morphological Processing
- Feature Extraction
- Image Representation and Description
- Object Recognition and Interpretation

## Installation

Install the required Python libraries:

```bash
pip install opencv-python numpy matplotlib
```

## How to Run

1. Clone or download this repository.
2. Make sure the original image is placed inside the `images` folder.
3. Ensure the image is named `original.jpg`.
4. Open the project using Jupyter Notebook.
5. Run the notebook cells sequentially.

## Results

The project generates visual results for different image processing operations.

The output images are saved in the `results` directory for comparison and analysis.

## Conclusion

This project provides a practical introduction to Digital Image Processing by implementing fundamental techniques and observing their effects on digital images.

It combines theoretical understanding with practical Python implementation to demonstrate how images can be processed and analyzed through different stages of a digital image processing pipeline.
