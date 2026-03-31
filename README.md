# Citrus Disease Classification (EfficientNet-B0)

A deep learning project to classify citrus leaf diseases using PyTorch and Transfer Learning.

## 📊 Results
* **Accuracy:** 99.0%
* **Macro F1-Score:** 0.9899
* **Classes:** Blackspot, Canker, Greening, Healthy, Melanose, and Other.

## 📈 Evaluation
### Confusion Matrix
![Confusion Matrix](Confusion_Matrix.png)

### ROC Curve
![ROC Curve](roc_curve.png)

## 🛠️ Tech Stack
* **Framework:** PyTorch
* **Model:** EfficientNet-B0
* **Environment:** Google Colab

## 🚀 Quick Start
1. **Clone the repo** and ensure you have `torch`, `torchvision`, and `Pillow` installed.
2. **Load the model:**
```python
import torch
model = torch.load('best_citrus_model.pth')
model.eval()
