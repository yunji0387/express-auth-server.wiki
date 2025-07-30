This document explains the architecture, design patterns, and code organization of the Express Authentication Server.

## 🏗️ Overall Architecture

The application follows a **layered architecture** pattern with clear separation of concerns:

```
┌─────────────────────────────────────────┐
│                Frontend                 │
│        (React/Next.js Client)          │
└─────────────────┬───────────────────────┘
                  │ HTTP/HTTPS
┌─────────────────▼───────────────────────┐
│              API Layer                  │
│         (Express Routes)               │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│           Middleware Layer              │
│    (Auth, Validation, Rate Limiting)   │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│           Business Logic                │
│           (Controllers)                │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│            Data Layer                   │
│       (Models, Database)               │
└─────────────────────────────────────────┘
```

## 📁 Directory Structure

```
express-auth-server/
├── config/                    # Configuration files
│   ├── index.js              # Main config (DB, Passport, Email)
│   └── __tests__/            # Config tests
├── controllers/              # Business logic
│   ├── auth.js               # Authentication controllers
│   └── __tests__/            # Controller tests
├── middleware/               # Express middleware
│   ├── validate.js           # Input validation
│   ├── verify.js             # JWT verification
│   └── __tests__/            # Middleware tests
├── models/                   # Data models
│   ├── User.js               # User schema/model
│   ├── Blacklist.js          # Token blacklist model
│   └── __tests__/            # Model tests
├── routes/                   # API route definitions
│   ├── auth.js               # Authentication routes
│   └── index.js              # Route aggregation
├── views/                    # Template files
│   └── reset-password.ejs    # Password reset page
├── public/                   # Static assets
│   └── assets/               # Images, CSS, JS
├── coverage/                 # Test coverage reports
└── server.js                 # Application entry point
```

## 🔄 Request Flow

### 1. Authentication Flow
```
Client Request
    ↓
CORS Middleware
    ↓
Rate Limiting
    ↓
Body Parsing
    ↓
Route Matching (/auth/*)
    ↓
Input Validation Middleware
    ↓
Authentication Controller
    ↓
Database Operations
    ↓
JWT Token Generation
    ↓
Response with Cookie
```

### 2. Protected Route Flow
```
Client Request with Cookie
    ↓
JWT Verification Middleware
    ↓
Token Blacklist Check
    ↓
User Authentication
    ↓
Protected Controller
    ↓
Database Operations
    ↓
Response
```

## 🧩 Core Components

### Server Entry Point (`server.js`)

```javascript
import express from "express";
import cors from "cors";
import cookieParser from "cookie-parser";
import mongoose from "mongoose";
import { PORT, URI } from "./config/index.js";
import App from "./routes/index.js";

const server = express();

// Middleware setup
server.use(cors(corsOptions));
server.use(cookieParser());
server.use(express.json());
server.use(express.urlencoded({ extended: false }));

// Routes
server.use("/", App);

// Database connection
mongoose.connect(URI)
    .then(() => console.log("MongoDB connected"))
    .catch(err => console.error(err));

server.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Configuration Layer (`config/index.js`)

**Responsibilities:**
- Environment variable management
- Database connection configuration
- Email transporter setup
- Passport OAuth strategies
- JWT configuration

```javascript
import * as dotenv from 'dotenv';
import nodemailer from 'nodemailer';
import passport from 'passport';
import { Strategy as GoogleStrategy } from 'passport-google-oauth20';

dotenv.config();

// Environment variables
const { URI, PORT, SECRET_ACCESS_TOKEN, EMAIL_USER, NODEMAILER_PASS } = process.env;

// Email transporter
const transporter = nodemailer.createTransporter({
    service: 'Gmail',
    auth: {
        user: EMAIL_USER,
        pass: NODEMAILER_PASS,
    },
});

// Passport strategies
passport.use(new GoogleStrategy({ /* config */ }, callback));
```

### Route Layer (`routes/`)

**Responsibilities:**
- HTTP method and path definition
- Middleware chain composition
- Request routing to controllers

```javascript
import express from "express";
import { Register, Login, Logout } from "../controllers/auth.js";
import Validate from "../middleware/validate.js";
import { VerifyToken } from "../middleware/verify.js";
import { check } from "express-validator";

const router = express.Router();

router.post("/register",
    check("email").isEmail().normalizeEmail(),
    check("password").isLength({ min: 8 }),
    Validate,
    Register
);

router.get("/user", VerifyToken, GetUser);
```

### Middleware Layer (`middleware/`)

#### Input Validation (`validate.js`)
```javascript
import { validationResult } from "express-validator";

const Validate = (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
        return res.status(422).json({
            error: {
                status: "failed",
                data: errors.array(),
                message: "Invalid input data"
            }
        });
    }
    next();
};
```

#### JWT Verification (`verify.js`)
```javascript
import jwt from "jsonwebtoken";
import Blacklist from "../models/Blacklist.js";

