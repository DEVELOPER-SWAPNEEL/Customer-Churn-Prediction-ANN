<h1 align="center">🚀 Customer Churn Prediction using Artificial Neural Networks (ANN)</h1>

<p align="center">
  <img src="https://github.com/DEVELOPER-SWAPNEEL/Customer-Churn-ANN/assets/your_gif_here.gif" width="80" alt="Brain Animation" />
</p>

<p align="center">
  <b>A Deep Learning project leveraging Artificial Neural Networks (ANN) to predict customer churn based on telecom user data. Built using TensorFlow, Python, and data-driven insights. 📊</b>
</p>

---

## 🌟 Overview

Customer churn is one of the biggest challenges in the telecom industry.  
This project aims to **predict whether a customer will leave the service** based on behavioral and demographic features — using an **Artificial Neural Network (ANN)** for classification.

> 💡 This repository demonstrates data preprocessing, model building, evaluation, and visualization — everything a beginner to intermediate deep learning learner needs to know!

---

## 🧠 Key Features

✅ Data preprocessing (encoding, scaling, cleaning)  
✅ ANN architecture design using **TensorFlow & Keras**  
✅ Model training, evaluation & optimization  
✅ Real-world telecom dataset integration  
✅ Clear visualizations with **Matplotlib & Seaborn**  
✅ CPU and GPU-based execution supported  
✅ Modular Python code (ready for production or research)

---

## ⚙️ Tech Stack

| Category | Tools/Frameworks |
|-----------|------------------|
| **Language** | Python 🐍 |
| **Deep Learning** | TensorFlow, Keras |
| **Data Handling** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **IDE Used** | PyCharm 💻 |
| **Version Control** | Git & GitHub 🧩 |

---

## 🧩 Project Architecture

```mermaid
graph TD
A[Dataset] --> B[Data Preprocessing]
B --> C[Train-Test Split]
C --> D[ANN Model Building]
D --> E[Model Training]
E --> F[Evaluation & Visualization]
F --> G[Customer Churn Prediction]
🚀 Model Summary
Layer (type)	Output Shape	Parameters
Dense (Input)	(None, 64)	832
Dense (Hidden)	(None, 32)	2080
Dense (Output)	(None, 1)	33
Activation: ReLU, Output: Sigmoid
Optimizer: Adam, Loss: binary_crossentropy
📈 Training Visualization
<p align="center"> <img src="https://github.com/DEVELOPER-SWAPNEEL/Customer-Churn-ANN/assets/training_curve.gif" width="70%" alt="Training Curve Animation"/> </p>
💡 Results
Metric	Value
Accuracy	~82%
Loss	~0.38
Validation Accuracy	~80%
✅ The ANN successfully predicts customer churn trends with promising accuracy.
📊 These insights can help telecom companies retain customers efficiently.
🧠 Learnings
📘 Hands-on understanding of:
Neural network fundamentals
Backpropagation and optimization
Handling categorical data
Model performance tuning
💪 Gained practical exposure in:
ANN structure design
TensorFlow-based model deployment
Real-world business analytics integration
💻 Run This Project
# Clone this repository
git clone https://github.com/DEVELOPER-SWAPNEEL/Customer-Churn-ANN.git

# Navigate to the project folder
cd Customer-Churn-ANN

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook Customer_Churn_Prediction.ipynb
🏗️ Folder Structure
📦 Customer-Churn-ANN
 ┣ 📂 data
 ┃ ┗ 📄 telecom_churn.csv
 ┣ 📂 notebooks
 ┃ ┗ 📄 Customer_Churn_Prediction.ipynb
 ┣ 📂 images
 ┃ ┗ 📄 training_curve.png
 ┣ 📂 models
 ┃ ┗ 📄 churn_model.h5
 ┣ 📄 requirements.txt
 ┗ 📄 README.md
🧑‍💻 Author
Swapneel Purohit
📍 Computer Science & Systems Engineering @ KIIT
🎯 Passionate about AI, Deep Learning, and Scalable Cloud Systems
📬 Reach out: LinkedIn • Portfolio
⭐ Support
If you found this project helpful, consider giving it a ⭐ to show support!
Your feedback inspires more open-source learning projects like this. 🌱
<p align="center"> <img src="https://media.giphy.com/media/26gssIytJvy1b1THO/giphy.gif" width="180" alt="Thank you animation"/> </p>
<p align="center"> <b>“Machines learn from data, but growth comes from curiosity.” 🌌</b> </p> ```
