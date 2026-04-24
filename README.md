# 🚀 Fuel AI Predictor (Physics + Machine Learning)

A hybrid AI system that predicts motorcycle fuel consumption using **real physics modeling + machine learning**.

---

## 📱 Mobile App

Built with **Flutter**, the app allows users to input:

* Distance traveled
* Average speed
* Load weight
* Engine CC

and instantly predicts fuel consumption.

---

## 🧠 AI Model

Instead of using only raw ML, this system combines:

* Physics-based fuel efficiency modeling
* Speed drag (v² effect)
* Load resistance
* Engine displacement behavior
* Linear Regression ML model

---

## ⚙️ Tech Stack

* Python (Flask API)
* Scikit-learn (Linear Regression)
* Pandas / NumPy
* Flutter (Mobile UI)
* REST API

---

## 📊 Model Performance

* R² Score: ~0.94
* Low prediction error (MAE ~0.15L)

---

## 🧪 Architecture

```
Flutter App → Flask API → ML Model → Prediction
```

---

## 📸 Screenshots

<img width="2220" height="1232" alt="Screenshot 2026-04-24 211529" src="https://github.com/user-attachments/assets/b67fd3fa-1b03-40fe-979d-f5174988bcfb" />
<img width="404" height="751" alt="Screenshot 2026-04-24 210622" src="https://github.com/user-attachments/assets/90eb18b1-e3fc-4832-bdb7-d9741cca01ae" />
<img width="224" height="142" alt="Screenshot 2026-04-24 211055" src="https://github.com/user-attachments/assets/7620700b-ca51-4a77-b83c-9a32d932a834" />
<img width="1155" height="231" alt="Screenshot 2026-04-24 210557" src="https://github.com/user-attachments/assets/be50dbd4-283d-4ffa-963d-6f7b512bda7a" />


---

## 🔥 Key Idea

This project simulates real-world fuel consumption using a **physics-informed machine learning approach**, making predictions more realistic than traditional ML-only models.

---

## 🚀 Future Improvements

* GPS-based live tracking
* Route-based fuel prediction
* Deep learning model upgrade
* Real vehicle integration (IoT)

---

## 📦 Setup

### Backend

```
pip install -r requirements.txt
python app.py
```

### Mobile

```
flutter pub get
flutter run
```

---

## 👨‍💻 Author
CodeKronos
Built as a personal AI + mobile engineering project.
