<!-- Header Animation -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=200&section=header&text=Predictive%20Maintenance%20Using%20ML&fontSize=36&fontColor=ffffff" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&pause=1000&color=2C5364&center=true&vCenter=true&width=800&lines=Early+Failure+Detection;Anomaly+Detection+with+Autoencoders;Explainable+AI+with+SHAP;Industrial+Predictive+Maintenance" />
</p>

---

## 📌 Problem Statement

Industrial machine failures lead to **unexpected downtime, high repair costs, and reduced operational efficiency**.  
Traditional maintenance strategies—**reactive** or **preventive**—either act too late or waste resources.

This project demonstrates a **data-driven Predictive Maintenance system** that anticipates machine failures **before they occur**, enabling **timely intervention, optimized maintenance schedules, and cost savings**.

---

## 🎯 Objectives

- Predict potential machine failures **early**
- Detect abnormal machine behavior using **unsupervised learning**
- Provide **explainable insights** into failure causes
- Quantify operational risk using a **unified risk score**
- Analyze **time-to-failure** using survival analysis

---

## 📊 Dataset

- **AI4I 2020 Predictive Maintenance Dataset**
- Industrial sensor readings including:
  - Air Temperature
  - Process Temperature
  - Rotational Speed (RPM)
  - Torque
  - Tool Wear
  - Failure labels

---


## 🔧 Feature Engineering

To capture deeper mechanical relationships, the following features were engineered:

- **Torque_RPM** = Torque × Rotational Speed  
- **ToolWear_Torque** = Tool Wear × Torque  
- **Temp_diff** = Process Temperature − Air Temperature  

These features help model **stress, thermal variation, and wear impact** more effectively.

---

## 🚨 Anomaly Detection (Autoencoders)

### 🔹 Standard Autoencoder
- Learns normal operating patterns
- High reconstruction error ⇒ potential anomaly

### 🔹 LSTM Autoencoder
- Captures **temporal dependencies**
- Ideal for **sequential machine sensor data**

📈 **Output:** Reconstruction error used as an anomaly score.

---

## 🌲 Failure Prediction (Random Forest)

- Supervised learning model
- Predicts **machine failure events**
- Acts as a **baseline + comparison model**
- Handles non-linearity and feature interactions well

---

## 🔍 Model Explainability (SHAP)



- SHAP values explain **why** a machine is predicted to fail
- Identifies **most influential sensor features**
- Enables **actionable maintenance decisions**

---

## ⚠️ Risk Scoring Framework

A **unified risk score** is created by combining:

- Autoencoder reconstruction error
- Critical SHAP-identified features

📊 This score helps:
- Rank machines by failure risk
- Identify **high-risk operational windows**
- Support **priority-based maintenance**

---

## ⏳ Survival Analysis (Cox Proportional Hazards)

- Models **time-to-failure**
- Estimates how sensor features affect machine lifespan
- Answers questions like:
  > *Which conditions accelerate failure over time?*

---

## 📈 Key Outcomes

✔ Early failure detection  
✔ Reduced false maintenance alerts  
✔ Transparent & explainable predictions  
✔ Scalable to real-time industrial systems  

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,tensorflow,sklearn,pandas,numpy,matplotlib,seaborn,jupyter" />
</p>

---

## 🚀 Applications

- Smart factories & Industry 4.0
- Manufacturing plants
- Predictive quality control
- Condition-based monitoring systems

---


