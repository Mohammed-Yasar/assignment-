# Task Manager App

A full-stack web application for managing tasks with user authentication. Built with React, Node.js, Express, and MongoDB.

## Quick Start

### Prerequisites
- Node.js 16+
- MongoDB (local or Atlas)

### Setup

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

## Features

- User registration and login with JWT authentication
- Create, read, update, delete tasks
- Search and filter tasks by status
- User profile management
- Password hashing with bcrypt
- Protected routes on frontend and backend

## Tech Stack

**Backend:** Node.js, Express, MongoDB, Mongoose, JWT, bcryptjs
**Frontend:** React, Vite, TailwindCSS, Axios, React Router

## Project Structure

```
Assignment/
├── backend/
│   ├── controllers/       # Business logic
│   ├── models/           # Database schemas
│   ├── routes/           # API endpoints
│   ├── middleware/       # Auth & error handling
│   ├── config/           # Database connection
│   └── server.js         # Express app
│
└── frontend/
    ├── src/
    │   ├── pages/        # Login, Register, Dashboard
    │   ├── components/   # Reusable components
    │   ├── context/      # Auth state
    │   ├── services/     # API calls
    │   └── App.jsx       # Router
```

## API Endpoints

All endpoints below require `Authorization: Bearer <token>` header (except register/login).

### Authentication
- `POST /api/auth/register` - Create account
- `POST /api/auth/login` - Login

### Users
- `GET /api/users/profile` - Get profile
- `PUT /api/users/profile` - Update profile

### Tasks
- `POST /api/tasks` - Create task
- `GET /api/tasks?status=pending&search=title` - Get tasks
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task

## Environment Variables

### Backend (.env)
```
MONGODB_URI=mongodb://localhost:27017/task-manager
JWT_SECRET=your_secret_key_here
PORT=5000
NODE_ENV=development
```

### Frontend (.env)
```
VITE_API_URL=http://localhost:5000/api
```

## Security

- Passwords hashed with bcrypt (10 salt rounds)
- JWT tokens expire in 7 days
- Protected routes require valid token
- User data isolation (can only access own tasks)
- Input validation on client and server
- Safe error messages

## Deployment

### Backend
Deploy to: Railway, Render, Heroku

```bash
npm install
npm start
```

### Frontend
Deploy to: Vercel, Netlify

```bash
npm run build
```

## Learning

This project demonstrates:
- JWT authentication flow
- Password hashing and verification
- RESTful API design
- React Context API for state management
- Protected routes
- Form validation
- Error handling
- Database modeling

## License

MIT

## Support

For issues or questions, refer to:
- `QUICKSTART.md` - Setup guide
- `API_DOCUMENTATION.md` - Detailed API reference
