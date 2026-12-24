<div align="center">

# 🌍 ECO LENSE (EcoWatch Intelligence)

[![Published with Repocoy](./.repocoy/verified-badge.svg)](https://repocoy.com)

### AI-Powered Real-Time Environmental Intelligence & Satellite Monitoring Platform

[![Status](https://img.shields.io/badge/STATUS-ACTIVE%20PROTOTYPE-emerald?style=for-the-badge&logo=satellite)](https://github.com/)
[![Engine](https://img.shields.io/badge/ENGINE-GEMINI%20AI%20%2B%20EARTH%20ENGINE-cyan?style=for-the-badge&logo=google)](https://github.com/)
[![Stack](https://img.shields.io/badge/STACK-REACT%20%2B%20EXPRESS%20%2B%20TS-blue?style=for-the-badge&logo=typescript)](https://github.com/)

*Translating complex climate telemetry, satellite imagery, and ecological risk data into actionable intelligence for schools and communities.*

</div>

---

## 🚀 Overview

**Eco Lense** is an advanced, real-time environmental intelligence platform built to monitor ecological anomalies from a satellite perspective. Initially calibrated for regional and ecological concerns within Ghana—specifically targeting critical crises like illegal mining (**Galamsey**) water pollution, air quality degradation, and forest reserve canopy loss—Eco Lense integrates cutting-edge multispectral satellite remote sensing with Google's Gemini AI.

Developed by ** Kwesi Odum (KNUST STUDENT OF ENVIRONMENTAL SCIENCE DEPARTMENT)** EcoLense is built to empower students, researchers, and environmentalists with real-time geospatial monitoring tools. This public repository serves as the showcase for the core documentation, architecture notes, and verified build record of The Original EcoLense Intelligence, while the underlying source code remains private.

---

## 🌟 Key Features

*   **🛰️ Multispectral Satellite Intelligence:** 
    *   **True-Color (VIS):** RGB baseline surface imagery.
    *   **Thermographic (LWIR/LST):** Radiometric heat flux and surface temperature anomaly mapping.
    *   **Panchromatic / SWIR (B&W):** Near-infrared albedo and moisture stress mapping.
*   **💧 Galamsey & Water Basin Tracking:** Real-time turbidity, suspended sediment, and heavy metal runoff monitoring across major river basins (Pra, Ankobra, Birim, Offin).
*   **💨 Air Quality & PM2.5 Telemetry:** Live tracking of particulate matter, nitrogen dioxide ($\text{NO}_2$), and carbon monoxide anomalies.
*   **🌳 Deforestation & Canopy Loss Detection:** NDVI-based vegetation health and forest reserve degradation alerts.
*   **🤖 Gemini AI Crisis Diagnosis:** Intelligent automated report generation, live crisis audio/data stream analysis, and instant DOCX/PDF export.
*   **🌐 Interactive 3D Geospatial Cockpit:** Powered by Three.js particle globe, Leaflet/MapLibre map overlays, and dynamic heatmaps.
*   **🗣️ Multilingual Support:** Fully accessible in **English**, **Asante Twi**, **French**, and **Hausa**.

---

## 🛠️ Technology Stack

*   **Frontend:** React 19, TypeScript, Tailwind CSS, Vite, Leaflet, MapLibre GL, Three.js, Recharts, Lucide Icons.
*   **Backend & Serverless:** Node.js, Express, TypeScript, esbuild (optimized for both local Node servers, Google Cloud Run, and Vercel Serverless Functions).
*   **Geospatial & AI APIs:** `@google/earthengine`, `@google/genai` (Gemini API), OpenWeather API, Turf.js.

---

## 📂 Project Structure

```tree
├── api/                  # Vercel serverless function entrypoints
├── public/               # Static assets, about.html, terms.html, privacy.html
├── src/                  
│   ├── App.tsx           # Main geospatial dashboard & command cockpit
│   ├── LandingPage.tsx   # 3D interactive particle globe landing interface
│   ├── TexturedGlobe.tsx # WebGL / Canvas textured globe renderer
│   └── services/         # Satellite cron & API integration services
├── server.ts             # Express REST API & Google Earth Engine proxy
├── package.json          # Dependencies & build scripts
└── vercel.json           # Vercel serverless configuration

## License

Repocoy documentation and visual artifacts are provided under **All Rights Reserved**.

---
_Curated via Repocoy Builder from a private repository. Proprietary source code remains private and excluded._