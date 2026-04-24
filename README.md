# 🎓 Student Management API (Experiment 10)

A robust and scalable RESTful API built with **Node.js**, **Express.js**, and **MongoDB**. This project demonstrates full CRUD (Create, Read, Update, Delete) operations for managing student records, featuring a clean architecture with dedicated routes, models, and controllers.

---

## 🎯 Project Objective

The primary goal of this project is to:
- Build professional REST APIs using Node.js and Express.js.
- Implement seamless database connectivity with MongoDB using Mongoose.
- Perform efficient CRUD operations on student data.
- Master backend routing and controller logic.
- Validate and test APIs using Postman and browser environments.

---

## 🚀 Features

- **✅ Create Record**: Add new student data (Name, Email, Course) to the database.
- **🔍 Read Records**: 
  - Fetch all registered students in a single request.
  - Retrieve detailed information for a specific student using their unique ID.
- **🔄 Update Record**: Modify existing student information dynamically.
- **🗑️ Delete Record**: Permanently remove student records from the system.

---

## 💻 Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **Node.js** | JavaScript Runtime Environment |
| **Express.js** | Fast, unopinionated web framework for Node.js |
| **MongoDB** | NoSQL Database for scalable data storage |
| **Mongoose** | Elegant MongoDB object modeling for Node.js |
| **CORS** | Middleware to enable Cross-Origin Resource Sharing |
| **Nodemon** | Development utility that monitors for changes and restarts the server |
| **Postman** | API testing and documentation tool |

---

## 📁 Project Structure

```text
experiment10/
├── models/
│   └── Student.js          # Mongoose schema and model definition
├── routes/
│   └── studentRoutes.js    # API route handlers for CRUD operations
├── node_modules/           # Project dependencies
├── package.json            # Project metadata and dependencies
├── server.js               # Entry point - Server configuration and DB connection
└── README.md               # Project documentation
```

---

## ⚙️ Installation & Setup

1. **Clone or Create Directory:**
   ```bash
   mkdir experiment10
   cd experiment10
   ```

2. **Initialize Project:**
   ```bash
   npm init -y
   ```

3. **Install Dependencies:**
   ```bash
   npm install express mongoose cors nodemon
   ```

4. **Environment Configuration:**
   Create a `.env` file in the root directory and add your MongoDB connection string:
   ```env
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   ```

5. **Run the Server:**
   ```bash
   npx nodemon server.js
   ```
   The server will start on `http://localhost:5000`.

---

## 🛣️ API Endpoints

### Student Routes (`/api/students`)

| Method | Endpoint | Description | Sample Body (JSON) |
| :--- | :--- | :--- | :--- |
| **POST** | `/` | Create a new student | `{"name": "John Doe", "email": "john@example.com", "course": "Computer Science"}` |
| **GET** | `/` | Get all students | N/A |
| **GET** | `/:id` | Get student by ID | N/A |
| **PUT** | `/:id` | Update student by ID | `{"course": "Software Engineering"}` |
| **DELETE** | `/:id` | Delete student by ID | N/A |

---

## 🛠️ Testing with Postman

1. **Create**: Send a `POST` request to `http://localhost:5000/api/students` with a JSON body.
2. **Read All**: Send a `GET` request to `http://localhost:5000/api/students`.
3. **Read Single**: Copy an `_id` from the "Read All" response and send a `GET` request to `http://localhost:5000/api/students/{id}`.
4. **Update**: Send a `PUT` request to `http://localhost:5000/api/students/{id}` with updated fields.
5. **Delete**: Send a `DELETE` request to `http://localhost:5000/api/students/{id}`.

---

## 📄 License

This project is licensed under the ISC License.

---

*Developed as part of the Backend Development Curriculum.*
"# exp_10" 
