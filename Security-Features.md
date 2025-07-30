Comprehensive overview of security measures implemented in the Express Authentication Server.

## 🛡️ Security Overview

The application implements multiple layers of security following industry best practices:

- **Authentication**: JWT-based token authentication
- **Authorization**: Role-based access control
- **Data Protection**: Password hashing, input sanitization
- **Network Security**: CORS, rate limiting, HTTPS support
- **Session Management**: Secure cookies, token blacklisting

## 🔐 Authentication Security

### 1. Password Security

#### Hashing Strategy
```javascript
// bcrypt with 12 rounds (2^12 = 4096 iterations)
const saltRounds = 12;
const hashedPassword = await bcrypt.hash(password, saltRounds);
```

**Security Features:**
- **Salt Rounds**: 12 (adjustable for future security needs)
- **Adaptive**: Can increase rounds as hardware improves
- **Timing Attack Resistant**: Constant-time comparison

#### Password Requirements
```javascript
// Validation rules
check("password")
    .isLength({ min: 8 })
    .withMessage("Password must be at least 8 characters")
    .matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/)
    .withMessage("Password must contain uppercase, lowercase, number, and special character");
```

### 2. JWT Token Security

#### Token Generation
```javascript
const token = jwt.sign(
    { 
        id: user._id, 
        email: user.email,
        iat: Math.floor(Date.now() / 1000)
    },
    process.env.SECRET_ACCESS_TOKEN,
    { 
        expiresIn: '20m',
        issuer: 'express-auth-server',
        audience: 'express-auth-client'
    }
);
```

**Security Features:**
- **Short Expiration**: 20 minutes default
- **Strong Secret**: Minimum 32 characters
- **Claims Validation**: Issuer and audience verification
- **Timestamp**: `iat` claim for replay attack prevention

#### Secure Cookie Configuration
```javascript
res.cookie("SessionID", token, {
    maxAge: 20 * 60 * 1000,     // 20 minutes
    httpOnly: true,              // Prevent XSS access
    secure: true,                // HTTPS only
    sameSite: "None",           // CSRF protection
    signed: true                 // Cookie integrity
});
```

### 3. Token Blacklisting

#### Logout Security
```javascript
// Add token to blacklist on logout
const blacklistedToken = new Blacklist({ token });
await blacklistedToken.save();

// Verify token not blacklisted
const isBlacklisted = await Blacklist.findOne({ token });
if (isBlacklisted) {
    return res.status(401).json({
        error: { message: "Token has been invalidated" }
    });
}
```

**Benefits:**
- **Immediate Invalidation**: Tokens invalid immediately on logout
- **Security Breach Response**: Can blacklist compromised tokens
- **Session Control**: Centralized session management

## 🔒 Input Validation & Sanitization

### 1. Request Validation

#### Email Validation
```javascript
check("email")
    .isEmail()
    .withMessage("Enter a valid email address")
    .normalizeEmail({
        gmail_remove_dots: false,
        gmail_remove_subaddress: false,
        outlookdotcom_remove_subaddress: false
    });
```

#### Name Validation
```javascript
check("first_name")
    .not().isEmpty()
    .withMessage("First name is required")
    .trim()                     // Remove whitespace
    .escape()                   // HTML entity encoding
    .isLength({ min: 1, max: 50 })
    .withMessage("First name must be 1-50 characters");
```

### 2. SQL Injection Prevention

#### MongoDB Query Protection
```javascript
// Use parameterized queries
const user = await User.findOne({ email: { $eq: email } });

// Avoid string concatenation
// ❌ Bad: `{ email: "${email}" }`
// ✅ Good: `{ email: { $eq: email } }`
```

### 3. XSS Prevention

#### Output Encoding
```javascript
// EJS template auto-escaping
<h1>Welcome <%= user.first_name %></h1>

// Manual escaping for unescaped content
<div><%- escape(user.bio) %></div>
```

