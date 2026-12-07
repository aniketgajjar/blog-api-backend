# Task Manager REST API

A RESTful Task Management API built using **Node.js, Express.js, MongoDB, and Mongoose**. This project provides endpoints to create, retrieve, update, delete, and filter tasks through a clean and structured backend architecture.

The project focuses on REST API fundamentals, CRUD operations, MongoDB integration, request handling, and reusable backend utilities.

## Features

- Create new tasks
- Retrieve all tasks
- Retrieve a single task by ID
- Update task description and status
- Delete tasks
- Filter tasks by status
- Retrieve completed and incomplete tasks
- MongoDB Atlas database integration
- Mongoose schema validation
- Centralized error-handling middleware
- Reusable API response utility
- Environment variable configuration
- RESTful API architecture

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB Atlas | Cloud database |
| Mongoose | MongoDB object modeling |
| dotenv | Environment variable management |
| Nodemon | Development server monitoring |
| Postman | API testing |

## Project Structure

```text
task-manager-api/
│
├── src/
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   └── task.controller.js
│   │
│   ├── middlewares/
│   │   └── error.middleware.js
│   │
│   ├── models/
│   │   └── task.model.js
│   │
│   ├── routes/
│   │   └── task.routes.js
│   │
│   ├── utils/
│   │   └── response.js
│   │
│   ├── app.js
│   └── server.js
│
├── .env
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Getting Started

Follow these instructions to run the project locally.

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd task-manager-api
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the root directory.

```env
PORT=5000
NODE_ENV=development
MONGO_URI=your_mongodb_atlas_connection_string
```

Replace the MongoDB connection string with your actual MongoDB Atlas connection URI.

**Important:** Never upload your actual `.env` file or database credentials to GitHub.

### 5. Start the development server

```bash
npm run dev
```

To run the project in production mode:

```bash
npm start
```

The server will run at:

```text
http://localhost:5000
```

Health check endpoint:

```http
GET http://localhost:5000/api/health
```

## Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Port on which the server runs |
| `NODE_ENV` | Application environment |
| `MONGO_URI` | MongoDB Atlas connection string |

## Task Model

Each task contains the following fields:

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique task identifier |
| `description` | String | Task description (required) |
| `status` | String | Current task status |
| `createdAt` | Date | Task creation timestamp |
| `updatedAt` | Date | Last update timestamp |

### Available Task Statuses

- `TODO` — Task has not been started.
- `IN_PROGRESS` — Task is currently being worked on.
- `DONE` — Task has been completed.

The default status of a newly created task is `TODO`.

## API Documentation

Base URL:

```text
http://localhost:5000/api
```

### 1. Health Check

Check whether the API server is running.

| Method | Endpoint |
|---|---|
| GET | `/health` |

### 2. Create Task

Create a new task.

| Method | Endpoint |
|---|---|
| POST | `/tasks` |

**Request Body:**

```json
{
  "description": "Learn Node.js",
  "status": "TODO"
}
```

**Success Response:** `201 Created`

```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "_id": "YOUR_TASK_ID",
    "description": "Learn Node.js",
    "status": "TODO"
  }
}
```

### 3. Get All Tasks

Retrieve all tasks.

| Method | Endpoint |
|---|---|
| GET | `/tasks` |

Example:

```http
GET /api/tasks
```

### 4. Get Task By ID

Retrieve a specific task using its MongoDB ID.

| Method | Endpoint |
|---|---|
| GET | `/tasks/:id` |

Example:

```http
GET /api/tasks/YOUR_TASK_ID
```

### 5. Update Task

Update a task's description or status.

| Method | Endpoint |
|---|---|
| PUT | `/tasks/:id` |

**Request Body:**

```json
{
  "description": "Learn Advanced Node.js",
  "status": "IN_PROGRESS"
}
```

You can also update only one supported field.

Example:

```json
{
  "status": "DONE"
}
```

### 6. Delete Task

Delete a specific task using its ID.

| Method | Endpoint |
|---|---|
| DELETE | `/tasks/:id` |

Example:

```http
DELETE /api/tasks/YOUR_TASK_ID
```

## Task Filtering

The API supports filtering tasks using query parameters.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tasks` | Retrieve all tasks |
| GET | `/tasks?status=TODO` | Retrieve TODO tasks |
| GET | `/tasks?status=IN_PROGRESS` | Retrieve in-progress tasks |
| GET | `/tasks?status=DONE` | Retrieve completed tasks |
| GET | `/tasks?completed=true` | Retrieve completed tasks |
| GET | `/tasks?completed=false` | Retrieve incomplete tasks |

**Note:** Incomplete tasks include both `TODO` and `IN_PROGRESS` statuses.

If both `status` and `completed` are supplied, the `completed` filter takes precedence in the current implementation.

## HTTP Status Codes

The API uses standard HTTP status codes to communicate request results.

| Status Code | Meaning |
|---|---|
| `200` | OK — Request successful |
| `201` | Created — Resource created successfully |
| `400` | Bad Request — Invalid input or task ID |
| `404` | Not Found — Task does not exist |
| `500` | Internal Server Error — Unexpected server error |

## API Response Structure

The API uses a consistent response structure.

**Success Response:**

```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {}
}
```

**Error Response:**

```json
{
  "success": false,
  "message": "Something went wrong"
}
```

The reusable response utility is located at:

```text
src/utils/response.js
```

Unexpected errors are handled through centralized error middleware:

```text
src/middlewares/error.middleware.js
```

## Testing

You can test the API endpoints using **Postman**.

Recommended testing workflow:

1. Start the backend server.
2. Check the health endpoint.
3. Create a task using POST.
4. Retrieve all tasks using GET.
5. Retrieve an individual task using its ID.
6. Update task information using PUT.
7. Filter tasks using query parameters.
8. Delete a task using DELETE.
9. Test invalid IDs and nonexistent tasks.

## Git Commands

Initialize Git if necessary:

```bash
git init
```

Add project files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "chore: initialize task manager API project"
```

Push to GitHub:

```bash
git push origin main
```

## Future Improvements

The following features can be added to make the API more production-ready:

- Pagination and sorting
- Search tasks by description
- Advanced request validation
- Authentication and authorization using JWT
- User-specific task management
- Rate limiting
- Security headers using Helmet
- CORS configuration
- Request logging
- Automated API testing
- API documentation using Swagger

## Learning Outcomes

Through this project, I practiced:

- Building RESTful APIs using Express.js
- Understanding CRUD operations
- Connecting Node.js applications with MongoDB Atlas
- Working with Mongoose models and schemas
- Implementing dynamic route parameters and query parameters
- Handling asynchronous database operations
- Implementing centralized error handling
- Creating reusable utility functions
- Organizing backend code using a modular folder structure
- Testing APIs using Postman
- Managing project versions using Git and GitHub

## Author

**An aspiring MERN Stack Developer**

Built as a backend development learning project to strengthen Node.js, Express.js, MongoDB, and REST API development fundamentals.

---

⭐ If you find this project useful, consider giving it a star!
