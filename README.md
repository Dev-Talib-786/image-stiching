# 📸 Panoramic Image Stitcher

Transform multiple overlapping images into a stunning panoramic view using advanced computer vision techniques.

## 🌟 Overview

This project implements a robust panoramic image stitching algorithm based on David Lowe's research paper "Panoramic Image Stitching using Invariant Features". The implementation leverages:

- SIFT (Scale-Invariant Feature Transform) for feature detection
- RANSAC (Random Sample Consensus) for outlier rejection
- Homography estimation for image alignment
- Perspective warping for seamless stitching

## 🛠️ Dependencies

```
numpy >= 1.24.3
opencv-python >= 4.9.0
opencv-contrib-python >= 4.9.0
imutils >= 0.5.4
```

## 📁 Image Requirements

### Using Sample Images
- Pre-loaded sample images are available in the `data/` directory
- Default example: Images from `data/tajm` are provided in `inputs/` folder

### Using Your Own Images
- Place your images in the `inputs/` directory
- Requirements:
  - Images must be sequential with overlapping regions
  - Minimum dimensions: 400x400 pixels
  - Images should be taken from left to right for best results

## 🚀 Quick Start

1. **Prepare Your Images**
   - Copy images from `data/` or use your own images
   - Place them in the `inputs/` directory

2. **Run the Stitcher**
   ```shell
   python3 stitch.py
   ```

3. **Follow the Prompts**
   ```shell
   # Enter the number of images to stitch
   Enter the number of images you want to concatenate: 4

   # Specify image paths in left-to-right order
   Enter the image names with extension in order of left to right in the way you want to concatenate:
   Enter the 1 image name along with path and extension: inputs/tajm1.jpg
   Enter the 2 image name along with path and extension: inputs/tajm2.jpg
   Enter the 3 image name along with path and extension: inputs/tajm3.jpg
   Enter the 4 image name along with path and extension: inputs/tajm4.jpg
   ```

4. **Check Results**
   Two files will be generated in the `output/` directory:
   - `panorama_image.jpg`: The final stitched panorama
   - `matched_points.jpg`: Visualization of feature matching points

