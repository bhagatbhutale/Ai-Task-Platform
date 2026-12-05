# AI Task Processing Platform

A full-stack asynchronous task processing platform built with React.js, Node.js, Express.js, MongoDB, Redis, and BullMQ. It allows authenticated users to submit text-processing tasks and track their execution status, logs, and results in real time through a dashboard.

## 🚀 Features

- **JWT Authentication:** Secure user registration and login.
- **Task Management:** Submit and manage text-processing tasks.
- **Background Processing:** Asynchronous job processing using BullMQ and Redis.
- **Text Operations:** Uppercase, lowercase, reverse string, and word count.
- **Task Status Tracking:** Pending, Running, Success, and Failed statuses.
- **Processing Logs:** Track task execution and results.
- **RESTful APIs:** Backend APIs built with Node.js and Express.js.
- **Docker Support:** Containerized frontend, backend, and worker services.
- **Database Persistence:** MongoDB integration with Docker volumes.
- **Health Checks:** Monitor service health and availability.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Queue Management | Redis, BullMQ |
| Authentication | JWT |
| Containerization | Docker, Docker Compose |

## 🏗️ System Architecture

```text
          React Frontend
                |
                v
         Express Backend
                |
          MongoDB Database
                |
                v
           Redis Queue
                |
                v
          BullMQ Worker
                |
                v
        Task Processing
                |
                v
       Result & Task Status
```

## ⚙️ Task Processing Workflow

1. User logs in using JWT authentication.
2. User submits a text-processing task.
3. Backend validates the request and stores task information in MongoDB.
4. Task is added to the Redis queue using BullMQ.
5. Background worker picks up and processes the task.
6. Task status, processing logs, and results are updated in MongoDB.
7. User can view the task status and result through the frontend.

## 📁 Project Structure

```text
AI-Task-Platform/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   └── config/
│
├── frontend/
│   └── src/
│
├── worker/
│   └── src/
│
├── shared/
│   └── models/
│
├── docker-compose.yml
└── README.md
```

## 💻 Getting Started

### Prerequisites

- Node.js
- Docker Desktop
- Docker Compose
- Git

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd AI-Task-Platform
```

### 2. Configure Environment Variables

Create the required `.env` files for backend, frontend, and worker services.

Configure database connection, Redis connection, JWT secret, and API settings according to the project configuration.

### 3. Run Using Docker Compose

```bash
docker compose up --build
```

### 4. Stop Containers

```bash
docker compose down
```

## 🔒 Environment Variables

Configure the required environment variables before running the application.

Example:

```env
MONGO_URI=your_mongodb_connection
REDIS_HOST=redis
REDIS_PORT=6379
JWT_SECRET=your_jwt_secret
```

Refer to the project configuration for the exact variable names and service-specific settings.

## 📸 Screenshots

Add your project screenshots here:

- Login / Register Page
- Dashboard
- Task Submission
- Task Status and Results

## 🎯 Future Improvements

- Real-time task updates using WebSockets.
- Task retry mechanism.
- Task priority management.
- Deployment using Kubernetes.
- CI/CD pipeline integration.

## 👨‍💻 Author

**Bhagat Bhutale**

- GitHub: https://github.com/bhagatbhutale
- Portfolio: https://bhagatbhutale.vercel.app

---

⭐ If you find this project useful, consider giving it a star!
