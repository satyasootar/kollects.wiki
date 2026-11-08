# Getting Started

## Prerequisites
- Node.js 20+ and npm
- MongoDB (local, Atlas, or via Docker)
- Optional: Google OAuth credentials, Resend API key, Cloudinary account

## 1. Clone
```bash
git clone https://github.com/satyasootar/kollects.git
cd kollects
```

## 2. Start MongoDB
```bash
cd backend
docker compose up -d   # mongo:7 on localhost:27017
```

## 3. Backend
```bash
cd backend
cp .env.example .env   # fill in values, see [[Environment Variables]]
npm install
npm run dev            # http://localhost:3030
```

## 4. Frontend
```bash
cd frontend
# create .env with VITE_API_URL=http://localhost:3030/api and VITE_SOCKET_URL=http://localhost:3030
npm install
npm run dev            # http://localhost:5173
```

## 5. Tests
Both packages use Vitest: `npx vitest` inside `backend/` or `frontend/`.