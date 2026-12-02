# Automated Waste Classification Using Teachable Machine

> **Course:** CCS4602 — Machine Learning (Week 8 Individual Practical Exercise)  
> **Platform:** [Google Teachable Machine](https://teachablemachine.withgoogle.com/) (Standard Image Model)

## Overview

Manual waste segregation is time-consuming and inconsistent. This project builds and evaluates an image classification model to automatically identify four waste categories—**Plastic**, **Paper**, **Metal**, and **Battery**—and investigates how increasing training data size and diversity improves classification accuracy.

---

## Dataset

Images were sourced from the Kaggle **Garbage Classification** dataset and organized by category:

| Class | Local Folder | Available Images | Test Images Used |
| :--- | :--- | :---: | :---: |
| **Plastic** | `plastic/` | 865 | 5 |
| **Paper** | `paper/` | 1,050 | 5 |
| **Metal** | `metal/` | 769 | 5 |
| **Battery** | `battery/` | 945 | 5 |

- Unseen evaluation images are stored separately in `test me/` (20 images evaluated: 5 per class, kept strictly out of the training sets).

---

## Methodology

1. **Model 1 (Basic / Baseline):**
   - Created a **Standard Image Model** in Teachable Machine with 4 classes (`Plastic`, `Paper`, `Metal`, `Battery`).
   - Trained using default hyperparameters.
   - Evaluated on 20 unseen test images (5 per class).

2. **Model 2 (Advanced / Improved):**
   - Added additional, more diverse training images per class targeting weaknesses observed in Model 1 (such as varied angles, lighting, shapes, and backgrounds—particularly for `Plastic`).
   - Retrained using the same default settings and re-evaluated on the **exact same 20 unseen test images** for a controlled comparison.

---

## Results

### Model Comparison

| Criteria | Model 1 (Basic) | Model 2 (Advanced) |
| :--- | :---: | :---: |
| **Total training images** | *\<insert count\>* | *\<insert count\>* |
| **Total test images** | 20 | 20 |
| **Correct predictions** | 14 | 20 |
| **Incorrect predictions** | 6 | 0 |
| **Accuracy (%)** | **70%** | **100%** |

### Key Observations

- **Most challenging class:** **Plastic** was the hardest category for Model 1 (2/5 correct), frequently confused with `Battery`, `Paper`, and `Metal` due to wide variations in transparency, reflections, shapes, and printed labels.
- **Impact of data diversity:** Expanding the training set with more varied examples raised overall test accuracy from **70% (14/20)** to **100% (20/20)** and noticeably increased prediction confidence across all four classes.
- **Confidence vs. correctness:** High confidence scores do not guarantee correctness—models can still be overconfident on unfamiliar objects or visually similar textures (e.g., reflective plastics vs. metal).

---

## Real-World Deployment & Limitations

- **Architecture:** Teachable Machine uses lightweight transfer-learning **Convolutional Neural Networks (CNNs)** (MobileNet), well suited for real-time edge inference.
- **Integration:** An exported model can run on an edge device (e.g., Raspberry Pi or industrial PC) mounted above a conveyor belt to classify incoming items and trigger pneumatic air jets or robotic sorters.
- **Deployment challenges:**
  1. Inconsistent lighting and dirty, wet, or damaged waste items.
  2. Overlapping or multi-material items moving quickly on conveyor belts.
  3. Domain shift between curated dataset photos and real recycling facility conditions.
- **Future improvements:**
  1. Train on facility-captured images with data augmentation (varied lighting, occlusion, and deformations).
  2. Pair camera classification with secondary hardware sensors (e.g., metal/near-infrared sensors) and a confidence-threshold fallback for manual sorting.

---

## Repository Structure

```text
.
├── battery/                                                  # Battery class images (945 files)
├── metal/                                                    # Metal class images (769 files)
├── paper/                                                    # Paper class images (1,050 files)
├── plastic/                                                  # Plastic class images (865 files)
├── test me/                                                  # Held-out test images
├── Exercise Week 8 - Topic_6_Individual_Teachable_Machine.docx
└── README.md
```

---

## Model Link & Author

- **Teachable Machine Model Link:** *\<paste your exported model URL here\>*
- **Author:** *\<Your Name / Matric Number\>*
