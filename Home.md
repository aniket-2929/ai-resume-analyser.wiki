 > > Welcome to the ai-resume-analyser wiki!

# AI-Powered Resume Analyser

## Overview

AI-Powered Resume Analyser is a full-stack web application that helps job seekers evaluate their resumes against specific job descriptions using Artificial Intelligence.

The application analyses resumes, identifies matching and missing skills, calculates resume match scores, evaluates ATS compatibility, and provides actionable suggestions to improve resume quality.

## Key Features

- **Resume Match Score:** Calculates how closely a resume matches a given job description.
- **ATS Resume Quality Score:** Evaluates resume quality across multiple criteria.
- **Matched Skills:** Identifies skills that match the job requirements.
- **Missing Skills:** Highlights skills that candidates should improve.
- **AI-Powered Suggestions:** Provides recommendations to improve resume quality.
- **Hiring Chance Indicator:** Displays an estimated hiring chance based on the analysis.
- **User Authentication:** Secure signup and login using JWT authentication.
- **Analysis History:** Stores previous resume analyses in PostgreSQL.
- **Downloadable Report:** Allows users to download their analysis report.

## Technology Stack

### Frontend
- React.js
- JavaScript
- HTML
- CSS
- Axios

### Backend
- Node.js
- Express.js
- REST APIs
- JWT Authentication
- bcryptjs

### Database
- PostgreSQL

### AI Integration
- Groq AI
- LLaMA 3.3
- Prompt Engineering

### Tools and Deployment
- Git and GitHub
- VS Code
- Vercel
- Render

## Application Architecture

The application follows a client-server architecture.

1. The user uploads a PDF resume or enters resume text.
2. The frontend sends the resume and job description to the backend.
3. The backend extracts resume text and processes the request.
4. Groq AI analyses the resume against the job description.
5. The backend returns the analysis results.
6. PostgreSQL stores the analysis history.
7. The frontend displays the results and allows report downloads.

## Project Structure

```text
AI-Resume-Analyser/
│
├── backend/
│   ├── routes/
│   ├── db.js
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.js
│   │   ├── Auth.js
│   │   ├── LandingPage.js
│   │   ├── App.css
│   │   └── Dashboard.css
│   └── package.json
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aniket-2929/ai-resume-analyser.git
cd ai-resume-analyser
```

### 2. Backend Setup

```bash
cd backend
npm install
npm run dev
```

Configure the backend environment variables before starting the server.

Required variables:
- DATABASE_URL
- GROQ_API_KEY
- JWT_SECRET
- PORT

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm start
```

The frontend runs locally at:

`http://localhost:3000`

The backend runs locally at:

`http://localhost:5000`

## Deployment

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** PostgreSQL hosted on Aiven

## Project Objective

The main objective of this project is to simplify the resume evaluation process by using AI to help job seekers understand their strengths, identify skill gaps, improve ATS compatibility, and prepare better applications for job opportunities.
