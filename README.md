# Hackathon Management System

A full-stack hackathon operations platform for participant accounts, team formation, project submissions, judging, payments, live leaderboards, and administration.

## Architecture

- `Innovates/Front-end` — browser UI for login, submissions, payments, leaderboards, success screens, and administrator flows.
- `Innovates/Backend` — Node.js API with route modules for authentication, teams, projects, judging, leaderboards, uploads, payments, and admin operations.
- `Innovates/Backend/src/services` — Socket and leaderboard services for live event updates.

## Run the backend

```bash
cd Innovates/Backend
npm install
npm start
```

Configure database, Razorpay, Cloudinary, and authentication credentials with local environment variables before running. Never commit those values.

## Front end

The front end is plain HTML, CSS, and JavaScript. Open the desired page from `Innovates/Front-end` through a static server during development.
