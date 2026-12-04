# CortexAi

**CortexAi** is a multi-agent AI platform built on the MERN stack. Seven specialised AI agents, orchestrated with LangGraph, handle different tasks (chat, code, images, documents, web search and more) from a single interface. The platform is built as microservices, containerised with Docker and deployed on AWS.

**Live demo:** https://d224zr1u17i984.cloudfront.net/

---

## Features

- **7 specialised AI agents** coordinated by a LangGraph workflow
- **Retrieval-Augmented Generation (RAG)** with the Qdrant vector database for answers grounded in your own data
- **Multiple LLM providers:** Google Gemini, Groq and OpenRouter
- **Real-time web search** through the Tavily API
- **Secure login** with Firebase Google Authentication
- **Microservice architecture:** API gateway, auth, chat, agent and billing services
- **Redis** for caching and fast data access
- **AWS S3** for file storage
- **Dockerised services** and **CI/CD** with GitHub Actions
- **Cloud deployment** on AWS

## Agents

| # | Agent | What it does |
|---|-------|--------------|
| 1 | **Chat** | General conversation and question answering |
| 2 | **Code** | Writes, explains and debugs code |
| 3 | **RAG** | Answers questions from your documents using vector search |
| 4 | **Image** | Image generation and image-related tasks |
| 5 | **PPT** | Creates presentation slides from a topic or prompt |
| 6 | **PDF** | Reads, summarises and answers questions from PDF files |
| 7 | **Web Search** | Fetches up-to-date information from the web |

## Tech Stack

**Frontend:** React, Tailwind CSS

**Backend:** Node.js, Express.js (microservices)

**Authentication:** Firebase Google Auth

**Databases:** MongoDB, Qdrant (vector database), Redis

**AI / LLM:** LangChain, LangGraph, RAG, Google Gemini API, Groq API, OpenRouter API, Tavily API

**DevOps:** Docker, GitHub Actions (CI/CD), AWS (EC2, S3, ECR, IAM, VPC, CloudWatch, CloudFront)

## Architecture

```
              React Frontend (Firebase Google Login)  :5173
                               |
                               v
                       API Gateway  :8000
          /            /             \             \
         v            v               v             v
   Auth Service   Chat Service   Agent Service   Billing Service
      :8001          :8002          :8003            :8004
                                      |
                 LangGraph orchestrates the 7 agents
                                      |
       ---------------------------------------------------------
       |            |            |             |               |
    MongoDB       Qdrant        Redis        AWS S3         LLM APIs
  (app data)   (vector DB)    (cache)       (files)   (Gemini, Groq,
                                                      OpenRouter, Tavily)
```

| Service | Port | Role |
|---------|------|------|
| Frontend | 5173 | React user interface |
| Gateway | 8000 | Single entry point, routes requests to services |
| Auth | 8001 | User authentication (Firebase Google Auth) |
| Chat | 8002 | Chat and conversation handling |
| Agent | 8003 | The 7 AI agents (LangChain, LangGraph, RAG) |
| Billing | 8004 | Billing and payments |

## Project Structure

```
CortexAi/
├── backend/        # Microservices (gateway, auth, chat, agent, billing)
├── frontend/       # React application
├── .github/
│   └── workflows/  # CI/CD pipeline
└── .gitignore
```

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- MongoDB
- Redis
- Docker (optional)
- A Firebase project with Google sign-in enabled
- API keys for Google Gemini, Groq, OpenRouter and Tavily
- A Qdrant cluster and an AWS S3 bucket

### 1. Clone the repository

```bash
git clone https://github.com/Ankitkumar9006/CortexAi.git
cd CortexAi
```

### 2. Set up environment variables

Create a `.env` file inside each service folder in `backend/`, and add the Firebase config in `frontend/`. **Never commit `.env` files.**

**Gateway service (`backend/gateway/.env`)**

```env
PORT=8000
AUTH_SERVICE=http://localhost:8001
CHAT_SERVICE=http://localhost:8002
AGENT_SERVICE=http://localhost:8003
BILLING_SERVICE=http://localhost:8004
FRONTEND_URL=http://localhost:5173
REDIS_URL=redis://localhost:6379
MONGODB_URI=your_mongodb_connection_string
```

**Agent service (`backend/agent/.env`)**

```env
PORT=8003
MONGODB_URI=your_mongodb_connection_string

# LLM and search
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_gemini_api_key
OPENROUTER_API_KEY=your_openrouter_api_key
TAVILY_API_KEY=your_tavily_api_key

# Other services
CHAT_SERVICE=http://localhost:8002
AUTH_SERVICE=http://localhost:8001
REDIS_URL=redis://localhost:6379

# AWS S3
AWS_REGION=your_aws_region
AWS_ACCESS_KEY_ID=your_access_key_id
AWS_SECRET_KEY=your_secret_key
AWS_BUCKET_NAME=your_bucket_name

# Qdrant vector database
QDRANT_URL=your_qdrant_cluster_url
QDRANT_API_KEY=your_qdrant_api_key
```

The auth, chat and billing services have their own `.env` files with their port and database settings.

### 3. Install dependencies and run

**Backend (run in each service folder):**

```bash
cd backend/<service-name>
npm install
npm start
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
```

### 4. Run with Docker (optional)

```bash
docker build -t cortexai-<service-name> ./backend/<service-name>
docker run -p <port>:<port> --env-file ./backend/<service-name>/.env cortexai-<service-name>
```

## Deployment

- **Frontend:** hosted on AWS and delivered globally through **CloudFront**
- **Backend:** Docker images for the services, deployed on AWS
- **Security:** **IAM** roles with least privilege, a custom **VPC** for network isolation
- **Monitoring:** **CloudWatch** logs and metrics
- **CI/CD:** GitHub Actions workflow in `.github/workflows/`

## Author

**Ankit Kumar**

- LinkedIn: https://www.linkedin.com/in/ankit-kumar-b493a0320/
- GitHub: https://github.com/Ankitkumar9006
- Email: ankit.99sa@gmail.com
