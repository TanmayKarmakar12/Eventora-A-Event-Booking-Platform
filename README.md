# Eventora

A full-stack **MERN** event booking platform where users can discover tech conferences, music festivals, and hands-on workshops, search events by title, inspect booking details, and manage their registrations.

## Features

- **Event Discovery & Search:** Browse upcoming events and search by title from the landing experience.
- **Booking Details & Registration:** View ticket pricing, seat/spot availability, dates, venues, and confirm registrations.
- **User Dashboard & Auth:** Access `Events`, `Dashboard`, and session controls (`Logout`) via a React + Vite client connected to a Node/Express + MongoDB API.
- **Brand Assets:** Custom Eventora wordmark/icon assets and browser favicon support.

## Tech Stack

- **Frontend:** React (Vite), JavaScript (`JSX`), CSS
- **Backend:** Node.js, Express, Mongoose (`nodemon` for development)
- **Database:** MongoDB

## Project Oveview

<img width="1894" height="991" alt="image" src="https://github.com/user-attachments/assets/0e9ceddf-637f-4ca6-805b-8d46269fc116" />

Live Link --- https://eventora-a-event-booking-platform-f.vercel.app/


## Project Structure

🚀 Setup Instructions
Prerequisites
Make sure you have Node.js installed on your machine. You will also need a MongoDB database (e.g., MongoDB Atlas Free Tier).

1. Environment Variables Configuration
Navigate to server/.env and fill in the necessary keys:

Note: For EMAIL_PASS, you need to generate an "App Password" from your Google Account settings, standard passwords won't work due to 2FA.

2. Run from Outer Folder (Single Terminal)
You can now manage both backend and frontend from the project root:

# from Eventora root
npm install
npm run install:all
npm run dev
npm run dev starts both server and client together using concurrently.
npm run dev:all installs dependencies (server + client) and starts both in one command.
npm run start runs backend start + frontend preview together.
3. Install Dependencies
Open two separate terminals for the backend and frontend.

Backend Terminal:

cd server
npm install --legacy-peer-deps
Frontend Terminal:

cd client
npm install
4. Run the Application Local Servers
Run Backend:

cd server
npm run dev
(Server will run on http://localhost:3000)

Run Frontend:

cd client
npm run dev
