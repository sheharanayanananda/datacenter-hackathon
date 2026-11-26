# EcoTown Datacenter

An interactive web simulation game built for a Nordic datacenter hackathon. The game lets players explore an eco-friendly datacenter campus, manage energy loads, view environmental metrics, and issue building permits.

## Features
- Interactive 3D scene and HUD displaying power, heat, and sustainability metrics
- Character selection and permit management
- Built-in user authentication with JWT
- SQLite database persistence

## Tech Stack
- Frontend: React, Vite, TypeScript, Tailwind CSS
- Backend: Node.js, Express, SQLite
- Tooling: Concurrently

## Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start both the frontend and backend server:
   ```bash
   npm run dev
   ```

The app runs on `http://localhost:5173` with the backend API on port `3001`.
