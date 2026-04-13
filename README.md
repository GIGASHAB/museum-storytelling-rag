# Museum Storytelling RAG System

This repository contains a complete museum storytelling RAG (Retrieval-Augmented Generation) system including backend, frontend, Docker setup, and documentation.

## Project Structure

```
museum-storytelling-rag/
│
├── backend/
│   ├── src/
│   │   ├── index.js          // Entry point for the Express server
│   │   ├── routes/
│   │   │   └── api.js         // API routes
│   │   └── controllers/
│   │       └── museumController.js // Business logic
│   ├── .env                   // Environment variables
│   ├── package.json           // Node.js dependencies
│   └── Dockerfile             // Dockerfile for backend
│
├── frontend/
│   ├── src/
│   │   ├── components/        // React components
│   │   └── App.js             // Main React app entry
│   ├── package.json           // React app dependencies
│   └── Dockerfile             // Dockerfile for frontend
│
├── docker-compose.yml          // Docker compose file for services
└── README.md                  // Project documentation
```

## Setup Instructions

1. Clone the repo.
2. Navigate to the backend/ and frontend/ directories and run `npm install`.
3. Use `docker-compose up` to start the application.
