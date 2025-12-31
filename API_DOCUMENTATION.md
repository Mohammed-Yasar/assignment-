# Postman API Testing Guide

This document provides curl and Postman examples for testing all endpoints.

## Base URL
```
http://localhost:5000/api
```

---

## Authentication Endpoints

### 1. Register User

**Endpoint:** `POST /auth/register`

**cURL:**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }'
```

**Postman:**
- Method: `POST`
- URL: `http://localhost:5000/api/auth/register`
- Body (JSON):
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Success Response (201):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "65f1a2c3b4e5d6f7g8h9i0j1",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

**Save the token** for next requests!

---

### 2. Login User

**Endpoint:** `POST /auth/login`

**cURL:**
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

**Postman:**
- Method: `POST`
- URL: `http://localhost:5000/api/auth/login`
- Body (JSON):
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Success Response (200):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "65f1a2c3b4e5d6f7g8h9i0j1",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

---

## User Endpoints (Protected)

All endpoints below require JWT token in Authorization header:
```
Authorization: Bearer YOUR_TOKEN_HERE
```

### 3. Get User Profile

**Endpoint:** `GET /users/profile`

**cURL:**
```bash
curl -X GET http://localhost:5000/api/users/profile \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Postman:**
- Method: `GET`
- URL: `http://localhost:5000/api/users/profile`
- Headers:
  - Key: `Authorization`
  - Value: `Bearer YOUR_TOKEN_HERE`

**Success Response (200):**
```json
{
  "user": {
    "id": "65f1a2c3b4e5d6f7g8h9i0j1",
    "name": "John Doe",
    "email": "john@example.com",
    "createdAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

### 4. Update User Profile

**Endpoint:** `PUT /users/profile`

**cURL:**
```bash
curl -X PUT http://localhost:5000/api/users/profile \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Updated",
    "email": "john.updated@example.com"
  }'
```

**Postman:**
- Method: `PUT`
- URL: `http://localhost:5000/api/users/profile`
- Headers:
  - Key: `Authorization`
  - Value: `Bearer YOUR_TOKEN_HERE`
- Body (JSON):
```json
{
  "name": "John Updated",
  "email": "john.updated@example.com"
}
```

**Success Response (200):**
```json
{
  "user": {
    "id": "65f1a2c3b4e5d6f7g8h9i0j1",
    "name": "John Updated",
    "email": "john.updated@example.com",
    "createdAt": "2024-01-15T10:30:00.000Z"
  }
}
```

---

## Task Endpoints (Protected)

All endpoints below require JWT token in Authorization header.

### 5. Create Task

**Endpoint:** `POST /tasks`

**cURL:**
```bash
curl -X POST http://localhost:5000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Complete project",
    "description": "Finish the React components",
    "status": "pending"
  }'
```

**Postman:**
- Method: `POST`
- URL: `http://localhost:5000/api/tasks`
- Headers:
  - Key: `Authorization`
  - Value: `Bearer YOUR_TOKEN_HERE`
- Body (JSON):
```json
{
  "title": "Complete project",
  "description": "Finish the React components",
  "status": "pending"
}
```

**Success Response (201):**
```json
{
  "task": {
    "_id": "65f1a2c3b4e5d6f7g8h9i0j2",
    "title": "Complete project",
    "description": "Finish the React components",
    "status": "pending",
    "userId": "65f1a2c3b4e5d6f7g8h9i0j1",
    "createdAt": "2024-01-15T11:30:00.000Z",
    "updatedAt": "2024-01-15T11:30:00.000Z"
  }
}
```

---

### 6. Get All Tasks (with filters)

**Endpoint:** `GET /tasks?status=pending&search=project`

**Query Parameters:**
- `status` (optional): `pending` or `completed`
- `search` (optional): Search by task title

**cURL:**
```bash
# Get all tasks
curl -X GET http://localhost:5000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"

# Get only pending tasks
curl -X GET "http://localhost:5000/api/tasks?status=pending" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"

# Search tasks
curl -X GET "http://localhost:5000/api/tasks?search=project" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"

# Combine filters
curl -X GET "http://localhost:5000/api/tasks?status=pending&search=project" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Postman:**
- Method: `GET`
- URL: `http://localhost:5000/api/tasks`
- Headers:
  - Key: `Authorization`
  - Value: `Bearer YOUR_TOKEN_HERE`
- Params:
  - status: `pending` (optional)
  - search: `project` (optional)

**Success Response (200):**
```json
{
  "tasks": [
    {
      "_id": "65f1a2c3b4e5d6f7g8h9i0j2",
      "title": "Complete project",
      "description": "Finish the React components",
      "status": "pending",
      "userId": "65f1a2c3b4e5d6f7g8h9i0j1",
      "createdAt": "2024-01-15T11:30:00.000Z",
      "updatedAt": "2024-01-15T11:30:00.000Z"
    }
  ]
}
```

