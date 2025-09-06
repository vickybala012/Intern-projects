# AI-Powered Collaborative Knowledge Hub (MERN)

A minimal, working scaffold that satisfies the assignment spec: auth (JWT), roles, documents CRUD with auto-summary + tags, text & semantic search, Team Q&A, version history, and an activity feed.

## Quick Start

### 1) Server
```bash
cd server
cp .env.example .env  # edit MONGO_URI and JWT_SECRET
npm i
npm run dev
```
Server runs on http://localhost:5000

### 2) Client
```bash
cd client
npm i
npm run start
```
Client runs on http://localhost:5173 (Vite default). Configure API URL by creating `client/.env` with:
```
VITE_API_URL=http://localhost:5000
```

## Features

- Email/password Auth + JWT; roles: user/admin
- Docs API: title, content, tags, summary, createdBy, createdAt, updatedAt
- Auto-summary & intelligent tags on create (Gemini wrapper with local fallback)
- Text search & semantic search (demo similarity measure)
- Team Q&A over stored docs (extractive demo answer)
- Versioning: previous versions stored with timestamp & editor
- Team Activity Feed: last 5 updates with who edited

## Notes

- Replace the AI service in `server/src/services/ai.js` with the official Gemini SDK if you have an API key.
- For production, add proper CORS origin, validation, and error handling.
