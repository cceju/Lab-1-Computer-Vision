# Lab 1 – Computer Vision: Image Processing

**Group:** Javier Cejuela, Itziar Morales, Nicolo Palvarini

This repository contains our solution to the first Computer Vision lab. The notebook
[`Lab_1.ipynb`](Lab_1.ipynb) works through ten images, each with a different classic
image-processing problem: contrast enhancement, denoising, filtering, edge detection,
object detection, keypoint detection and image matching. Several of the algorithms
(CLAHE, Gaussian filter, Kuwahara filter) are implemented from scratch with NumPy
instead of calling the OpenCV built-ins.

All functions accept images of any size with 1 or 3 channels. Color images stay in
color, grayscale images stay in grayscale, and images are never resized below
400×400.

## What each section does

| Image | Task | Method | Key parameters |
|-------|------|--------|----------------|
| 1 | Low local contrast | **CLAHE, own implementation**: per-tile clipped histograms + bilinear interpolation between tile LUTs; applied only to the luminance channel on color images | 8×8 tiles, clip limit 2.0 |
| 2 | Salt-and-pepper noise | **Median filter**: removes outliers and preserves edges | 7×7 kernel |
| 3 | Strong Gaussian noise on an X-ray | **Truncated (alpha-trimmed) mean filter**: averages each window after discarding extreme values, so dark areas stay dark | 9×9 window, α = 0.6 (noise std ≈ 65 → ≈ 7.5) |
| 4 | Smoothing | **Gaussian filter, own implementation**: separable 1D kernels, manual convolution with reflect padding, channel by channel | σ = 1.5, size = 2·⌈3σ⌉+1 |
| 5 | Edge-preserving smoothing | **Kuwahara filter, own implementation**: picks the mean of the lowest-variance quadrant around each pixel (variance summed over R, G, B for color) | radius 5 |
| 6 | Edges of lemons on white | **Canny on the saturation channel** (yellow stands out from white there) after Gaussian blur | blur σ = 4, thresholds 20 / 60 |
| 7 | Shells on sand | **Object detection**: LAB difference from the per-row sand background → Otsu → GrabCut → morphological opening → distance-transform watershed to split touching objects → bounding boxes | min area 300 px, 5×5 ellipse kernel |
| 8 | Keypoints | **SIFT** with scale and orientation drawn | contrast threshold 0.08, edge threshold 30 |
| 9–10 | Matching the Eiffel Tower across viewpoints | **ASIFT** (SIFT on simulated affine views) + Lowe's ratio test + RANSAC homography; the tower's box from image 9 is projected into image 10 | ratio 0.75, RANSAC 8 px, images resized to 900 px |

## How to run it

1. Open `Lab_1.ipynb` in Jupyter, VS Code or Google Colab.
2. **Run the first (setup) cell before anything else.** It:
   - installs any missing dependencies (`numpy`, `opencv-python-headless`,
     `matplotlib`, `scikit-image`); the notebook also uses `scipy` and `Pillow`;
   - looks for the input images in a local `images/` folder and, if that folder is
     empty or missing, downloads them from the `images/` folder of this repository
     (as a zip, so no `git` or Google Drive is needed);
   - defines the shared helpers `load_image(n)` and `show(images, titles)`.
3. Run the remaining cells in order. Each section loads its image, applies the
   method and displays the original next to the result.

### Input images

Images must be named by their number (`1.jpg`, `2.jpg`, `3.png`, … `10.jpg`) and
placed in an `images/` folder, either next to the notebook or in this repository.
`load_image(n)` reads them unchanged (BGR → RGB for color, alpha channel dropped) and
upscales proportionally only if the shorter side is below 400 px.

## Requirements

- Python 3
- NumPy, OpenCV (with `SIFT` and `AffineFeature`, available in OpenCV ≥ 4.5),
  Matplotlib, scikit-image, SciPy, Pillow
