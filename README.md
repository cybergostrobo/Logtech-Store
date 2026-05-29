# LOGTECH STORE

LOGTECH STORE is a premium AI-powered marketplace platform for Dar es Salaam, Tanzania. It combines intelligent ecommerce, real-time communication, voice/video calling, and advanced AI automation for sellers and buyers.

## Architecture

- `frontend/` - Next.js + React + Tailwind CSS frontend with AI search, chat, voice/video call interfaces, dashboards.
- `backend/` - Node.js + Express + MongoDB backend with authentication, product marketplace APIs, AI services, realtime chat.
- `mobile/` - React Native app scaffold for Android and iOS.
- `ai/` - AI utilities and model service code for recommendation, fraud detection, search.

## Features

- AI personalized recommendations
- Natural language search and voice search
- Live marketplace chat and notifications
- Voice and video calling powered by WebRTC / Agora
- Seller marketplace with store management
- Admin analytics and moderation
- Fraud detection and delivery tracking
- M-Pesa, Airtel Money, Visa/Mastercard payment support

## Getting Started

### Install dependencies

```bash
cd "c:\Users\USER\Desktop\Rutta workspace\Logtech-Store"
npm install
cd frontend && npm install
cd ../backend && npm install
cd ../mobile && npm install
cd ../ai && pip install -r requirements.txt
```

### Run locally

Open two terminals and run:

```bash
cd backend && npm run dev
```

```bash
cd frontend && npm run dev
```

If you want the mobile app:

```bash
cd mobile && npm start
```

### Run with Docker

```bash
docker compose up --build
```

### Publish to GitHub

If you have Git installed, publish this project using:

```bash
cd "c:\Users\USER\Desktop\Rutta workspace\Logtech-Store"
git init
git add .
git commit -m "Initial LOGTECH STORE launch-ready commit"
git remote add origin https://github.com/<your-username>/Logtech-Store.git
git branch -M main
git push -u origin main
```

Then create a GitHub repository with the same name and push the code.

### Launch locally

Once dependencies are installed and env files are configured, start with either:

```bash
npm run preview
```

or:

```bash
npm run docker:up
```

To stop the Docker services:

```bash
npm run docker:down
```

### Environment setup

- Copy `frontend/.env.local.example` or `.env.example` to `frontend/.env.local` and update API keys.
- Copy `backend/.env.example` to `backend/.env` and update database and service credentials.
- Replace placeholders for Firebase, OpenAI, Cloudinary, Stripe, Twilio, Agora, Pinecone.

### Notes

- Set frontend env in `frontend/.env.local`
- Set backend env in `backend/.env`
- Replace placeholders for Firebase, OpenAI, Cloudinary, Stripe, Twilio, Agora, Pinecone.

## Project Structure

See the source folder structure in the repository.
