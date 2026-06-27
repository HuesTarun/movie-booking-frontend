# Movie Booking Frontend

This is the React frontend for the Movie Ticket Booking application. Built using React, Vite, and CSS.

## Features

- **Authentication**: Sign up, login, and view profile/bookings
- **Movie Selection**: Filter movies by genre, city, and search query
- **Seat Booking**: Select theater seats interactively and book tickets
- **My Bookings**: View current booking status and cancel reservations

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- Running backend instance (locally or deployed)

### Installation

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file in the root directory (optional for local running, defaults to localhost:5000):
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

3. Start the local development server:
   ```bash
   npm run dev
   ```

## Production Deployment

Configure the environment variable `VITE_API_URL` pointing to your deployed backend (e.g. `https://your-backend.onrender.com/api`).
