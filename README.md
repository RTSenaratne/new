# Item Manager Lab Test

A full-stack CRUD application for managing item records. The React interface connects to an Express REST API, which stores records in MongoDB through Mongoose.

## Features

- Browse and view item records
- Add, edit, and delete items
- Store item name, category, price, description, image URL, and supplier

## Technology

- Frontend: React, Vite, React Router, and Axios
- Backend: Node.js, Express, and Mongoose
- Database: MongoDB

## Repository structure

- frontend/ — React application
- backend/ — Express API and MongoDB model

The frontend and backend folders also contain component-specific README files.

## Run locally

Requirements: Node.js with npm, and a MongoDB instance or connection string.

### 1. Start the backend

From the repository root, run:

    cd backend
    npm install

Create a backend/.env file with your own MongoDB connection string:

    MONGO_URI=mongodb://127.0.0.1:27017/item_manager
    PORT=5000

Then start the API:

    npm run dev

### 2. Start the frontend

In a second terminal:

    cd frontend
    npm install
    npm run dev

The frontend defaults to http://localhost:5000/api for the API. To override it, set VITE_API_URL in a frontend environment file.

## API

- GET /api/items — list items
- GET /api/items/:id — get one item
- POST /api/items — create an item
- PUT /api/items/:id — update an item
- DELETE /api/items/:id — delete an item
