# 🎧 Speech vs Noise Classification using MFCC + ML

## 🚀 Overview
This project demonstrates how raw audio signals can be transformed into meaningful features (MFCC) and used to train a machine learning model for classification.

The model distinguishes between:
- Clean speech signals
- Noisy (distorted) speech signals

---

## 🧠 Key Concepts Used
- MFCC (Mel Frequency Cepstral Coefficients)
- Audio Signal Processing
- Feature Scaling
- Data Augmentation (Noise Injection)
- Machine Learning (Random Forest)

---

## ⚙️ Methodology

### 1. Feature Extraction
- Extracted **20 MFCC features** per audio sample
- Converted variable-length audio into fixed-length vectors

### 2. Data Augmentation
- Generated noisy samples by adding **Gaussian noise**
- Improved model robustness

### 3. Model
- Used **RandomForestClassifier**
- Handles non-linear feature relationships well

---

## 📊 Results

- Accuracy: **~100% (on small dataset)**
- Balanced performance across classes

> Note: High accuracy is due to controlled dataset and synthetic noise. Real-world performance may vary.

---

## 📈 Visualization

- Log-Mel Spectrogram used to visualize audio frequency patterns
- Helps understand speech vs noise differences

---

## 🛠️ Tech Stack

- Python
- Librosa
- Scikit-learn
- NumPy
- Matplotlib

---

## 💡 Key Learnings

- Importance of feature engineering in audio ML
- Impact of data augmentation
- Handling small datasets effectively
- Understanding model behavior vs overfitting

---

## 🔗 Future Improvements

- Use real-world noise datasets (UrbanSound8K)
- Replace ML model with CNN/Deep Learning
- Deploy as real-time audio classification system

---

## 👩‍💻 Author
Kritika