export const VerifyToken = async (req, res, next) => {
    const token = req.cookies.SessionID;
    
    if (!token) {
        return res.status(401).json({
            error: {
                status: "failed",
                message: "Access denied. No valid token provided."
            }
        });
    }

    // Check if token is blacklisted
    const blacklistedToken = await Blacklist.findOne({ token });
    if (blacklistedToken) {
        return res.status(401).json({
            error: {
                status: "failed",
                message: "Token has been invalidated."
            }
        });
    }

    try {
        const decoded = jwt.verify(token, process.env.SECRET_ACCESS_TOKEN);
        req.user = decoded;
        next();
    } catch (error) {
        return res.status(401).json({
            error: {
                status: "failed",
                message: "Invalid token."
            }
        });
    }
};
```

### Controller Layer (`controllers/auth.js`)

**Responsibilities:**
- Business logic implementation
- Database operations coordination
- Response formatting
- Error handling

```javascript
export async function Register(req, res) {
    const { first_name, last_name, email, password } = req.body;
    
    try {
        // Check if user exists
        const existingUser = await User.findOne({ email: { $eq: email } });
        if (existingUser) {
            return res.status(400).json({
                error: {
                    status: "failed",
                    message: "User already exists"
                }
            });
        }

        // Create new user
        const newUser = new User({
            first_name,
            last_name,
            email,
            password, // Will be hashed by pre-save middleware
        });

        await newUser.save();

        res.status(200).json({
            status: "success",
            data: [{ first_name, last_name, email }],
            message: "Account created successfully"
        });
    } catch (error) {
        res.status(500).json({
            error: {
                status: "error",
                message: "Internal Server Error"
            }
        });
    }
}
```

### Model Layer (`models/`)

#### User Model (`User.js`)
```javascript
import mongoose from "mongoose";
import bcrypt from "bcrypt";

const UserSchema = new mongoose.Schema({
    first_name: {
        type: String,
        required: [true, "Please provide first name"],
        trim: true,
        maxlength: [50, "First name cannot exceed 50 characters"]
    },
    last_name: {
        type: String,
        required: [true, "Please provide last name"],
        trim: true,
        maxlength: [50, "Last name cannot exceed 50 characters"]
    },
    email: {
        type: String,
        required: [true, "Please provide email"],
        unique: true,
        lowercase: true,
        trim: true
    },
    password: {
        type: String,
        required: function() {
            return !this.googleId; // Password required only if not OAuth user
        },
        minlength: [8, "Password must be at least 8 characters"],
        select: false // Don't include in queries by default
    },
    googleId: {
        type: String,
        sparse: true // Allow multiple null values
    }
}, {
    timestamps: true // Adds createdAt and updatedAt
});

// Hash password before saving
UserSchema.pre("save", async function(next) {
    if (!this.isModified("password")) return next();
    
    try {
        const salt = await bcrypt.genSalt(12);
        this.password = await bcrypt.hash(this.password, salt);
        next();
    } catch (error) {
        next(error);
    }
});

export default mongoose.model("User", UserSchema);
```

#### Blacklist Model (`Blacklist.js`)
```javascript
import mongoose from "mongoose";

const BlacklistSchema = new mongoose.Schema({
    token: {
        type: String,
        required: true,
        unique: true
    }
}, {
    timestamps: true
});

// Auto-delete expired tokens (optional optimization)
BlacklistSchema.index({ "createdAt": 1 }, { expireAfterSeconds: 1200 }); // 20 minutes

export default mongoose.model("Blacklist", BlacklistSchema);
```

## 🛡️ Security Architecture

### Authentication Strategy
1. **Registration**: Password hashing with bcrypt (12 rounds)
2. **Login**: JWT token generation with secure cookies
3. **Authorization**: Middleware-based token verification
4. **Logout**: Token blacklisting for security

### Security Layers
```
┌─────────────────────────────────────────┐
│            Rate Limiting                │  ← 100 req/15min
├─────────────────────────────────────────┤
│               CORS                      │  ← Origin validation
├─────────────────────────────────────────┤
│           Input Validation              │  ← express-validator
├─────────────────────────────────────────┤
│          JWT Verification               │  ← Token validation
├─────────────────────────────────────────┤
│          Token Blacklisting             │  ← Logout security
├─────────────────────────────────────────┤
│           Password Hashing              │  ← bcrypt (12 rounds)
└─────────────────────────────────────────┘
```

## 🔄 Design Patterns

### 1. Middleware Pattern
- **Usage**: Cross-cutting concerns (auth, validation, logging)
- **Benefits**: Reusability, separation of concerns, composability

### 2. Repository Pattern (Implicit)
- **Usage**: Mongoose models abstract database operations
- **Benefits**: Database abstraction, testability

### 3. Factory Pattern
- **Usage**: Email transporter, JWT token creation
- **Benefits**: Centralized configuration, easy testing

### 4. Strategy Pattern
- **Usage**: Passport authentication strategies
- **Benefits**: Multiple auth methods, extensibility

## 📊 Error Handling Strategy

### Centralized Error Format
```javascript
{
    "error": {
        "status": "failed" | "error",
        "code": 400,
        "data": [],
        "message": "Human-readable message",
        "details": "Technical details (dev only)"
    }
}
```

### Error Categories
- **Validation Errors** (422): Input validation failures
- **Authentication Errors** (401): Missing/invalid tokens
- **Authorization Errors** (403): Insufficient permissions
- **Business Logic Errors** (400): Domain-specific failures
- **Server Errors** (500): Unexpected failures

## 🧪 Testing Architecture

### Test Structure
```
__tests__/
├── unit/           # Individual function tests
├── integration/    # Route + controller tests
└── e2e/           # Full application tests
```

### Testing Patterns
- **Mocking**: Database operations, external services
- **Fixtures**: Test data management
- **Assertions**: Response validation, side effects
- **Coverage**: 87%+ code coverage requirement

---

**Next Steps**: [Testing Guide](Testing-Guide) | [Security Features](Security-Features)
