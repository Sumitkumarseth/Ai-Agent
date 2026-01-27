https://github.com/Sumitkumarseth/Ai-Agent

# AI Agent Chat App

A real-time AI-powered chat application built using the MERN stack and Socket.io, focused on real-time communication and AI integration.

---

## Overview

AI Agent Chat App is a full-stack web application where users can communicate through real-time chat and receive AI-generated responses powered by the Google Gemini API.

This project was developed as a hands-on implementation to understand:
- Real-time communication using WebSockets
- Backend and frontend integration
- AI API integration in a Node.js environment
- Clean project structure and middleware-based logic

---

## Features

- Real-time chat functionality using Socket.io
- AI-generated responses via Google Gemini API
- RESTful backend APIs using Node.js and Express
- Middleware-based request handling
- Modular and component-based React frontend

---

## Tech Stack

- **Frontend:** React.js, HTML, CSS  
- **Backend:** Node.js, Express.js  
- **Real-time Communication:** Socket.io  
- **AI Integration:** Google Gemini API  
- **Database:** MongoDB  
- **Authentication & Logic:** JWT, Express middleware  

---

## Project Architecture

The application follows a client–server architecture:

- Frontend handles user interaction and real-time events
- Backend manages APIs, socket connections, and AI responses
- Socket.io enables low-latency, bi-directional communication between client and server

---

## Folder Structure

```
Ai-Agent/
├── backend/
├── frontend/
├── .gitignore
├── README.md
```

---

## How to Run the Project (Local Setup)

### 1. Clone the repository
```bash
git clone https://github.com/Sumitkumarseth/Ai-Agent.git
cd Ai-Agent
```

### 2. Backend setup
```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Start the backend server:
```bash
npm start
```

### 3. Frontend setup
```bash
cd frontend
npm install
npm start
```

Open the application in your browser:
```
http://localhost:3000
```

---

## Notes

- Local development only
- No live deployment
- Environment variables required

---

## Author

**Sumit Kumar**  
GitHub: https://github.com/Sumitkumarseth