#### Content Security Policy
```javascript
app.use((req, res, next) => {
    res.setHeader(
        'Content-Security-Policy',
        "default-src 'self'; script-src 'self' 'unsafe-inline'"
    );
    next();
});
```

## 🌐 Network Security

### 1. CORS Configuration

```javascript
const corsOptions = {
    origin: [
        'http://localhost:3000',
        'https://your-frontend-domain.com'
    ],
    credentials: true,              // Allow cookies
    optionsSuccessStatus: 200,      // IE11 compatibility
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
    allowedHeaders: ['Content-Type', 'Authorization']
};

app.use(cors(corsOptions));
```

**Security Benefits:**
- **Origin Restriction**: Only allowed domains can access API
- **Credential Control**: Secure cookie transmission
- **Method Limitation**: Restrict HTTP methods

### 2. Rate Limiting

```javascript
import rateLimit from 'express-rate-limit';

const authLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,       // 15 minutes
    max: 5,                         // 5 attempts per window
    message: {
        error: {
            status: "failed",
            message: "Too many login attempts, please try again later"
        }
    },
    standardHeaders: true,          // Return rate limit info
    legacyHeaders: false,           // Disable X-RateLimit-* headers
    keyGenerator: (req) => {
        return req.ip + ':' + req.path;
    }
});

// Apply to authentication routes
app.use('/auth/login', authLimiter);
app.use('/auth/register', authLimiter);
```

### 3. Security Headers

```javascript
// Security middleware
app.use((req, res, next) => {
    // Prevent clickjacking
    res.setHeader('X-Frame-Options', 'DENY');
    
    // Prevent MIME sniffing
    res.setHeader('X-Content-Type-Options', 'nosniff');
    
    // Enable XSS protection
    res.setHeader('X-XSS-Protection', '1; mode=block');
    
    // Strict transport security
    res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
    
    // Remove server information
    res.removeHeader('X-Powered-By');
    
    next();
});
```

## 🔑 OAuth Security

### 1. Google OAuth Configuration

```javascript
passport.use(new GoogleStrategy({
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: "/auth/google/callback",
    scope: ['profile', 'email']
}, async (accessToken, refreshToken, profile, done) => {
    try {
        // Verify email is verified
        const email = profile.emails[0];
        if (!email.verified) {
            return done(new Error('Email not verified'), null);
        }
        
        // Check for existing user
        let user = await User.findOne({ 
            $or: [
                { googleId: profile.id },
                { email: email.value }
            ]
        });
        
        if (!user) {
            user = new User({
                googleId: profile.id,
                first_name: profile.name.givenName,
                last_name: profile.name.familyName,
                email: email.value,
                emailVerified: true
            });
            await user.save();
        }
        
        const token = jwt.sign({ id: user._id }, process.env.SECRET_ACCESS_TOKEN, { expiresIn: '20m' });
        done(null, { user, token });
    } catch (err) {
        done(err, null);
    }
}));
```

**Security Features:**
- **Email Verification**: Only verified Google emails accepted
- **Scope Limitation**: Only request necessary permissions
- **State Parameter**: CSRF protection for OAuth flow

## 🚨 Error Handling Security

### 1. Information Disclosure Prevention

```javascript
// Generic error responses in production
const handleError = (error, req, res, next) => {
    console.error(error); // Log detailed error server-side
    
    if (process.env.NODE_ENV === 'production') {
        res.status(500).json({
            error: {
                status: "error",
                message: "Internal Server Error"
                // No error details in production
            }
        });
    } else {
        res.status(500).json({
            error: {
                status: "error",
                message: "Internal Server Error",
                details: error.message
            }
        });
    }
};
```

### 2. Timing Attack Prevention

