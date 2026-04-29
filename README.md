# SpotCheck: Smart Parking Auditor 🚗

![Computer Vision](https://img.shields.io/badge/Task-Instance_Segmentation-blue)
![PyTorch](https://img.shields.io/badge/Framework-PyTorch-orange)
![Deep Learning](https://img.shields.io/badge/Model-Mask_R--CNN-green)

## 📌 Project Overview
**SpotCheck** ek advanced AI system hai jo parking lots ki auditing ko automate karta hai. Yeh project **Mask R-CNN** architecture ka istemal karte hue static images se parking spaces ko identify karta hai aur unki occupancy (availability) detect karta hai. Yeh system sirf boxes nahi banata balki exact pixel-level masks provide karta hai.

## 🚀 Key Features
- **Instance Segmentation:** Har parking spot ki exact boundary detect karta hai.
- **Occupancy Classification:** Spots ko teen categories mein divide karta hai: 
  - `free_parking_space` (Khali)
  - `not_free_parking_space` (Bhari hui)
  - `partially_free_parking_space` (Partial blocked)
- **High Accuracy:** Static images ke liye optimized.

## 📊 Dataset & Model Weights
Chunke deep learning models aur images ka size bada hota hai, isliye poora dataset aur trained weights Kaggle par host kiye gaye hain.

**Yahan se download karein:**
👉 https://www.kaggle.com/datasets/moeeznisar/spotcheck-smart-parking-auditor-using-mask-rcnn

## 📂 Repository Structure
GitHub par sirf core code aur configuration files rakhi gayi hain:
```text
├── data/
│   ├── parking.csv      # Metadata and file mapping
│   └── annotations.xml  # Polygonal ground-truth labels (CVAT format)
├── SpotCheck_Model.ipynb # Main Training & Inference Notebook
└── README.md            # Project Documentation
🛠️ Tech Stack
Framework: PyTorch / torchvision

Model Architecture: Mask R-CNN (ResNet-50-FPN backbone)

Data Handling: OpenCV, PIL, Pandas

Annotations: CVAT (Version 1.1)

Developed by Moeez Nisar
