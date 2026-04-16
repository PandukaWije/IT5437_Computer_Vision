# IT5437 – Computer Vision | Assignment 1

**Student ID:** 258846K  
**Module:** IT5437 – Computer Vision  
**Assignment:** Assignment 1 – Image Processing Fundamentals

---

## Overview

This assignment covers fundamental image processing techniques implemented from scratch in Python using NumPy, OpenCV, and SciPy. All questions are implemented in `assignment1.ipynb`.

---

## Questions Covered

| # | Topic |
|---|-------|
| Q1 | Intensity Transforms (contrast stretching, log, power-law) |
| Q2 | Gamma Correction in LAB colour space |
| Q3 | Custom Histogram Equalization |
| Q4 | Otsu Thresholding + Foreground Equalization |
| Q5 | Gaussian Filtering (separable kernel) |
| Q6 | Derivative of Gaussian (DoG) – gradient & edge detection |
| Q7 | Image Zoom – Nearest Neighbour & Bilinear Interpolation |
| Q8 | Salt-and-Pepper Noise Filtering (median, min, max) |
| Q9 | Image Sharpening (Laplacian / unsharp mask) |
| Q10 | Manual Bilateral Filtering |
| Q11 | Spatial Filtering & Frequency Response Analysis |
| Q12 | Homomorphic Filtering |

---

## Repository Structure

```
IT5437_Computer_Vision/
├── assignment1.ipynb   # Main notebook (all Q1–Q12)
├── samples/            # Input images used in the assignment
└── results/            # Output plots and result images
```

### `samples/` – Input Images

| File | Used In |
|------|---------|
| `runway.png` | Q1 – Intensity transforms |
| `highlights_and_shadows.jpg` | Q2, Q12 – Gamma correction, homomorphic filtering |
| `emma.jpg` | Q3 – Histogram equalization |
| `woman_standing_open_window.jpg` | Q4 – Otsu thresholding |
| `daisy.jpg` | Q5 – Gaussian filtering |
| `einstein.png` | Q6 – Derivative of Gaussian |
| `rice.png` | Q7 – Image zoom |
| `emma_salt_paper.png` | Q8 – Denoising |
| `spider.png` | Q9 – Sharpening |
| `brain_proton_density_slice.png` | Q10 – Bilateral filtering |
| `sapphire.jpg`, `jeniffer.jpg` | Q11 – Frequency response |
| `shells.tif` | Q11 – Frequency masks |
| `im01–03.png`, `taylor*.jpg` | Q8 – Additional denoising tests |

### `results/` – Output Images

| File | Description |
|------|-------------|
| `q1_intensity_transforms.png` | Contrast stretch, log, power-law transforms |
| `q2_lab_gamma.png` | Gamma correction in LAB space |
| `q3_hist_eq.png` | Custom histogram equalization result |
| `q4_otsu_fg_eq.png` | Otsu mask + foreground equalization |
| `q5_gaussian_smoothing.png` | Gaussian blur at multiple scales |
| `q5b_gaussian_3d.png` | 3D surface plot of Gaussian kernel |
| `q6_gradients.png` | DoG gradient magnitudes |
| `q6c_dog_3d.png` | 3D visualisation of DoG kernel |
| `q7_zoom.png` | Nearest-neighbour vs bilinear zoom comparison |
| `q8_denoising.png` | Salt-and-pepper denoising comparison |
| `q9_sharpening.png` | Laplacian sharpening result |
| `q10_bilateral.png` | Bilateral filter vs Gaussian comparison |
| `q11b_filter_responses.png` | Frequency response of spatial filters |
| `q11b_rolloff.png` | Filter rolloff curves |
| `q11c_masks.png` | Ideal / Butterworth / Gaussian frequency masks |
| `q11c_ringing.png` | Ringing artefacts from ideal filter |
| `q11d_noise_comparison.png` | Noise filtering in frequency domain |
| `q12_homomorphic.png` | Homomorphic filtering result |
| `q12b_log_transform.png` | Log transform of illumination component |
| `q12c_filter_H.png` | Homomorphic filter H(u,v) |
| `q12d_comparison.png` | Before/after homomorphic comparison |
| `q12e_crop_detail.png` | Crop detail for shadow/highlight comparison |

---

## How to Run

1. Install dependencies:
   ```bash
   pip install numpy opencv-python matplotlib scipy
   ```

2. Make sure the `samples/` folder is available as `a1images/` in the working directory (or update `IMG_DIR` in the notebook):
   ```python
   IMG_DIR = "samples"
   ```

3. Open and run `assignment1.ipynb` top to bottom.

---

## Dependencies

- Python 3.9+
- NumPy
- OpenCV (`cv2`)
- Matplotlib
- SciPy
