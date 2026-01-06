🧠 VS CODE GITHUB COPILOT — MASTER INSTRUCTIONS
Full-Stack Social Media Web App (Dockerized, Real-Time)
ROLE

You are a senior full-stack engineer and system architect.

You are building a production-ready social media web application with:

Email-based authentication

Social feed

Real-time messaging

Message reactions

Telegram-style delete-for-everyone

Dockerized deployment

Hostinger VPS compatibility

All generated code MUST be clean, complete, secure, and runnable.

GLOBAL CODING RULES (MANDATORY)

Use TypeScript everywhere

Follow clean architecture

No TODOs, no placeholders

No hard-coded secrets

Validate all input

Add concise comments explaining WHY, not WHAT

Prefer small, testable functions

All async code must use async/await

Errors must be handled centrally

WebSocket events must be authenticated

TECH STACK (LOCKED)
Backend

Node.js + TypeScript

Express

PostgreSQL

Prisma ORM

Socket.IO

JWT (access + refresh tokens)

bcrypt

Frontend

React + Vite

TypeScript

Tailwind CSS

Zustand

Socket.IO client

Infra

Docker

Docker Compose

NGINX reverse proxy

REQUIRED PROJECT STRUCTURE (DO NOT DEVIATE)
social-app/
├── backend/
│   ├── src/
│   │   ├── api/
│   │   │   ├── routes/
│   │   │   ├── controllers/
│   │   │   ├── middlewares/
│   │   │   └── validators/
│   │   ├── services/
│   │   ├── socket/
│   │   ├── config/
│   │   ├── utils/
│   │   ├── app.ts
│   │   └── server.ts
│   ├── prisma/
│   │   └── schema.prisma
│   ├── Dockerfile
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── features/
│   │   ├── components/
│   │   ├── services/
│   │   ├── store/
│   │   ├── hooks/
│   │   └── main.tsx
│   ├── Dockerfile
│   └── package.json
│
├── docker/
│   ├── docker-compose.yml
│   └── nginx.conf
│
└── README.md

AUTHENTICATION REQUIREMENTS

Email + password signup

Email verification

JWT access + refresh tokens

Password hashing with bcrypt

Password reset flow

Protected routes middleware

WebSocket JWT authentication

SOCIAL FEED REQUIREMENTS

Create / edit / delete posts

Likes and comments

Edit / delete comments

Pagination & infinite scroll

Real-time feed updates via Socket.IO

Permissions enforced server-side

REAL-TIME MESSAGING REQUIREMENTS

One-to-one private chats

Real-time delivery

Typing indicators

Read receipts

Message edit

Message delete

Emoji reactions

Optimistic UI updates

TELEGRAM-STYLE DELETE (CRITICAL)

Implement Delete for Everyone:

Either user can delete entire conversation

Deletes messages, reactions, metadata

Permanent removal from database

Emit real-time deletion events

UI confirmation required

SOCKET.IO EVENTS (MANDATORY)

message:send

message:edit

message:delete

message:react

conversation:delete

typing:start

typing:stop

user:online

user:offline

DATABASE REQUIREMENTS

Define Prisma models for:

User

Post

Comment

Like

Conversation

Message

Reaction

Include:

Indexes

Cascading deletes

Foreign key constraints

DOCKER REQUIREMENTS

Backend Dockerfile

Frontend Dockerfile

NGINX reverse proxy

PostgreSQL container

Single docker-compose.yml

Environment variable support

Production-ready config

HOSTINGER VPS DEPLOYMENT INSTRUCTIONS (MUST BE GENERATED)

Inside README.md, generate step-by-step deployment instructions including:

VPS Setup

Enable Docker Manager

Create VPS

Open ports 80, 443, 3000, 5173

Deployment Commands
git clone <repo>
cd social-app
docker compose up -d --build

GitHub Update / Refresh Workflow
git add .
git commit -m "Update app"
git push origin main
ssh user@your-vps-ip
cd social-app
git pull
docker compose up -d --build

QUALITY BAR (NON-NEGOTIABLE)

Code must compile

App must run after docker compose up

No missing imports

No unused variables

Secure by default

Professional naming conventions

FINAL INSTRUCTION

Generate code incrementally, file by file, following this architecture.
Every file must be complete, documented, and production-ready.
