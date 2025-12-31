 REST API — Authentication + Role-Based Access + Tasks

This project is a REST API built using Node.js, Express and MongoDB.

It showss:

User Registration & Login

Password hashing (bcrypt)

JWT authentication

Role-based access (user / admin)

Simple CRUD for tasks

🚀 Features

✔ Register & Login users
✔ Secure passwords (hashed)
✔ JWT token authentication
✔ Role support: user, admin
✔ Users can create & view their own tasks
✔ Admin can delete all tasks

🛠️ Tech Stack

Node.js

Express

MongoDB + Mongoose

bcryptjs

jsonwebtoken

dotenv

cors

⚙️ Setup & Run
1️⃣ Install dependencies
npm install

2️⃣ Create .env file (important)
MONGO_URI=your_mongo_connection_string
JWT_SECRET=secret123


Do NOT upload .env to GitHub.

3️⃣ Start server
node server.js


Server runs on:

http://localhost:5000

🔗 API Endpoints
👤 Auth

Register — POST

/register


Login — POST

/login


The login returns a JWT token.
Send it in headers:

Authorization: Bearer YOUR_TOKEN

📝 Tasks

Create Task — POST

/tasks


Get My Tasks — GET

/tasks


Delete All Tasks (Admin only) — DELETE

/tasks/all

🔒 Security Notes

Passwords are never stored as plain text

JWT protects private routes

Role check protects admin routes

.env is ignored using .gitignore
