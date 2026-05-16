# Traffic Sign Recognition using CNN

## 📌 Project Overview

This project uses a Convolutional Neural Network (CNN) to recognize and classify traffic signs from images. The model is trained using the German Traffic Sign Recognition Benchmark (GTSRB) dataset and achieves high accuracy in identifying 43 different traffic sign classes.

---

## 🚀 Features

* Traffic sign image classification
* CNN-based deep learning model
* Image preprocessing using OpenCV
* Real-time prediction on uploaded images
* Accuracy and loss visualization
* Confidence score prediction

---

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn

---

## 📂 Dataset

Dataset Used: GTSRB (German Traffic Sign Recognition Benchmark)

Kaggle Dataset:
[https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign](https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign)

---

## ⚙️ Project Workflow

1. Download and extract dataset
2. Load traffic sign images
3. Preprocess images
4. Train CNN model
5. Evaluate model accuracy
6. Save trained model
7. Predict uploaded traffic sign images

---

## 🧠 CNN Architecture

* Conv2D Layer
* ReLU Activation
* MaxPooling Layer
* Dropout Layer
* Flatten Layer
* Dense Layer
* Softmax Output Layer

---

## 📊 Model Performance

* Training Accuracy: ~98%
* Test Accuracy: ~99.4%

---

## ▶️ How to Run

```bash
pip install tensorflow keras opencv-python matplotlib numpy pandas scikit-learn
```

Run the notebook:

```bash
jupyter notebook
```

Open:

```bash
Traffic_sign_recognition.ipynb
```

---

## 📸 Prediction Example

The model predicts:

* Traffic sign class
* Traffic sign name
* Confidence percentage

Example Output:

```python
Predicted Class: 17
Traffic Sign: No entry
Confidence: 99.2%
```

---

## 💡 Future Improvements

* Real-time webcam detection
* Mobile app integration
* Traffic video analysis
* Deployment using Flask or Streamlit

---

## 👨‍💻 Author

Ganga Vijay

---

## ⭐ Conclusion

This project demonstrates how CNN-based deep learning can accurately recognize traffic signs and support intelligent transportation and autonomous driving systems.
