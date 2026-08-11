# 🌾 AgriGuard AI — AI Crop Doctor & Climate Advisory Engine

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20JS%20ES6%2B-orange.svg)](https://developer.mozilla.org/)
[![API](https://img.shields.io/badge/Weather%20API-Open--Meteo-blue.svg)](https://open-meteo.com/)
[![i18n](https://img.shields.io/badge/Multilingual-EN%20%7C%20TE%20%7C%20HI-brightgreen.svg)](#-multilingual-support-i18n)
[![Status](https://img.shields.io/badge/Production-Ready-success.svg)](#)

> **AgriGuard AI** is a real-time, weather-aware agricultural decision support system designed for farmers, field agents, and agronomists. It combines computer vision plant pathology identification with live micro-climate forecasts to provide safe, highly optimized crop treatment advisories.

---

## 🌟 Key Features

### 1. 🔍 AI Crop Leaf Pathology Diagnosis
* **Visual Symptom Detection:** Analyzes uploaded leaf imagery or camera captures for fungal, bacterial, and viral disease lesions.
* **Pathogen Profiling:** Delivers disease identity, scientific taxonomy (e.g., *Alternaria solani*, *Magnaporthe oryzae*), confidence percentage, and detailed visible symptom checklists.
* **Pre-Loaded Sample Presets:** Includes instant sample cases for **Tomato Early Blight**, **Rice Leaf Blast**, **Wheat Stripe Rust**, **Corn Northern Leaf Blight**, and **Healthy Foliage**.

### 2. 🌤️ Live Micro-Climate & Geo-Aware Weather Engine
* **GPS & Regional Search:** Uses browser geolocation (GPS) or city/village text search (e.g., *Guntur*, *Hyderabad*) to determine field coordinates.
* **Real-Time Hourly Weather:** Connects to the Open-Meteo Weather API for live temperature, relative humidity, wind speed, wind gusts, and precipitation probability forecasts.
* **Offline Resilient:** Automatically falls back to localized agronomic mock data if network connections or weather APIs are unavailable.

### 3. ⏰ Smart Action Window & Spray Safety Calculator
* **Weather-Aware Spray Timing:** Evaluates 4 key environmental safety factors:
  * ☔ **Rain Wash-off Risk:** Prevents costly pesticide runoff.
  * 💨 **Wind Drift Velocity:** Minimizes spray drift to non-target areas.
  * 💧 **Humidity Absorption:** Checks ideal cuticle absorption range (50%–85%).
  * 🌡️ **Thermal Evaporation:** Prevents high-heat chemical evaporation.
* **Next 24-Hour Spray Forecast:** Visual timeline indicating **Safe**, **Caution**, or **Danger** spray windows for every hour.
* **Live Countdown Timer:** Displays precise countdown to the next optimal, weather-safe treatment window.

### 4. 🛡️ Actionable Agronomic Treatment Plans
* **Dual Treatment Strategy:** Provides both conventional **Chemical Fungicides/Pesticides** with exact dosage instructions and **Organic/Biological** alternatives (*Neem Oil, Trichoderma viride*).
* **Field Execution Guide:** Step-by-step application best practices (nozzle selection, PPE safety, foliage coverage).
* **Cultural Prevention & Avoidance:** Specific guidance on irrigation management, crop rotation, and actions to avoid (e.g., avoiding excess nitrogen during active blights).

### 5. 🌐 Multilingual Support (i18n)
* Instant dynamic language switching across the full interface:
  * 🇬🇧 **English**
  * 🇮🇳 **తెలుగు (Telugu)**
  * 🇮🇳 **हिन्दी (Hindi)**

### 6. 📂 History Drawer & Report Export
* **LocalStorage History:** Automatically saves past diagnostic reports with timestamped weather and disease profiles.
* **Export & Print:** Allows farmers and agronomy advisors to print or save complete reports as PDFs for offline record-keeping.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Farmer Input] --> B[Leaf Photo / Camera Capture]
    A --> C[Location / Geolocation GPS]
    
    B --> D[Visual Pathology Engine]
    C --> E[Open-Meteo Weather API]
    
    D --> F[Disease & Confidence Score]
    E --> G[24-Hour Micro-Climate Forecast]
    
    F --> H[Agronomic Decision Matrix]
    G --> H
    
    H --> I[Smart Action Spray Window]
    H --> J[Dosage & Treatment Advisory]
    
    I --> K[Interactive Agronomy Dashboard]
    J --> K
    K --> L[PDF Export / History Storage]
```

---

## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend Framework** | HTML5, Modern Vanilla JavaScript (ES6+) |
| **Styling & Theme** | Custom Vanilla CSS (Design Tokens, Glassmorphism, Dark/Light Elements) |
| **Typography** | Google Fonts (*Outfit* & *Inter*) |
| **Icons & Visuals** | Inline Scalable Vector Graphics (SVG) |
| **Weather Integration**| Open-Meteo Forecast REST API |
| **Storage & State** | Web Browser `localStorage` API |

---

## 📁 Folder Structure

```text
AgriGuard-AI/
├── index.html          # Main HTML structure, layout, & multilingual markup
├── style.css           # Modern design system, Glassmorphism UI & responsive styles
├── script.js           # Core application logic, weather API, i18n & diagnosis engine
├── assets/             # Preset crop sample images & icons
│   ├── tomato_early_blight.png
│   └── rice_leaf_blast.png
└── README.md           # Project documentation
```

---

## 🚀 Quick Start Guide

Since **AgriGuard AI** is built with zero runtime framework overhead, you can run it directly in any modern web browser without needing `npm` or complex build tools.

### Option 1: Direct File Launch
1. Download or clone this repository:
   ```bash
   git clone https://github.com/your-username/agriguard-ai.git
   cd agriguard-ai
   ```
2. Double click `index.html` to open it in your default web browser (Chrome, Edge, Firefox, Safari).

### Option 2: Local Web Server (VS Code Live Server / Python)
* **Using Python HTTP Server:**
  ```bash
  python -m http.server 8000
  ```
  Open your browser at `http://localhost:8000`.

* **Using VS Code Live Server Extension:**
  Right-click `index.html` in VS Code and select **"Open with Live Server"**.

---

## 🌾 Supported Preset Sample Crops

| Crop | Disease Identified | Pathogen Type | Risk Level |
| :--- | :--- | :--- | :--- |
| 🍅 **Tomato** | Early Blight | *Alternaria solani* (Fungal) | `HIGH RISK` |
| 🌾 **Rice / Paddy** | Leaf Blast | *Magnaporthe oryzae* (Fungal) | `MEDIUM RISK` |
| 🌾 **Wheat** | Stripe Rust | *Puccinia striiformis* (Fungal) | `MEDIUM RISK` |
| 🌽 **Corn / Maize** | Northern Leaf Blight | *Exserohilum turcicum* (Fungal) | `HIGH RISK` |
| 🌿 **Cotton / Foliage**| Healthy Foliage | N/A (Optimal Plant Health) | `HEALTHY` |

---

## 📖 How to Use

1. **Step 1: Upload Crop Leaf Photo**
   - Drag & drop a photo, browse your files, or tap **Use Camera** on mobile.
   - Alternatively, select any of the **Instant Judge Demo Presets** at the top.
2. **Step 2: Set Location**
   - Click **Use My Current Location (GPS)** or enter your village/city name.
3. **Step 3: Analyze Crop & Weather**
   - Click **Analyze Crop & Weather**.
   - Review the AI pathology diagnosis, confidence level, recommended spray window, and safe treatment steps.
4. **Step 4: Export or Save**
   - Click **Export Report (PDF)** or review past scans in the **History** drawer.

---

## 🛡️ License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🤝 Acknowledgments & Credits

* **Weather Data:** Powered by [Open-Meteo Weather API](https://open-meteo.com/).
* **Fonts & Icons:** Google Fonts (*Outfit*, *Inter*) & Lucide vector iconography.
* **Agronomic Guidelines:** Standard agricultural extension pathogen reference models.

---
*Built for sustainable farming and climate-resilient agriculture.* 🌿
```
