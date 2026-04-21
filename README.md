# AyurSanjeevani - Ayurvedic Health Advisor

Full-stack AI-powered chatbot web app built with React + Vite, Tailwind CSS, Node.js, and Express.

## Features

- WhatsApp-like chat interface with responsive design
- Smart keyword/alias matching for Ayurvedic health concerns
- Age (`child`, `adult`, `elderly`) and severity (`mild`, `moderate`, `severe`) based suggestions
- Structured remedy response with image + YouTube link
- OpenAI fallback when no direct match is found
- Typing indicator, loading state, and error handling

## Project Structure

```text
frontend/
  components/
    Chat.jsx
    Message.jsx
    InputBox.jsx
  App.jsx
  main.jsx
  index.css

backend/
  server.js
  routes/
    chat.js
  data/
    remedies.json
```

## Run Locally

### 1) Install dependencies

```bash
cd backend
npm install

cd ../frontend
npm install
```

### 2) Configure environment

Create a `.env` file in `backend` using `backend/.env.example`.

```env
OPENAI_API_KEY=your_openai_api_key_here
PORT=5000
```

If `OPENAI_API_KEY` is missing, the app still works with a safe default fallback response.

### 3) Start backend

```bash
cd backend
npm run dev
```

### 4) Start frontend

```bash
cd frontend
npm run dev
```

Open the frontend URL shown by Vite (usually `http://localhost:5173`).
