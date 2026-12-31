# ShodhCode — Coding Analytics & Recommendation Platform

**Live demo:** https://shodh-code-1.onrender.com/

ShodhCode helps competitive programmers save, categorize, and track coding problems from platforms such as LeetCode, Codeforces, and GeeksforGeeks, then understand their topic-wise strengths and weaknesses through analytics and recommendations.

## Demo video

[![Watch the 20-second demo](assets/demo-poster.jpg)](assets/demo.mp4)

▶ [Watch the 20-second demo video](assets/demo.mp4) · Music: Happy Beats / Business Moves by ende.app (CC BY 4.0)

## Features

- Save problems with platform, topic, difficulty, notes, and tags
- Dashboard with progress statistics and topic-wise coverage charts
- Recommendation engine that suggests problems by topic performance and rising difficulty
- Search and multi-tag filtering across saved problems
- Progress analytics showing coding activity and learning trends over time
- JWT-based authentication with a secured Express API (Helmet, validation, CORS)

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, React Router, Chart.js, Framer Motion |
| Backend | Node.js, Express.js, JWT, bcrypt |
| Database | MongoDB (Mongoose) |

## Project Structure

The application code lives in [`Shodh-Code-main/`](./Shodh-Code-main):

```
Shodh-Code-main/
├── src/        # React frontend (pages, components, services)
├── backend/    # Express + MongoDB API
└── public/
```

## Getting Started

```bash
git clone https://github.com/Pranav17-R/Shodhcode.git
cd Shodhcode/Shodh-Code-main
npm install
npm start          # frontend on http://localhost:3000
```

Backend (separate terminal):

```bash
cd backend
npm install
npm run dev
```

Configure backend environment variables (MongoDB URI, JWT secret) in `backend/.env` before starting the API.

## Roadmap

- OAuth login for personalized sessions
- LeetCode / Codeforces API integration for automatic problem import
- AI study-coach recommendations based on weak topics

---

Built by [Pranav Raut](https://github.com/Pranav17-R) — final-year B.Tech Computer Engineering student building full-stack and AI products.
