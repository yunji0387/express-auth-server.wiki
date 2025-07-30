# Installation Guide

This guide will walk you through setting up the Express Authentication Server on your local development environment.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (>= 16.0.0) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js) or **yarn**
- **MongoDB** - Choose one:
  - [MongoDB Community Server](https://www.mongodb.com/try/download/community) (local)
  - [MongoDB Atlas](https://www.mongodb.com/atlas) (cloud - recommended)
- **Git** - [Download here](https://git-scm.com/)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yunji0387/express-auth-server.git
cd express-auth-server
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

Copy the example environment file:

```bash
cp .env.example .env
```

Edit the `.env` file with your configuration:

```bash
# Database Configuration
URI=mongodb://localhost:27017/express-auth
# OR for MongoDB Atlas:
# URI=mongodb+srv://username:password@cluster.mongodb.net/database-name

# Server Configuration
PORT=5005
NODE_ENV=development

# JWT Secret (generate a strong secret)
SECRET_ACCESS_TOKEN=your-super-secret-jwt-key-here

# Email Configuration (for password reset)
EMAIL_USER=your-email@gmail.com
NODEMAILER_PASS=your-app-password

# Google OAuth (optional)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

### 4. Start the Server

```bash
npm start
```

The server will start on [http://localhost:5005](http://localhost:5005)

### 5. Verify Installation

Run the test suite to ensure everything is working:

```bash
npm test
```

## 🔧 Development Mode

For development with auto-restart on file changes:

```bash
npm run dev
```

## 📊 Test Coverage

To run tests with coverage report:

```bash
npm run test:coverage
```

## 🔍 Verification

Test the server is running by visiting:
- Health check: `GET http://localhost:5005/`
- API endpoint: `POST http://localhost:5005/auth/register`

## ❌ Troubleshooting

Common issues and solutions:

### Node.js Version Error
```bash
# Check your Node.js version
node --version
# Should be >= 16.0.0
```

### MongoDB Connection Error
```bash
# Ensure MongoDB is running locally
mongod --version
# Or check your MongoDB Atlas connection string
```

### Port Already in Use
```bash
# Change PORT in .env file or kill the process
# Windows
netstat -ano | findstr :5005
taskkill /PID <PID> /F

# macOS/Linux
lsof -ti:5005 | xargs kill -9
```

---

**Next Steps**: [Environment Configuration](Environment-Configuration.md) | [API Documentation](API-Documentation.md)
