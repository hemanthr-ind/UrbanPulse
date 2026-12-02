# UrbanPulse

**AI-Powered Smart City Issue Management Platform**

UrbanPulse is a civic issue management platform designed to help identify, analyze, prioritize, and manage urban infrastructure problems such as potholes and waste.

Instead of simply collecting issues, UrbanPulse focuses on determining **which problems need attention first** based on their severity and impact.

> **UrbanPulse — From identifying problems to prioritizing what needs to be fixed first.**

## 🔗 Links

- **Live Demo:** https://vibecoder-urbanpulse.onrender.com
- **Source Code:** https://github.com/hemanthr-ind/vibecoder-urbanpulse

## 🚀 How It Works

**Report → Analyze → Prioritize → Assign → Resolve**

1. **Report** — Submit an urban issue with an image and location.
2. **Analyze** — AI analyzes the submitted image and identifies the issue and its severity.
3. **Prioritize** — Issues are organized based on their priority and impact.
4. **Assign** — Administrators can assign issues to field officers.
5. **Resolve** — Field officers update the issue status as work progresses.
6. **Monitor** — Administrators can track issues and their progress through the dashboard.

## ✨ Key Features

- AI-powered issue analysis using Google Gemini
- Smart issue prioritization
- Image-based issue assessment
- Location-based issue reporting
- Interactive map visualization
- Centralized admin dashboard
- Field officer assignment
- Issue status tracking
- Issue monitoring and analytics

## 🧠 AI-Powered Analysis

UrbanPulse uses the **Google Gemini API** to analyze images submitted with civic issues.

The AI-assisted analysis helps identify the type and severity of an issue. This information is then used to help determine its priority.

This allows UrbanPulse to move beyond simply identifying problems and focus on **what should be addressed first**.

## 📊 Dashboard

The dashboard provides a centralized view of urban issues and their current priority and status.

Administrators can view issues, check their locations, manage priorities, assign issues to field officers, and monitor their progress.

## 🛠️ Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend:** Node.js, Express.js
- **AI:** Google Gemini API
- **Maps:** Leaflet
- **Deployment:** Render

## 💻 How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/hemanthr-ind/vibecoder-urbanpulse.git
cd vibecoder-urbanpulse
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key
SESSION_SECRET=your_secret
```

Replace the values with your own credentials.

**Do not commit your `.env` file or API keys to GitHub.**

### 4. Start the Development Server

```bash
npm run dev
```

The application will start on the local development server. Open the URL shown in your terminal to access UrbanPulse.

## 🔐 Environment Variables

UrbanPulse requires environment variables for API access and application security.

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |
| `SESSION_SECRET` | Secret used for application sessions |

Never expose real API keys or secrets in the repository.

## 🎯 Project Goal

UrbanPulse aims to make urban issue management more structured by transforming scattered civic problems into prioritized, actionable information.

The goal is simple:

**Identify the problem. Understand its priority. Fix what matters first.**

## 📌 Project

**Live Application:**  
https://vibecoder-urbanpulse.onrender.com

**GitHub Repository:**  
https://github.com/hemanthr-ind/vibecoder-urbanpulse

---

**Report Smarter. Prioritize Better. Build Better Cities.**
