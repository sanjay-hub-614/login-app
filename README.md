# Full Stack Login Application

This is a simple Full Stack Login Application built using React for the frontend and Node.js with Express for the backend.

## Technologies Used

Frontend:
- React
- Vite
- Axios

Backend:
- Node.js
- Express.js
- CORS

## Features

- User login with username and password
- Credential validation using backend API
- Error message for invalid login
- Successful login redirects to Welcome page
- Username stored in localStorage

## Project Structure

login-app
│
├── backend
│   └── server.js
│
├── frontend
│   └── src
│       ├── App.jsx
│       ├── Login.jsx
│       └── Welcome.jsx

## API Endpoint

POST /login

Example request:

{
  "username": "admin",
  "password": "admin"
}

Success Response:

Status: 200 OK

{
  "message": "Login successful"
}

Failure Response:

Status: 401 Unauthorized

{
  "message": "Invalid credentials"
}

## How to Run the Project

### Run Backend

```bash
cd backend
npm install
node server.js