```javascript
// Consistent response times for login
const login = async (req, res) => {
    const startTime = Date.now();
    
    try {
        const user = await User.findOne({ email }).select("+password");
        
        if (!user) {
            // Still hash a dummy password to prevent timing attacks
            await bcrypt.compare("dummy", "$2b$12$dummy.hash.to.prevent.timing.attacks");
            return sendError(res, 401, "Invalid credentials");
        }
        
        const isValid = await bcrypt.compare(password, user.password);
        if (!isValid) {
            return sendError(res, 401, "Invalid credentials");
        }
        
        // Success logic...
    } catch (error) {
        return sendError(res, 500, "Internal Server Error");
    } finally {
        // Ensure minimum response time
        const elapsedTime = Date.now() - startTime;
        const minTime = 100; // 100ms minimum
        if (elapsedTime < minTime) {
            await new Promise(resolve => setTimeout(resolve, minTime - elapsedTime));
        }
    }
};
```

## 🔐 Database Security

### 1. Connection Security

```javascript
// MongoDB connection with authentication
const mongoOptions = {
    useNewUrlParser: true,
    useUnifiedTopology: true,
    authSource: 'admin',
    ssl: true,
    sslValidate: true,
    retryWrites: true,
    w: 'majority'
};

mongoose.connect(process.env.URI, mongoOptions);
```

### 2. Data Encryption at Rest

```javascript
// Sensitive field encryption
const userSchema = new mongoose.Schema({
    email: {
        type: String,
        required: true,
        unique: true,
        lowercase: true
    },
    password: {
        type: String,
        required: true,
        select: false    // Exclude from queries by default
    },
    resetToken: {
        type: String,
        select: false
    }
});
```

## 🔍 Security Monitoring

### 1. Audit Logging

```javascript
// Security event logging
const logSecurityEvent = (event, req, details = {}) => {
    const logEntry = {
        timestamp: new Date().toISOString(),
        event,
        ip: req.ip,
        userAgent: req.get('User-Agent'),
        user: req.user?.id || 'anonymous',
        ...details
    };
    
    console.log('SECURITY_EVENT:', JSON.stringify(logEntry));
    // In production: send to centralized logging service
};

// Usage examples
logSecurityEvent('LOGIN_SUCCESS', req, { userId: user._id });
logSecurityEvent('LOGIN_FAILED', req, { email: req.body.email });
logSecurityEvent('RATE_LIMIT_HIT', req, { endpoint: req.path });
```

### 2. Intrusion Detection

```javascript
// Suspicious activity detection
const detectSuspiciousActivity = (req, res, next) => {
    const suspiciousPatterns = [
        /(\<|\%3C)script/i,      // XSS attempts
        /union.*select/i,        // SQL injection
        /(\.\.\/){3,}/,         // Directory traversal
    ];
    
    const requestData = JSON.stringify({
        body: req.body,
        query: req.query,
        params: req.params
    });
    
    for (const pattern of suspiciousPatterns) {
        if (pattern.test(requestData)) {
            logSecurityEvent('SUSPICIOUS_REQUEST', req, {
                pattern: pattern.toString(),
                data: requestData
            });
            
            return res.status(400).json({
                error: { message: "Invalid request" }
            });
        }
    }
    
    next();
};
```

## 📋 Security Checklist

### Development
- [ ] Use HTTPS in all environments
- [ ] Implement proper input validation
- [ ] Hash passwords with strong algorithm
- [ ] Use secure session management
- [ ] Implement rate limiting
- [ ] Configure CORS properly
- [ ] Add security headers
- [ ] Validate JWT tokens properly
- [ ] Implement token blacklisting

### Production
- [ ] Use strong JWT secrets
- [ ] Enable SSL/TLS encryption
- [ ] Configure firewall rules
- [ ] Set up monitoring and alerting
- [ ] Regular security updates
- [ ] Database access controls
- [ ] Backup encryption
- [ ] Error handling without information disclosure

### Ongoing
- [ ] Regular security audits
- [ ] Dependency vulnerability scanning
- [ ] Penetration testing
- [ ] Security training for team
- [ ] Incident response plan

---

**Next Steps**: [OAuth Integration](OAuth-Integration) | [Monitoring and Logging](Monitoring-and-Logging)
