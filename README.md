# Skin Cancer Instance Segmentation using Mask R-CNN 🔬

## 📌 Project Overview
Skin cancer is one of the most common human malignancies, making early and accurate detection critical for effective treatment. This project implements an end-to-end Deep Learning pipeline for the automated detection and instance segmentation of skin cancer lesions. 

By utilizing a fine-tuned **Mask R-CNN** architecture, the model assists in dermatological analysis by not only classifying lesions but also highlighting their exact morphological boundaries, offering a robust second opinion tool for medical professionals.

## 🧠 Model Architecture & Methodology
The core of this project relies on adapting a state-of-the-art vision model to medical imagery:
- **Backbone:** `ResNet50-FPN` (Feature Pyramid Network) pre-trained on the COCO dataset. It provides excellent multi-scale feature extraction, crucial for detecting lesions of varying sizes.
- **Custom ROI Heads:** 
  - The default Box Predictor was replaced with a `FastRCNNPredictor` configured for **3 classes** (Background, Benign, Malignant).
  - The Mask Predictor was customized using a `MaskRCNNPredictor` to generate pixel-precise binary masks for the identified regions of interest.
- **Training Strategy:** The model weights were updated using **Transfer Learning** (Fine-tuning), allowing the network to leverage its prior knowledge of shapes and edges while learning the specific visual patterns of melanocytic and non-melanocytic skin lesions.

## ⚙️ Technical Stack & Hyperparameters
- **Frameworks:** PyTorch, Torchvision
- **Data Processing:** OpenCV, Pycocotools, PIL, Matplotlib
- **Dataset:** Medical images annotated with precise polygons via Roboflow, exported in standard `COCO JSON` format.
- **Optimizer:** SGD (Stochastic Gradient Descent) with Momentum (0.9) and Weight Decay (0.0005).

## 📊 Core Features
1. **Accurate Object Detection:** Generates tightly bound boxes around identified skin lesions.
2. **Instance Segmentation:** Produces high-resolution, pixel-level binary masks outlining the exact topology of the tumor.
3. **Multi-Class Classification:** Differentiates between `Benign` and `Malignant` instances with high confidence scores.
4. **Visual Analytics:** Outputs a comprehensive 3-panel visual analysis:
   - Original Medical Image
   - Overlaid Detection & Segmentation Mask
   - Isolated Binary Mask (B&W) for pure morphological study.

## 🚀 Results & Inference
The model processes the input medical images and provides clear, interpretable results for medical evaluation. The pipeline successfully filters out low-confidence predictions, ensuring only high-probability lesions are flagged.
<img width="1294" height="440" alt="Screenshot 2026-07-07 070524" src="https://github.com/user-attachments/assets/84914136-9d61-4cdd-81e0-867cec03e6bc" />
<img width="1295" height="447" alt="Screenshot 2026-07-07 070714" src="https://github.com/user-attachments/assets/7c3acb5a-36fa-405d-bb4e-28d1b1f78c8c" />
##
