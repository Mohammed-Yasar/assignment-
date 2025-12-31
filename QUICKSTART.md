# Quick Start Guide

Get the entire application running in 10 minutes!

## Prerequisites

- Node.js 16+ ([Download](https://nodejs.org/))
- MongoDB ([Local](https://docs.mongodb.com/manual/installation/) or [Atlas Cloud](https://www.mongodb.com/cloud/atlas))
- A terminal/command prompt

## 5-Minute Setup

### Step 1: Backend Setup (2 minutes)

```bash
# Open terminal in the Assignment folder
cd backend

# Install dependencies
npm install

# Create .env file with these values:
# MONGODB_URI=mongodb://localhost:27017/task-manager
# JWT_SECRET=your_super_secret_key
# PORT=5000

# Start backend server
npm run dev
```

**Expected output:**
```
Server running on port 5000
MongoDB Connected: localhost
```

### Step 2: Frontend Setup (2 minutes)

```bash
# Open a NEW terminal in the Assignment folder
cd frontend

# Install dependencies
npm install

# Create .env file with:
# VITE_API_URL=http://localhost:5000/api

# Start frontend dev server
npm run dev
```

**Expected output:**
```
  VITE v5.0.0  ready in XXX ms

  ➜  Local:   http://localhost:3000/
  ➜  press h to show help
```

### Step 3: Start Using the App (1 minute)

1. Browser opens to `http://localhost:3000`
2. Click "Create one" to register
3. Fill in name, email, password
4. Click "Create Account"
5. You're logged in! 🎉

## Test the Features

### Register a User
1. Go to http://localhost:3000/register
2. Enter:
   - Name: `John Doe`
   - Email: `john@example.com`
   - Password: `password123`
   - Confirm Password: `password123`
3. Click "Create Account"

### Create a Task
1. On Dashboard, click "New Task"
2. Enter:
   - Title: `Learn React`
   - Description: `Complete the React tutorial`
   - Status: `Pending`
3. Click "Create Task"

### Edit/Delete Task
- Click "Edit" to modify task
- Click "Delete" to remove task

### Search & Filter
- Type in search box to find tasks by title
- Use status dropdown to filter pending/completed

### Logout
- Click "Logout" button in top right

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Backend won't start | Check if port 5000 is available, or change PORT in .env |
| Frontend can't connect to backend | Verify backend is running on 5000, check VITE_API_URL in .env |
| MongoDB connection error | Ensure MongoDB is running locally (mongod) or use Atlas |
| npm install takes forever | Try `npm cache clean --force` then `npm install` again |

## Project Files Explained

### Backend (`backend/` folder)
- `server.js` - Main server file
- `controllers/` - Business logic (register, login, tasks)
- `models/` - Database schemas (User, Task)
- `routes/` - API endpoints
- `middleware/` - Auth verification, error handling
- `.env` - Configuration variables

### Frontend (`frontend/` folder)
- `src/pages/` - Page components (Login, Register, Dashboard)
- `src/components/` - Reusable components (ProtectedRoute)
- `src/context/` - State management (AuthContext)
- `src/services/` - API calls (api.js)
- `src/App.jsx` - Router configuration
- `.env` - Frontend configuration

## Key Features Demonstrated

✅ User authentication with JWT tokens
✅ Password hashing with bcrypt
✅ Protected routes (frontend & backend)
✅ Task CRUD operations
✅ Search and filter functionality
✅ Clean component architecture
✅ Error handling
✅ Form validation

## Next Steps

1. **Explore the code** - Read through files to understand the architecture
2. **Test with Postman** - See `API_DOCUMENTATION.md` for all endpoints
3. **Make modifications** - Try adding new features
4. **Deploy** - See README.md for deployment instructions

## Common Questions

**Q: Can I use this code in production?**
A: Not directly. For production: use strong JWT_SECRET, enable HTTPS, use MongoDB Atlas, add rate limiting, and implement 2FA.

**Q: How do I add new features?**
A: Follow the existing patterns:
1. Create a model (if new data type)
2. Create a controller (business logic)
3. Create routes
4. Create frontend components
5. Call API from components

**Q: Can I deploy both frontend and backend?**
A: Yes! See README.md section "Scaling Considerations" for deployment options.

## Support

- See README.md for full documentation
- See BACKEND_SETUP.md for backend details
- See FRONTEND_SETUP.md for frontend details
- See API_DOCUMENTATION.md for API examples

---

**You're all set! Start building! 🚀**
