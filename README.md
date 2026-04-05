# Authentication App - Agentic AI Focused MVC Architecture

A modern authentication system built with React, TypeScript, Tailwind CSS, and Express.js. This project emphasizes an agentic AI-inspired design: goal-directed flows, intelligent user guidance, and modular architecture that supports future AI-driven improvements.

## Project Structure

```
├── backend/                 # Express.js backend with MVC architecture
│   ├── config/             # Database and email configuration
│   ├── controllers/        # Business logic
│   ├── middleware/         # Authentication middleware
│   ├── models/            # Database models
│   ├── routes/            # API routes
│   ├── views/             # Response formatting
│   ├── server.js          # Main server file
│   └── package.json       # Backend dependencies
├── frontend/              # React frontend
│   ├── src/
│   │   ├── components/ui/ # shadcn/ui components
│   │   ├── pages/        # Authentication pages
│   │   ├── lib/          # Utility functions
│   │   └── App.tsx       # Main app component
│   └── package.json      # Frontend dependencies
├── model/                 # Python model API for code analysis or AI integration
│   └── api.py             # FastAPI service for AI/code tooling
└── README.md
```

## Features

- 🔐 **Login/Signup** - Email and password authentication
- 📧 **Forgot Password** - Email OTP verification and password reset
- 🌙 **Dark Theme** - Beautiful dark UI design
- 📱 **Responsive** - Mobile-friendly design
- ⚡ **MVC Architecture** - Clean separation of concerns
- 🔒 **JWT Authentication** - Secure token-based auth

## Setup Instructions

### 1. Backend Setup

```bash
cd backend
npm install
```

Update `.env` file with your credentials:
```env
PORT=3001
MONGODB_URI=mongodb://localhost:27017/auth-app
JWT_SECRET=your-super-secret-jwt-key-here
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
```

Start the backend server:
```bash
npm run dev
```

### 2. Frontend Setup

```bash
cd frontend
npm install
```

Start the frontend:
```bash
npm run dev
```

### 3. Model Folder Setup

The `model/` folder contains a Python FastAPI service that can be used for AI or code-analysis integration.

Install dependencies and run the service:
```bash
cd model
python -m pip install fastapi uvicorn requests
uvicorn api:app --reload --host 127.0.0.1 --port 8000
```

The model API will be available at:
- http://127.0.0.1:8000/docs

> If you do not use the model API, this folder is optional for the core auth app.

### 4. Email Configuration

For Gmail:
1. Enable 2-factor authentication
2. Generate an App Password: Google Account → Security → App passwords
3. Use the generated password in `EMAIL_PASS`

## API Endpoints

- `POST /api/signup` - User registration
- `POST /api/login` - User login
- `GET /api/profile` - Get user profile (protected)
- `POST /api/send-otp` - Send OTP for password reset
- `POST /api/verify-otp` - Verify OTP
- `POST /api/reset-password` - Reset password

## Agentic AI Focus

This project is designed with agentic AI principles in mind:
- Goal-directed UX flows: authentication and recovery processes are structured to guide users step-by-step.
- Modular logic: backend controllers and frontend pages are separated so intelligent automation and decision-making can be added later.
- Clear feedback: responses and UI states support future AI agents that can suggest actions or diagnose issues.
- Extendable architecture: the MVC structure makes it easy to integrate AI-powered enhancements such as contextual help, adaptive prompts, or automated security checks.

## MVC Architecture

### Models
- `User.js` - User schema with password hashing

### Views
- `response.js` - Standardized API responses

### Controllers
- `authController.js` - Authentication business logic

### Routes
- `auth.js` - Authentication routes

### Middleware
- `auth.js` - JWT token verification

### Config
- `database.js` - MongoDB connection
- `email.js` - Email configuration

## Technologies Used

- **Backend**: Express.js, MongoDB, JWT, Nodemailer, bcryptjs
- **Frontend**: React 18, TypeScript, Tailwind CSS, shadcn/ui
- **Routing**: React Router
- **Styling**: Tailwind CSS with dark theme
- **Icons**: Lucide React

## Running the Application

1. Start MongoDB service
2. Start backend: `cd backend && npm run dev`
3. Start frontend: `cd frontend && npm run dev`

The app will be available at:
- Frontend: http://localhost:5173
- Backend: http://localhost:3001

## Notes

- OTPs expire after 5 minutes
- JWT tokens expire after 7 days
- Passwords are hashed using bcryptjs
- Clean MVC architecture for maintainability
- Responsive design for all devices