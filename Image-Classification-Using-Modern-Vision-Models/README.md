# Image Classification Using Modern Vision Models

## Project Overview

This project implements and compares several state-of-the-art computer vision models for image classification using the CIFAR-10 dataset. The objective is to evaluate the performance of transformer-based, convolutional, and self-supervised learning models.

The project was implemented using PyTorch and executed on a Tesla T4 GPU environment.

---

## Models Implemented

* Vision Transformer (ViT)
* Swin Transformer
* ConvNeXt
* DINOv2
* MAE (Masked Autoencoder)
* EVA

---

## Dataset

**Dataset:** CIFAR-10

* Total Images: 60,000
* Training Images: 50,000
* Testing Images: 10,000
* Number of Classes: 10

All images were resized to **224 × 224** before training.

---

## Technologies Used

* Python
* PyTorch
* Torchvision
* Hugging Face Transformers
* TIMM
* NumPy
* Matplotlib
* Kaggle Notebook

---

## Methodology

1. Load and preprocess the CIFAR-10 dataset.
2. Resize images to 224 × 224.
3. Load pretrained models.
4. Replace the classification layer for 10 classes.
5. Train and evaluate each model.
6. Compare performance using accuracy and training time.

---

## Experimental Results

| Model                    | Test Accuracy | Training Time    |
| ------------------------ | ------------- | ---------------- |
| Vision Transformer (ViT) | 95.10%        | ~50 min          |
| ConvNeXt                 | 93.70%        | ~39 min          |
| Swin Transformer         | 92.02%        | ~37 min          |
| DINOv2                   | 80.09%        | ~39 min          |
| MAE                      | 94.10%        | ~30 min          |
| EVA                      | 94.10%        | ~30 min          |

---

## Project Structure

```text
├── README.md
├── requirements.txt
├── notebook.ipynb
├── graphs/
│   ├── vit_loss.png
│   ├── convnext_loss.png
│   ├── swin_loss.png
│   ├── dinov2_loss.png
│   ├── mae_loss.png
│   └── eva_loss.png
```

---

## Conclusion

This project demonstrates the effectiveness of modern vision architectures for image classification tasks. The study compares transformer-based, convolutional, and self-supervised approaches in terms of accuracy, computational cost, and training efficiency.
