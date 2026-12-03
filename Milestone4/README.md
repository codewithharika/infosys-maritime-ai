# 🚢 FreightQuote AI – Agentic AI for Maritime Freight Pricing and Route Optimization

## 📌 Project Overview

FreightQuote AI is an Agentic AI-powered maritime logistics platform designed to improve freight pricing, shipping route optimization, vessel monitoring, and shipment management.

The platform integrates multiple intelligent AI agents, machine learning models, predictive analytics, and real-time data processing to support smarter maritime logistics decisions.

It provides an integrated solution for freight rate prediction, route planning, weather monitoring, customs compliance, risk assessment, and automated alerts.

## 🎯 Key Features

- **Intelligent Freight Pricing:** Predict freight costs and analyze pricing trends.
- **Route Optimization:** Identify efficient shipping routes and alternative routes.
- **Vessel Tracking:** Monitor vessel movements and shipment progress.
- **Weather Monitoring:** Analyze weather conditions and identify potential shipping risks.
- **Customs Compliance:** Verify shipping documentation and customs requirements.
- **Agentic AI Copilot:** Answer user queries and assist with logistics-related decisions.
- **Digital Twin Simulation:** Perform scenario-based analysis and evaluate operational risks.
- **Automated Alerts:** Generate notifications for important operational events.
- **Reports and Analytics:** Generate reports and analyze logistics performance.

## 🤖 Agentic AI Architecture

The platform uses specialized AI agents to handle different operational tasks.

| Agent | Responsibility |
|---|---|
| Route Agent | Shipping route optimization |
| Weather Agent | Weather monitoring and risk assessment |
| Pricing Agent | Freight price prediction |
| Customs Agent | Customs documentation and compliance |
| Margin Agent | Profit margin analysis |
| Document Agent | Document and PDF report generation |
| Alert Agent | Notifications and automated alerts |

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Backend:** FastAPI, Uvicorn
- **Machine Learning:** Scikit-learn
- **AI Models:** Qwen2.5, NLLB-200
- **AI Framework:** LangGraph
- **Data Processing:** Pandas, NumPy, SciPy
- **Database:** SQLite
- **Visualization:** Matplotlib, ECharts, Leaflet
- **Deployment:** Docker, Google Colab
- **Other Libraries:** Transformers, Sentence Transformers, ReportLab

## 🐳 Docker Deployment

The application was also containerized and executed using Docker.

### Build Docker Image

```bash
docker build -t freightquote-ai .
```

### Run Docker Container

```bash
docker run -d -p 8000:8000 --name freightquote-ai freightquote-ai
```

### Verify Running Container

```bash
docker ps
```

### Access the Application

```text
http://localhost:8000
```

## 📸 Application Screenshots

The following screenshots demonstrate the user interface and major functionalities of FreightQuote AI.

Add your screenshots inside a folder named `screenshots` in your GitHub repository.

### 1. Dashboard

![Dashboard](screenshots/dashboard.png)

### 2. Freight Pricing

![Freight Pricing](screenshots/freight-pricing.png)

### 3. Route Optimization

![Route Optimization](screenshots/route-optimization.png)

### 4. AI Copilot

![AI Copilot](screenshots/ai-copilot.png)

### 5. Weather Monitoring

![Weather Monitoring](screenshots/weather-monitoring.png)

### 6. Vessel Tracking

![Vessel Tracking](screenshots/vessel-tracking.png)

### 7. Reports and Analytics

![Reports and Analytics](screenshots/reports.png)


## 🚀 Project Outcome

FreightQuote AI demonstrates the integration of Agentic AI, Machine Learning, and modern backend technologies to address challenges in maritime logistics.

The platform aims to simplify freight pricing, improve shipping route decisions, enhance operational visibility, and support intelligent logistics management through automated AI-powered assistance.

---

## 👥 Project Collaborators

The project was developed collaboratively, with each team member contributing to different modules, integrations, and functionalities.

| S.No | Collaborator Name | Role / Responsibility |
|---|---|---|
| 1 | Gollapelli Harika | Docker implementation, system integration, and bringing Milestone 4 to its final stage. |
| 2 | Chetana Kulkarni | Docker implementation and identifying 200+ questions that the Copilot could not initially answer, followed by incorporating them into its knowledge base. |
| 3 | Yesaswi Sushma Peela | User Interface (UI) design and development. |
| 4 | Sneha Tripathi | Model fine-tuning and performance improvement. |
| 5 | Alisetti Ranga Triveni | Project presentation (PPT) preparation. |

---
**Project:** FreightQuote AI  
**Domain:** Artificial Intelligence | Machine Learning | Maritime Logistics  