---

### 7. Get Single Task

**Endpoint:** `GET /tasks/:id`

**cURL:**
```bash
curl -X GET http://localhost:5000/api/tasks/65f1a2c3b4e5d6f7g8h9i0j2 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Postman:**
- Method: `GET`
- URL: `http://localhost:5000/api/tasks/65f1a2c3b4e5d6f7g8h9i0j2`
- Headers:
  - Key: `Authorization`
  - Value: `Bearer YOUR_TOKEN_HERE`

**Success Response (200):**
```json
{
  "task": {
    "_id": "65f1a2c3b4e5d6f7g8h9i0j2",
    "title": "Complete project",
    "description": "Finish the React components",
    "status": "pending",
    "userId": "65f1a2c3b4e5d6f7g8h9i0j1",
    "createdAt": "2024-01-15T11:30:00.000Z",
    "updatedAt": "2024-01-15T11:30:00.000Z"
  }
}
```

---

### 8. Update Task

**Endpoint:** `PUT /tasks/:id`

**cURL:**
```bash
curl -X PUT http://localhost:5000/api/tasks/65f1a2c3b4e5d6f7g8h9i0j2 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated task title",
    "description": "Updated description",
    "status": "completed"
  }'
```

**Postman:**
- Method: `PUT`
- URL: `http://localhost:5000/api/tasks/65f1a2c3b4e5d6f7g8h9i0j2`
- Headers:
  - Key: `Authorization`
  - Value: `Bearer YOUR_TOKEN_HERE`
- Body (JSON):
```json
{
  "title": "Updated task title",
  "description": "Updated description",
  "status": "completed"
}
```

**Success Response (200):**
```json
{
  "task": {
    "_id": "65f1a2c3b4e5d6f7g8h9i0j2",
    "title": "Updated task title",
    "description": "Updated description",
    "status": "completed",
    "userId": "65f1a2c3b4e5d6f7g8h9i0j1",
    "createdAt": "2024-01-15T11:30:00.000Z",
    "updatedAt": "2024-01-15T12:30:00.000Z"
  }
}
```

---

### 9. Delete Task

**Endpoint:** `DELETE /tasks/:id`

**cURL:**
```bash
curl -X DELETE http://localhost:5000/api/tasks/65f1a2c3b4e5d6f7g8h9i0j2 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Postman:**
- Method: `DELETE`
- URL: `http://localhost:5000/api/tasks/65f1a2c3b4e5d6f7g8h9i0j2`
- Headers:
  - Key: `Authorization`
  - Value: `Bearer YOUR_TOKEN_HERE`

**Success Response (200):**
```json
{
  "message": "Task deleted successfully"
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "message": "Please provide name, email, and password"
}
```

### 401 Unauthorized (Invalid Credentials)
```json
{
  "message": "Invalid credentials"
}
```

### 401 Unauthorized (Invalid Token)
```json
{
  "message": "Invalid token"
}
```

### 401 Unauthorized (Token Expired)
```json
{
  "message": "Token expired"
}
```

### 403 Forbidden (Not Authorized)
```json
{
  "message": "Not authorized"
}
```

### 404 Not Found
```json
{
  "message": "Task not found"
}
```

### 500 Server Error
```json
{
  "message": "Server error"
}
```

---

## Testing Flow

1. **Register User**
   - POST /auth/register
   - Save the token returned

2. **Verify Login**
   - POST /auth/login with same credentials
   - Should get same token

3. **Get Profile**
   - GET /users/profile with token
   - Should return user data

4. **Create Multiple Tasks**
   - POST /tasks (multiple times with different data)
   - Save task IDs

5. **Get All Tasks**
   - GET /tasks
   - Should return all created tasks

6. **Filter Tasks**
   - GET /tasks?status=pending
   - GET /tasks?search=keyword

7. **Update a Task**
   - PUT /tasks/:id with status="completed"
   - Verify fields changed

8. **Get Single Task**
   - GET /tasks/:id
   - Should return updated task

9. **Delete a Task**
   - DELETE /tasks/:id
   - Should return success message

10. **Verify Deletion**
    - GET /tasks
    - Deleted task should not appear

---

## Tips

### In Postman

1. Create a **Collection** for this API
2. Use **Postman Environment Variables**:
   - `{{base_url}}` = http://localhost:5000/api
   - `{{token}}` = Your JWT token
   - Update token when you register/login
3. Use **Authorization Tab**:
   - Type: Bearer Token
   - Token: `{{token}}`
   - This auto-adds header to all requests

### Debugging

- Check server console for detailed error logs
- Verify token is valid (hasn't expired)
- Check task ID exists before updating/deleting
- Verify you own the task (created it)
- Check Content-Type is always application/json

