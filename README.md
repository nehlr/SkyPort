# SkyPort - Urban Air Mobility & eVTOL Management Platform


SkyPort is a comprehensive Urban Air Mobility (UAM) platform designed to manage, route, and analyze eVTOL (Electric Vertical Takeoff and Landing) operations. It features a dual-interface system serving both **Passengers** (for booking and routing) and **Aviation Experts** (for spatial analysis and vertiport management).

## ✨ Key Features

### 👤 Passenger Portal
* **Dynamic Route Planning:** Real-time eVTOL routing between vertiports considering No-Fly Zones (NFZ) and active NOTAMs.
* **Booking & Boarding:** Seamless flight booking experience with digital boarding pass generation.
* **Interactive Maps:** High-performance Mapbox/MapLibre integrations for visualizing flights, routes, and vertiports.

### 🔬 Expert & Admin Dashboard
* **Advanced Spatial Analysis:** MCDM (Multi-Criteria Decision Making) analysis using AHP and TOPSIS for optimal vertiport site selection.
* **Airspace Management:** Real-time integration and visualization of Controlled Airspace, No-Fly Zones, and NOTAMs.
* **Environmental Data:** Live weather service integration to assess flight feasibility.
* **Heatmaps & Reporting:** Generates dynamic heatmaps and PDF reports for geospatial analysis.

## 🛠️ Technology Stack

**Frontend:**
* React.js (Context API, Hooks)
* Tailwind CSS (Responsive & Modern UI)
* Mapbox GL JS / React Map GL (Geospatial Visualization)

**Backend & Data Science:**
* Python (FastAPI / Flask)
* PostGIS & PostgreSQL (Spatial Database)
* OSMnx (OpenStreetMap Network Analysis)
* Pandas & GeoPandas (Data Processing)

## 🚀 Getting Started

### Prerequisites
* Node.js (v16+)
* Python (v3.9+)
* PostgreSQL with PostGIS extension

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/nehlr/SkyPort.git
   cd SkyPort
