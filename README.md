# Real-Time Poll Application

A live polling app where votes update instantly across every connected browser, no refresh needed. Built with **Node.js, Express, Socket.IO, MongoDB (Mongoose)** and **HTML/CSS/vanilla JavaScript**.

## Features
- Create polls with 2+ options
- Vote on a poll and see results update **live** for every connected user via WebSockets
- Percentage bars that animate as votes come in
- Close a poll to stop further voting
- Delete polls
- Client-side guard to stop a browser from voting twice on the same poll
- Connection status indicator (green = live, red = disconnected)

## Tech Stack
- Backend: Node.js, Express, Socket.IO
- Database: MongoDB with Mongoose
- Frontend: HTML, CSS, vanilla JavaScript, Socket.IO client

## Project Structure
```
realtime-poll-app/
├── server/
│   ├── index.js              # Express + HTTP server + Socket.IO setup
│   ├── config/db.js
│   ├── models/Poll.js
│   └── routes/polls.js       # REST routes that also emit socket events
├── public/
│   ├── index.html
│   ├── css/style.css
│   └── js/
│       ├── api.js
│       └── app.js            # Socket.IO client + UI logic
├── .env.example
├── .gitignore
└── package.json
```

## How Real-Time Works
The server creates a Socket.IO instance alongside Express. Whenever a poll is created, voted on, closed, or deleted, the corresponding route handler emits an event (`poll:created`, `poll:updated`, `poll:deleted`) to **all connected clients**. Every open browser tab listens for these events and updates its UI immediately — that's what makes the results "real-time" instead of needing a manual refresh.

## Setup & Run Locally
1. `npm install`
2. `cp .env.example .env` and set your `MONGO_URI`
3. `npm start` (or `npm run dev`)
4. Open **http://localhost:5002** — open it in two browser tabs/devices to see votes sync live between them

## API Endpoints

| Method | Endpoint                  | Description                     |
|--------|---------------------------|----------------------------------|
| GET    | /api/polls                | List all polls                   |
| GET    | /api/polls/:id            | Get a single poll                |
| POST   | /api/polls                | Create a poll                    |
| POST   | /api/polls/:id/vote        | Vote for an option (emits update) |
| PUT    | /api/polls/:id/close       | Close a poll                     |
| DELETE | /api/polls/:id            | Delete a poll                    |

## Pushing to GitHub
```bash
cd realtime-poll-app
git init
git add .
git commit -m "Initial commit: Real-Time Poll Application"
git branch -M main
git remote add origin https://github.com/<your-username>/realtime-poll-app.git
git push -u origin main
```

## Internship Note
Built as part of the CODTECH internship (Task 2 — Real-Time Poll Application).

**Intern ID:** CITS7667
