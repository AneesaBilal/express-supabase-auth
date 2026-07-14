# Express Supabase Authentication API

A simple authentication system built with **Express.js** and **Supabase Auth**.
This project provides secure **Sign Up** and **Login** endpoints using Supabase Authentication and includes a simple HTML interface for testing the APIs.

## Features

* User registration (Sign Up)
* User login
* Supabase Auth integration
* JWT session handling through Supabase
* Express.js REST API
* Simple frontend interface for testing
* Environment variable configuration
* Clean project structure

---

## Technologies Used

* Node.js
* Express.js
* Supabase Auth
* JavaScript
* HTML/CSS
* dotenv
* CORS

---

## Project Structure

```
express-supabase-auth/

│
├── public/
│   └── index.html          # Frontend testing interface
│
├── controllers/
│   └── authController.js   # Authentication logic
│
├── routes/
│   └── authRoutes.js       # Authentication routes
│
├── services/
│   └── supabase.js         # Supabase client configuration
│
├── .env                    # Environment variables
├── .env.example            # Example environment file
├── .gitignore
├── app.js                  # Express server
└── package.json
```

---

# Installation and Setup

## 1. Clone the Repository

```bash
git clone <repository-url>
```

Move into the project folder:

```bash
cd express-supabase-auth
```

---

## 2. Install Dependencies

Run:

```bash
npm install
```

This installs:

* Express
* Supabase client
* dotenv
* CORS

---

## 3. Configure Environment Variables

Create a `.env` file in the root folder.

Add:

```env
SUPABASE_URL=your_supabase_project_url

SUPABASE_ANON_KEY=your_supabase_anon_key

PORT=3000
```

Get these values from:

```
Supabase Dashboard
        ↓
Project Settings
        ↓
API
```

---

# Running the Project

Start the server:

```bash
node app.js
```

If everything is configured correctly, you will see:

```
Server running on port 3000
```

Open your browser:

```
http://localhost:3000
```

---

# API Endpoints

## 1. Sign Up

### Request

```
POST /api/auth/signup
```

### Body

```json
{
  "email": "user@gmail.com",
  "password": "password123"
}
```

### Response

```json
{
  "success": true,
  "message": "User registered successfully"
}
```

---

## 2. Login

### Request

```
POST /api/auth/login
```

### Body

```json
{
  "email": "user@gmail.com",
  "password": "password123"
}
```

### Response

```json
{
  "success": true,
  "message": "Login successful"
}
```

---

# How Authentication Works

1. User enters email and password in the frontend.
2. Data is sent to the Express API.
3. Express communicates with Supabase Auth.
4. Supabase stores and verifies user credentials.
5. On successful login, Supabase returns a JWT session token.

Flow:

```
Frontend
   |
   ↓
Express API
   |
   ↓
Supabase Auth
   |
   ↓
User Session
```

---

# Testing

You can test authentication using:

* Browser interface (`index.html`)
* Postman
* Thunder Client extension in VS Code

---

# Environment Security

The `.env` file contains sensitive information and should not be uploaded to GitHub.

The `.gitignore` file prevents:

```
.env
node_modules/
```

from being committed.

---

# Future Improvements

* Add user profile management
* Add protected routes using JWT middleware
* Add password reset functionality
* Add Google OAuth login
* Store additional user information in Supabase tables

---

## Author

Your Name

## License

This project is for learning purposes.

