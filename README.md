# Connex — Professional Networking Platform

Connex is a full-stack MERN (MongoDB, Express, React, Node.js) professional networking application featuring user profiles, resume parsing, a social feed, connection management, a job board, and real-time messaging.

## Features

- **Authentication & Authorization**: JWT-based registration, login, and protected routes using `bcryptjs` password hashing.
- **User Profiles & Resume Upload**: Customizable profiles with PDF resume upload and parsing (`multer` + `pdf-parse`).
- **Social Feed**: Create, edit, delete, like, and comment on posts.
- **Professional Network**: Send, accept, and remove connection requests; view pending requests and connections.
- **Job Board**: Browse and post jobs, apply to openings, save listings, and track applicant statuses.
- **Real-Time Messaging**: One-to-one chat powered by `socket.io` with read status tracking.
- **Search**: Search users and content across the platform.

## Tech Stack

### Backend (`backend/`)
- **Runtime & Framework**: Node.js, Express
- **Database**: MongoDB with Mongoose
- **Real-Time**: Socket.IO
- **Auth & Validation**: JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `express-validator`
- **File Handling**: `multer`, `pdf-parse`

### Frontend (`frontend/`)
- **Framework**: React 18, React Router v6
- **Styling & UI**: Tailwind CSS, Headless UI, Heroicons
- **HTTP & Real-Time**: Axios, `socket.io-client`

## Project Structure

```text
.
├── backend/
│   ├── api/            # Serverless / API entrypoints
│   ├── middleware/     # Auth and request middleware
│   ├── models/         # Mongoose schemas (User, Post, Job, Message)
│   ├── routes/         # Express routes (auth, users, posts, connections, jobs, messages)
│   ├── scripts/        # Utility scripts
│   ├── seed.js         # Database seed script
│   ├── seedJobs.js     # Job listings seed script
│   ├── server.js       # Express + Socket.IO server entrypoint
│   └── .env.example    # Example environment variables
├── frontend/
│   └── src/
│       ├── components/ # Navbar, ProfileSidebar, RightSidebar
│       ├── context/    # AuthContext
│       ├── pages/      # Feed, Jobs, Login, Messages, Network, Profile, Register, Search
│       ├── App.js      # App routing
│       └── index.js    # React entrypoint & API base URL setup
└── vercel.json         # Vercel deployment configuration
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm
- MongoDB instance (local or MongoDB Atlas)

### 1. Clone & Install Dependencies

Install dependencies for both the backend and frontend:

```bash
cd backend
npm install

cd ../frontend
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in `backend/` based on `backend/.env.example`:

```env
PORT=5001
MONGODB_URI=mongodb+srv://your-username:your-password@cluster.mongodb.net/professional-network?retryWrites=true&w=majority
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
FRONTEND_URL=http://localhost:3000
NODE_ENV=development
```

Optionally, create a `.env` file in `frontend/` to point Axios to your local backend:

```env
REACT_APP_API_URL=http://localhost:5001
```

### 3. (Optional) Seed Sample Data

From the `backend/` directory, you can run the seed scripts:

```bash
node seed.js
node seedJobs.js
```

### 4. Run the Application

Start the backend server (runs on port `5001` by default):

```bash
cd backend
npm run dev
```

In a separate terminal, start the frontend development server (runs on port `3000`):

```bash
cd frontend
npm start
```

## Available Scripts

### Backend (`backend/`)
- `npm start` — Run the server with `node server.js`
- `npm run dev` — Run the server with `nodemon server.js`

### Frontend (`frontend/`)
- `npm start` — Start the React development server
- `npm run build` — Build the production bundle
- `npm test` — Run frontend tests

## API Overview

All API routes are mounted under `/api` in `backend/server.js`:

| Prefix | Description |
| :--- | :--- |
| `/api/auth` | Register, login, and fetch current user (`/me`) |
| `/api/users` | User profiles, search, and PDF resume upload |
| `/api/posts` | Create, read, update, delete, like, and comment on posts |
| `/api/connections` | Connection requests, acceptances, removals, and pending list |
| `/api/jobs` | Job CRUD, applications, saved jobs, and applicant status updates |
| `/api/messages` | Send messages, fetch conversations, and mark messages as read |
| `/api/health` | Server health check |
