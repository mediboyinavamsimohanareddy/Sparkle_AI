# Sparkle AI — Intelligent Workspace Platform

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.3-brightgreen)
![React](https://img.shields.io/badge/React-18-blue)
![Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4)

Sparkle AI is a full-stack AI workspace platform built with **React (Vite)** and **Java 17 / Spring Boot**. It combines Google Gemini-powered chat, multi-format document and image analysis, voice interaction, and structured workspace organization in a clean, responsive interface.

<!-- Live demo link intentionally omitted until Render backend is verified running; re-enable once backend health check passes:
🌐 **Live Demo:** https://sparkle-ai-topaz.vercel.app
-->

---

## ✨ Key Features

- **AI Workspace Chat:** Multi-turn conversations powered by the **Google Gemini API** (OpenAI-compatible gateway), with Markdown and syntax-highlighted code rendering (`react-markdown`, `react-syntax-highlighter`).
- **Document & Image Analysis:** Upload and analyze **PDF, DOCX, TXT, CSV, PNG, and JPG** files — text is extracted server-side using **Apache PDFBox** (PDF) and **Apache POI** (DOCX).
- **Voice Interaction:** Hands-free **speech recognition** input and **text-to-speech** responses via the browser Web Speech API.
- **Workspaces & Folders:** Organize conversations and uploaded files into folders and project workspaces with persistent history.
- **AI Productivity Tools:** Document summarization, code generation, and image understanding in one workspace.
- **Modern, Responsive UI:** Dark/light themes, floating glass composer, and compact controls.

---

## 🧱 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 18, Vite, Axios, React Router DOM v6, React Markdown + GFM, React Syntax Highlighter, Lucide Icons, Custom CSS |
| **Backend** | Java 17, Spring Boot 3.2.3 (Spring Web, Spring Data JPA), Maven |
| **Document Parsing** | Apache PDFBox, Apache POI (OOXML) |
| **Database** | H2 (in-memory default, zero setup) or MySQL 8 (`mysql-connector-j`), configurable via env vars; SQL schema in `database/schema.sql` |
| **AI Gateway** | Google Gemini REST API (OpenAI-compatible endpoint), API key stored and used exclusively on the server |
| **Containerization** | Docker (multi-stage Maven build + JRE runtime) |

---

## 🏗️ Architecture

```text
React 18 + Vite Frontend (Port 5173)
      │  Axios REST API calls (/api/*, /uploads/*)
      ▼
Spring Boot 3 Backend (Port 8080)
 ├── REST Controllers (Chat, File, Image, Folder, Workspace, Health)
 ├── Service Layer (Chat, Document Parsing [PDFBox/POI], File Storage)
 ├── AiService → Google Gemini REST API
 └── Spring Data JPA Repositories
      │
      ▼
H2 In-Memory / MySQL Database + Local Upload Storage
```

Detailed documentation is included in the repository:
- 📘 [Architecture Documentation](docs/architecture.md)
- 📗 [API Documentation](docs/api-documentation.md)
- 📙 [Feature Details](docs/features.md)
- 🗄️ [Database Schema (SQL)](database/schema.sql)

---

## 📁 Project Structure

```text
Sparkle_AI/
├── backend/                     # Spring Boot 3 REST API (Java 17, Maven)
│   ├── src/main/java/com/novaai/
│   │   ├── config/              # CORS, web, and resource handlers
│   │   ├── controller/          # Chat, File, Image, Folder, Workspace, Health controllers
│   │   ├── service/             # AI gateway, document extraction, storage logic
│   │   ├── dto/                 # Request/response DTOs
│   │   ├── entity/              # JPA entities
│   │   ├── repository/          # Spring Data JPA repositories
│   │   └── exception/           # Global exception handling
│   ├── src/main/resources/application.properties
│   ├── Dockerfile               # Multi-stage Docker build
│   └── pom.xml
├── frontend/                    # React 18 + Vite SPA
│   ├── src/
│   │   ├── components/          # Chat UI, composer, sidebar, modals
│   │   ├── services/api.js      # Axios API client
│   │   └── App.jsx
│   ├── .env.example
│   └── vite.config.js           # Dev proxy for /api and /uploads
├── database/
│   └── schema.sql               # Relational schema reference
└── docs/                        # Architecture, API, and feature documentation
```

---

## 🚀 Getting Started (Run Locally)

### Prerequisites
- **Java JDK 17+**
- **Maven 3.8+**
- **Node.js 18+ and npm**
- A **Google Gemini API key** ([Google AI Studio](https://aistudio.google.com/))

### 1. Clone the Repository

```bash
git clone https://github.com/mediboyinavamsimohanareddy/Sparkle_AI.git
cd Sparkle_AI
```

### 2. Configure & Run the Backend

By default, the backend uses an **in-memory H2 database** (no MySQL installation required). Only `GEMINI_API_KEY` is needed for AI responses.

**Windows (PowerShell):**
```powershell
cd backend
$env:GEMINI_API_KEY="your_gemini_api_key_here"
mvn spring-boot:run
```

**macOS / Linux:**
```bash
cd backend
export GEMINI_API_KEY="your_gemini_api_key_here"
mvn spring-boot:run
```

- Backend starts at **`http://localhost:8080`**
- Health check: **`GET http://localhost:8080/api/health`**
- H2 Console: `http://localhost:8080/h2-console`

### 3. Configure & Run the Frontend

The frontend reads its API URL from `VITE_API_BASE_URL`. For local development, create `frontend/.env` from `.env.example` so the frontend connects to **your local backend on port 8080** (if `.env` is missing, the fallback URL points to the hosted Render backend):

**Windows (PowerShell):**
```powershell
cd frontend
copy .env.example .env
npm install
npm run dev
```

**macOS / Linux:**
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Confirm `frontend/.env` contains:
```env
VITE_API_BASE_URL=http://localhost:8080/api
```

- Frontend starts at **`http://localhost:5173`**

---

## 🔧 Environment Variables Reference

### Backend (`backend/.env` or environment variables)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | *(empty)* | Google Gemini API key (server-side only) |
| `AI_BASE_URL` | `https://generativelanguage.googleapis.com/v1beta/openai` | Gemini OpenAI-compatible gateway base URL |
| `AI_MODEL` | `gemini-3.5-flash-lite` | Gemini model identifier |
| `DB_URL` | `jdbc:h2:mem:sparkle_db;...` | JDBC URL (set to a `jdbc:mysql://...` URL for MySQL) |
| `DB_USERNAME` | `sa` | Database username |
| `DB_PASSWORD` | *(empty)* | Database password |
| `DB_DRIVER` | `org.h2.Driver` | JDBC driver class (use `com.mysql.cj.jdbc.Driver` for MySQL) |
| `UPLOAD_DIR` | `uploads` | Directory for uploaded documents and images |

Example local MySQL configuration:
```properties
DB_URL=jdbc:mysql://localhost:3306/sparkle_db?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
DB_DRIVER=com.mysql.cj.jdbc.Driver
```

### Frontend (`frontend/.env`)

| Variable | Example | Description |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `http://localhost:8080/api` | Base URL of the Spring Boot backend API (include `/api`) |

---

## 🐳 Docker & Deployment

### Backend with Docker

From the `backend/` directory:

```bash
docker build -t sparkle-ai-backend .
docker run -p 8080:8080 -e GEMINI_API_KEY=your_gemini_api_key sparkle-ai-backend
```

**Deploy on Render:**
1. Create a **New → Web Service** and connect this repository.
2. Set **Root Directory** to `backend` and **Runtime** to `Docker` (uses `backend/Dockerfile`).
3. Add environment variables `GEMINI_API_KEY` and (for persistent production data) MySQL `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DRIVER=com.mysql.cj.jdbc.Driver` — note that the default in-memory H2 database resets on restart/redeploy.

### Frontend on Vercel

1. Import this repository in Vercel and set **Root Directory** to `frontend` and **Framework Preset** to `Vite`.
2. Add an environment variable:
   - `VITE_API_BASE_URL` = `https://<your-render-backend>.onrender.com/api`
3. Deploy. Backend CORS already allows `https://*.vercel.app` origins.
