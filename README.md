# Student Management System Using MongoDB and MVC Architecture

## Objective

Learn how to design and build a Node.js application using the Model-View-Controller (MVC) architecture to manage student data stored in MongoDB. This task helps you understand how to separate concerns, structure backend logic clearly, and interact with a database using Mongoose.

## Task Description

Create a student management system using Node.js, Express.js, and MongoDB (with Mongoose). Define a Student model with properties like name, age, and course. Implement a controller to handle CRUD operations (create, read, update, delete) on student data. Set up routes to connect client requests to the appropriate controller methods. Use Mongoose to handle all database interactions. Organize your codebase into separate folders for models, controllers, and routes to follow MVC principles clearly.

## Features

- **Create Student**: Add new students to the database with name, age, and course
- **Read Students**: Retrieve all students or fetch a specific student by ID
- **Update Student**: Modify existing student details by ID
- **Delete Student**: Remove a student from the database by ID
- **MVC Architecture**: Clear separation of concerns with organized folder structure
- **Data Validation**: Ensure all student data meets schema requirements
- **Error Handling**: Comprehensive error handling for all operations
- **RESTful API**: Follow REST principles with proper HTTP methods and status codes
- **MongoDB Integration**: Persistent data storage using MongoDB with Mongoose ODM

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14 or higher) - [Download Node.js](https://nodejs.org/)
- **MongoDB** - [Download MongoDB](https://www.mongodb.com/try/download/community) or use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (free cloud database)
- **npm** (comes with Node.js) or **yarn**
- A code editor (VS Code, Sublime Text, etc.)
- An API testing tool (Postman, Thunder Client, curl, or Insomnia)

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/SachinKumarGupta04/student-management-mvc.git
cd student-management-mvc
```

### 2. Initialize Node.js Project

If starting from scratch:

```bash
npm init -y
```

### 3. Install Dependencies

Install Express, Mongoose, and other required packages:

```bash
npm install express mongoose
npm install --save-dev nodemon dotenv
```

### 4. Project Structure

Create the following MVC folder structure:

```
student-management-mvc/
├── node_modules/
├── src/
│   ├── server.js
│   ├── config/
│   │   └── database.js
│   ├── models/
│   │   └── Student.js
│   ├── routes/
│   │   └── studentRoutes.js
│   └── controllers/
│       └── studentController.js
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory:

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/studentdb

# For MongoDB Atlas, use:
# MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/studentdb
```

### 6. Configure package.json Scripts

Add the following scripts to your `package.json`:

```json
"scripts": {
  "start": "node src/server.js",
  "dev": "nodemon src/server.js"
}
```

### 7. Run the Application

For development (with auto-reload):

```bash
npm run dev
```

For production:

```bash
npm start
```

The server will start on `http://localhost:3000` (or the port you configure).

## API Endpoint Overview

### Base URL

```
http://localhost:3000/api
```

### Endpoints

#### 1. Get All Students

```http
GET /api/students
```

**Description**: Retrieves all students from the database.

**Response**:

```json
{
  "success": true,
  "count": 2,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "age": 20,
      "course": "Computer Science",
      "createdAt": "2025-10-30T08:00:00.000Z",
      "updatedAt": "2025-10-30T08:00:00.000Z"
    },
    {
      "_id": "507f1f77bcf86cd799439012",
      "name": "Jane Smith",
      "age": 22,
      "course": "Mathematics",
      "createdAt": "2025-10-30T08:05:00.000Z",
      "updatedAt": "2025-10-30T08:05:00.000Z"
    }
  ]
}
```

#### 2. Get Student by ID

```http
GET /api/students/:id
```

**Description**: Retrieves a specific student by their ID.

**Example**: `GET /api/students/507f1f77bcf86cd799439011`

**Response**:

```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "age": 20,
    "course": "Computer Science",
    "createdAt": "2025-10-30T08:00:00.000Z",
    "updatedAt": "2025-10-30T08:00:00.000Z"
  }
}
```

#### 3. Create a New Student

```http
POST /api/students
Content-Type: application/json

{
  "name": "Alice Johnson",
  "age": 21,
  "course": "Engineering"
}
```

**Description**: Adds a new student to the database.

**Request Body**:

- `name` (string, required): Student's full name
- `age` (number, required): Student's age (must be positive)
- `course` (string, required): Student's enrolled course

**Response**:

```json
{
  "success": true,
  "message": "Student created successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439013",
    "name": "Alice Johnson",
    "age": 21,
    "course": "Engineering",
    "createdAt": "2025-10-30T08:10:00.000Z",
    "updatedAt": "2025-10-30T08:10:00.000Z"
  }
}
```

#### 4. Update Student by ID

```http
PUT /api/students/:id
Content-Type: application/json

{
  "name": "John Smith",
  "age": 21
}
```

**Description**: Updates an existing student's details.

**Example**: `PUT /api/students/507f1f77bcf86cd799439011`

**Response**:

```json
{
  "success": true,
  "message": "Student updated successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Smith",
    "age": 21,
    "course": "Computer Science",
    "createdAt": "2025-10-30T08:00:00.000Z",
    "updatedAt": "2025-10-30T08:15:00.000Z"
  }
}
```

#### 5. Delete Student by ID

```http
DELETE /api/students/:id
```

**Description**: Removes a student from the database.

**Example**: `DELETE /api/students/507f1f77bcf86cd799439011`

**Response**:

```json
{
  "success": true,
  "message": "Student deleted successfully"
}
```

### Error Responses

All error responses follow this format:

```json
{
  "success": false,
  "error": "Error message describing what went wrong"
}
```

**Common HTTP Status Codes**:

- `200 OK`: Successful GET, PUT, DELETE request
- `201 Created`: Successful POST request
- `400 Bad Request`: Invalid data provided or validation error
- `404 Not Found`: Student ID not found
- `500 Internal Server Error`: Database or server error

## Data Model

### Student Schema

```javascript
const studentSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: [true, 'Student name is required'],
      trim: true,
      maxlength: [100, 'Student name cannot exceed 100 characters']
    },
    age: {
      type: Number,
      required: [true, 'Student age is required'],
      min: [1, 'Age must be at least 1'],
      max: [150, 'Age must be less than 150']
    },
    course: {
      type: String,
      required: [true, 'Course is required'],
      trim: true
    }
  },
  {
    timestamps: true // Automatically adds createdAt and updatedAt fields
  }
);
```

## Testing the API

### Using cURL

**Get all students**:

```bash
curl http://localhost:3000/api/students
```

**Create a new student**:

```bash
curl -X POST http://localhost:3000/api/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Bob Wilson","age":23,"course":"Physics"}'
```

**Get student by ID**:

```bash
curl http://localhost:3000/api/students/507f1f77bcf86cd799439011
```

**Update student**:

```bash
curl -X PUT http://localhost:3000/api/students/507f1f77bcf86cd799439011 \
  -H "Content-Type: application/json" \
  -d '{"age":24}'
```

**Delete student**:

```bash
curl -X DELETE http://localhost:3000/api/students/507f1f77bcf86cd799439011
```

### Using Postman

1. Import the collection or create requests manually
2. Set base URL to `http://localhost:3000/api`
3. Test each endpoint with appropriate HTTP methods
4. Verify responses match expected JSON format

## Implementation Guidelines

### MVC Architecture

**Model** (`models/Student.js`):
- Defines the data structure and schema
- Handles data validation rules
- Interacts directly with MongoDB

**Controller** (`controllers/studentController.js`):
- Contains business logic
- Handles request processing
- Manages responses and error handling
- Calls model methods for data operations

**Routes** (`routes/studentRoutes.js`):
- Maps HTTP endpoints to controller methods
- Defines API structure
- Handles routing logic

### Validation Rules

- **Name**: Required, string, max 100 characters, trimmed
- **Age**: Required, number, must be between 1 and 150
- **Course**: Required, string, trimmed
- **ID validation**: Must be valid MongoDB ObjectId format

### Best Practices

- Use async/await for asynchronous operations
- Implement proper error handling with try-catch blocks
- Use Mongoose schema validation
- Return consistent JSON response format
- Use appropriate HTTP status codes
- Separate concerns (routes, controllers, models)
- Use environment variables for configuration
- Add timestamps to track creation and updates
- Follow RESTful API conventions
- Implement input sanitization

## Technologies Used

- **Node.js**: JavaScript runtime environment
- **Express.js**: Fast, minimalist web framework
- **Mongoose**: MongoDB object modeling tool
- **MongoDB**: NoSQL database for data persistence
- **dotenv**: Environment variable management
- **Nodemon**: Development tool for auto-restarting server

## Learning Outcomes

By completing this project, you will learn:

- How to implement MVC architecture in Node.js
- Setting up and connecting to MongoDB using Mongoose
- Defining Mongoose schemas and models
- Implementing CRUD operations with Mongoose methods
- RESTful API design principles
- Data validation and error handling
- Database query operations
- Asynchronous programming in Node.js
- Environment configuration management
- Separation of concerns in application structure
- Controller and routing patterns

## Contributing

Feel free to fork this repository and submit pull requests for improvements or additional features such as:

- Search and filtering functionality
- Pagination support
- Advanced validation rules
- Student enrollment management
- Authentication and authorization
- Grade tracking system
- Course management
- Attendance tracking

## License

This project is open source and available for educational purposes.

## Support

If you encounter any issues or have questions, please open an issue in this repository.

## Acknowledgments

This project is designed as a learning exercise to understand MVC architecture and CRUD operations with Mongoose and MongoDB in a Node.js environment.
