 Task Management API
A simple Task Management REST API built using Node.js, Express, MongoDB, and JWT Authentication.

This project allows users to:

Register

Login

Create tasks

View tasks

Update tasks

Delete tasks

🚀 Technologies Used
Node.js

Express.js

MongoDB

Mongoose

JWT (JSON Web Token)

bcryptjs

dotenv

cors

📂 Project Structure
task-api
│
├── src
│   ├── config
│   │   └── database.js
│   ├── controllers
│   │   ├── authController.js
│   │   └── taskController.js
│   ├── middleware
│   │   └── authMiddleware.js
│   ├── models
│   │   ├── User.js
│   │   └── Task.js
│   ├── routes
│   │   ├── authRoutes.js
│   │   └── taskRoutes.js
│
├── .env
├── server.js
├── package.json
└── screenshots
⚙️ Installation & Setup
1️⃣ Clone or Download the Project
Extract the project folder.

2️⃣ Install Dependencies
Open terminal inside project folder and run:

npm install
3️⃣ Create .env File
Create a .env file in root folder and add:

PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/taskdb
JWT_SECRET=mysecretkey
4️⃣ Start the Server
node server.js
You should see:

MongoDB Connected: 127.0.0.1
Server running on port 5000
🔐 Authentication APIs
🔹 Register User
POST

/api/auth/register
Body:

{
  "name": "Prajwal",
  "email": "prajwal@gmail.com",
  "password": "123456"
}
🔹 Login User
POST

/api/auth/login
Body:

{
  "email": "prajwal@gmail.com",
  "password": "123456"
}
Response returns JWT token.

📋 Task APIs (Protected Routes)
⚠️ These routes require JWT token in headers:

Authorization: Bearer <your_token>
🔹 Create Task
POST

/api/tasks
Body:

{
  "title": "Complete internship project",
  "description": "Finish before deadline"
}
🔹 Get All Tasks
GET

/api/tasks
🔹 Update Task
PUT

/api/tasks/:id
Body:

{
  "completed": true
}
🔹 Delete Task
DELETE

/api/tasks/:id
🖼 Screenshots
Screenshots are available in the screenshots folder:

Register

Login

Create Task

Get Tasks

Update Task

Delete Task

Server Running

👨‍💻 Author
Prajwal Mali

✅ Features
✔ User Registration
✔ User Login
✔ Password Hashing
✔ JWT Authentication
✔ Protected Routes
✔ Create Task
✔ View Tasks
✔ Update Task
✔ Delete Task

🔥 This project demonstrates backend API development using Node.js and MongoDB with authentication.