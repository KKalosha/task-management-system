# Task Management System

A full-stack task management system that allows users to create, manage and track tasks.

This project includes a REST API backend and a React frontend for managing tasks with properties such as title, description, status and due date.

---

## Features

- Create tasks
- View all tasks
- Retrieve a task by ID
- Update task status
- Delete tasks
- REST API with validation and error handling
- Persistent database storage

---

## Tech Stack

### Frontend
- React
- TypeScript
- Vite

### Backend
- Node.js
- Express
- TypeScript
- Prisma ORM

### Database
- SQLite

---

## Project Structure


task-management-system
│
├── frontend
│ └── React + Vite application
│
├── backend
│ └── Express API server
│
└── README.md


---

## Getting Started

### Install dependencies

Frontend


cd frontend
npm install


Backend


cd backend
npm install


---

## Run the application

Start backend


cd backend
npm run dev


Start frontend


cd frontend
npm run dev


Frontend will run on:


http://localhost:5173


---

## API Endpoints

Create task


POST /tasks


Get all tasks


GET /tasks


Get task by ID


GET /tasks/:id


Update task status


PATCH /tasks/:id/status


Delete task


DELETE /tasks/:id