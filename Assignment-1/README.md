# AI Student Assistant (MERN + Gemini API)

## Project Overview

AI Student Assistant is a web application that helps students understand and work with academic content using Artificial Intelligence.
The system can explain concepts, summarize text, improve writing, and generate multiple-choice questions.

The application is built using the **MERN stack (MongoDB optional)** with **React for the frontend, Node.js and Express for the backend**, and **Google Gemini API** for AI responses.

---

## Features

* Explain complex concepts in simple language
* Summarize long text into key bullet points
* Improve writing clarity and grammar
* Generate multiple choice questions (MCQs)
* Simple and interactive UI for students

---

## Tech Stack

Frontend

* React
* Axios
* CSS

Backend

* Node.js
* Express.js
* CORS
* Dotenv

AI Integration

* Google Gemini API

---

## Project Structure

```
ai-student-assistant
│
├── client
│   ├── src
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│
├── server
│   ├── routes
│   │   └── ai.routes.js
│   ├── services
│   │   └── ai.service.js
│   ├── server.js
│   ├── test.js
│   └── .env
│
├── README.md
└── .gitignore
```

---

## Installation and Setup

### 1. Clone the repository

```
git clone https://github.com/your-username/ai-student-assistant.git
cd ai-student-assistant
```

### 2. Install backend dependencies

```
cd server
npm install
```

### 3. Install frontend dependencies

```
cd ../client
npm install
```

---

## Environment Variables

Create a `.env` file inside the **server** folder:

```
AI_API_KEY=your_gemini_api_key
PORT=5000
```

You can generate the API key from **Google AI Studio**.

---

## Running the Project

### Start the backend

```
cd server
node server.js
```

### Start the frontend

```
cd client
npm start
```

The application will run at:

```
Frontend: http://localhost:3000
Backend: http://localhost:5000
```

---

## API Endpoint

POST `/api/ai/generate`

Example request:

```
{
  "prompt": "Explain recursion",
  "mode": "explain"
}
```

Modes available:

* explain
* summarize
* improve
* mcq

---

## Future Improvements

* Chat style interface
* Streaming AI responses
* User authentication
* Save chat history
* Deploy on cloud

---

## Author

Student AI Assistant Project