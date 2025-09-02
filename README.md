# 🩻 COVID-19 Detection from Chest X-Ray Images

## 📌 Overview
This project applies **deep learning models** to detect COVID-19 from chest X-ray images.  
We trained and compared five different architectures:  
- Custom CNN  
- VGG16  
- ResNet50  
- DenseNet121  
- MobileNetV2  

✅ Achieved **89% accuracy** with Custom CNN  
✅ Achieved **0.98 AUC** with DenseNet121 (best model)  

---

## 🛠 Tech Stack
- Python  
- TensorFlow / Keras  
- Scikit-learn  
- Pandas, NumPy  
- Matplotlib, Seaborn  

---

## 📂 Dataset
The dataset contains **672 chest X-ray images**:  
- 453 train images  
- 219 test images  

> ⚠️ Due to copyright, dataset is not included in this repo.  
👉 You can download it from [Kaggle COVID-19 Chest X-Ray Dataset](https://www.kaggle.com/datasets/akhilkasare/covid19-chest-xray-detection/code).  

---

## ⚙️ Model Training
- Images preprocessed (resized, normalized).  
- Data augmentation applied for generalization.  
- Models trained using **binary classification (COVID vs Non-COVID)**.  

---

## 🚀 Models Implemented
1. **Custom CNN** → 89% accuracy  
2. **VGG16** → transfer learning, improved results  
3. **ResNet50** → deeper residual layers  
4. **DenseNet121** → uses dense connections to strengthen feature propagation and reduce parameters
5. **MobileNetV2** → efficient for deployment on edge devices  

---

## 📊 Results
- Custom CNN worked well on small dataset.  
- Transfer learning models significantly boosted accuracy.  
- DenseNet121 outperformed others, making it ideal for medical use cases.  

---

## 🧑‍💻 How to Run

1. Clone the repository:
    ```bash
    git clone https://github.com/riyakansal04/covid19-chest-xray-detection.git
    cd covid19-chest-xray-detection

2.Install dependencies:
  ```bash
  pip install -r requirements.txt

3.Run the Jupyter Notebook:
  ```bash
  jupyter notebook covid_cnn.ipynb

---

## 📌 Future Work
1. Deploy trained model as a Flask/Streamlit web app
2. Expand dataset for better generalization
3. Explore Vision Transformers (ViT) for medical imaging

## 👩‍💻 Author
**Riya Kansal**  
[LinkedIn](https://www.linkedin.com/in/riya-kansal-963042268/) • [GitHub](https://github.com/riyakansal04)
