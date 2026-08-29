# 🩸 HemoScan AI

HemoScan AI is an AI-powered anemia detection web application that identifies low hemoglobin levels through multiple diagnostic input methods and generates instant health reports. Built with HTML, CSS, JavaScript, and a Java Spring Boot backend, the platform is designed for educational and clinical screening purposes.

## 🔗 Live Demo

- **App (Frontend):** https://dashing-wisp-cac6c6.netlify.app
- **API (Backend):** https://hemoscan-api.onrender.com

> Note: Hosted on free tier — first request after inactivity may take 30–50 seconds to load.

## 📖 Overview

Anemia is commonly under-diagnosed due to limited access to lab testing. HemoScan AI addresses this by combining manual blood parameter analysis with visual AI-based screening — through eye (conjunctiva) and palm image analysis — to estimate hemoglobin levels and flag potential anemia risk, along with personalized recommendations.

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 JWT Authentication | Secure user login and registration using JSON Web Tokens. |
| 🩺 Manual Blood Parameter Analysis | Users can manually enter values such as Hemoglobin, Hematocrit, MCV, MCH, MCHC, RBC, RDW, Serum Iron, Ferritin, and Transferrin Saturation for AI-based evaluation. |
| 👁️ Visual AI — Eye Analysis | Detects signs of anemia through image analysis of the eye (conjunctiva pallor). |
| ✋ Visual AI — Palm Analysis | Detects signs of anemia through image analysis of the palm. |
| ⚡ Instant AI Diagnosis | Generates an immediate diagnosis with an AI confidence score based on submitted data. |
| 📋 Personalized Recommendations | Provides actionable health recommendations based on detected results. |
| 🕒 Test History | Maintains a record of all previous test results for tracking over time. |
| 👤 User Profiles | Each patient has a dedicated profile to manage their test data. |
| 📊 Dashboard Overview | Displays total tests taken, anemia detection summary, normal results, and most recent test at a glance. |

## 🗂️ Project Structure

```
hemo-app/
├── backend/             # Java Spring Boot backend (APIs, auth, AI diagnosis logic)
├── frontend/            # HTML, CSS, and JavaScript client interface
└── README.md            # Project documentation
```

## 🔄 Application Flow

1. Users register/login securely via JWT-based authentication.
2. From the Dashboard, users can view a summary of their test history and health status.
3. Users can start a **New Analysis** by:
   - Manually entering blood parameters (Hemoglobin, MCV, MCH, Ferritin, etc.), or
   - Using Visual AI to analyze eye or palm images.
4. The system processes the input and instantly returns:
   - Anemia detection result (Detected / Not Detected)
   - AI confidence score
   - Key parameter breakdown
   - Personalized recommendations
5. All results are saved to Test History and reflected on the Dashboard.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Java, Spring Boot |
| Database | H2 (in-memory) |
| Auth | JWT (JSON Web Tokens) |
| Deployment | Docker, Render (backend), Netlify (frontend) |

## 🚀 Running Locally

**Prerequisites:** Java 17, Maven

```bash
git clone https://github.com/nandhini-1330/hemoscan-api.git
cd hemoscan-api
./mvnw spring-boot:run
```

App runs on `http://localhost:8080`

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and get JWT |
| POST | `/api/analysis` | Submit analysis |
| GET | `/api/analysis` | Get analysis history |

## 🐳 Docker

```bash
docker build -t hemoscan-api .
docker run -p 8080:8080 hemoscan-api
```

## 📸 Screenshots

**Dashboard** — Displays total tests, anemia detection summary, normal results, most recent test, and general information about anemia.

**New Analysis** — Allows manual entry of blood parameters and returns an instant AI diagnosis with confidence score and recommendations.
<img width="1918" height="882" alt="image" src="https://github.com/user-attachments/assets/769e3980-9d55-4aa5-b84a-6d9b22044927" />

## 👤 Author

**Nandhini G S**
Final-year B.Tech IT student
