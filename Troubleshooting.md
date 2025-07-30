Common issues, error messages, and solutions for the Express Authentication Server.

## 🚨 Common Issues

### 🔌 Database Connection Issues

#### Issue: MongoDB Connection Failed
```
MongooseError: connect ECONNREFUSED 127.0.0.1:27017
```

**Causes & Solutions:**

1. **MongoDB not running locally**
   ```bash
   # Start MongoDB service
   # Windows
   net start MongoDB
   
   # macOS
   brew services start mongodb-community
   
   # Linux
   sudo systemctl start mongod
   ```

2. **Incorrect connection string**
   ```bash
   # Check .env file
   URI=mongodb://localhost:27017/express-auth
   # Not: URI=mongodb://localhost:27017
   ```

3. **MongoDB Atlas connection issues**
   ```bash
   # Verify connection string format
   URI=mongodb+srv://username:password@cluster.mongodb.net/database?retryWrites=true&w=majority
   
   # Common issues:
   # - Wrong username/password
   # - IP not whitelisted (add 0.0.0.0/0 for development)
   # - Database name missing
   ```

#### Issue: Authentication Failed
```
MongoServerError: Authentication failed
```

**Solutions:**
```bash
# For local MongoDB with auth enabled
URI=mongodb://admin:password@localhost:27017/express-auth?authSource=admin

# For MongoDB Atlas
# - Verify username/password in Atlas dashboard
# - Check database user permissions
```

### 🔐 Authentication Issues

#### Issue: JWT Token Invalid
```
JsonWebTokenError: invalid token
```

**Causes & Solutions:**

1. **Missing or wrong JWT secret**
   ```bash
   # .env file
   SECRET_ACCESS_TOKEN=your-super-secret-jwt-key-minimum-32-characters
   ```

2. **Token malformed**
   ```javascript
   // Check cookie parsing
   console.log('Cookies:', req.cookies);
   console.log('SessionID:', req.cookies.SessionID);
   ```

3. **Token expired**
   ```javascript
   // Extend token expiration for testing
   const token = jwt.sign(payload, secret, { expiresIn: '1h' });
   ```

#### Issue: CORS Errors
```
Access to fetch blocked by CORS policy
```

**Solutions:**
```javascript
// Update CORS configuration
const corsOptions = {
    origin: [
        'http://localhost:3000',        // Add your frontend URL
        'https://your-frontend.vercel.app'
    ],
    credentials: true
};
```

#### Issue: Cookie Not Set
```
Set-Cookie header not working
```

**Solutions:**
```javascript
// Development (HTTP)
res.cookie("SessionID", token, {
    maxAge: 20 * 60 * 1000,
    httpOnly: true,
    secure: false,          // Set to false for HTTP
    sameSite: "Lax"        // Use Lax for development
});

// Production (HTTPS)
res.cookie("SessionID", token, {
    maxAge: 20 * 60 * 1000,
    httpOnly: true,
    secure: true,           // HTTPS only
    sameSite: "None"       // Cross-site cookies
});
```

### 📧 Email Issues

#### Issue: Email Not Sending
```
Error: Invalid login: 535-5.7.8 Username and Password not accepted
```

**Solutions:**

1. **Gmail App Password**
   ```bash
   # Enable 2FA and create app password
   # Use app password, not your regular password
   NODEMAILER_PASS=your-16-digit-app-password
   ```

2. **Gmail settings**
   - Enable 2-Factor Authentication
   - Generate App Password for "Mail"
   - Use app password in environment variables

3. **Alternative SMTP providers**
   ```javascript
   // Use SendGrid, Mailgun, or other providers
   const transporter = nodemailer.createTransporter({
       host: 'smtp.sendgrid.net',
       port: 587,
       auth: {
           user: 'apikey',
           pass: process.env.SENDGRID_API_KEY
       }
   });
   ```

### 🌐 OAuth Issues

#### Issue: Google OAuth Redirect URI Mismatch
```
Error: redirect_uri_mismatch
```

**Solutions:**
1. **Check Google Cloud Console**
   - Authorized redirect URIs must match exactly
   - Include protocol and port: `http://localhost:5005/auth/google/callback`

2. **Environment-specific URIs**
   ```javascript
   // Development
   callbackURL: "http://localhost:5005/auth/google/callback"
   
   // Production
   callbackURL: "https://your-domain.com/auth/google/callback"
   ```

#### Issue: OAuth Access Denied
```
Error: access_denied
```

**Solutions:**
- User cancelled OAuth flow (normal behavior)
- Handle gracefully in callback route
- Provide retry option to user

### 🧪 Testing Issues

#### Issue: Jest ES Modules Error
```
SyntaxError: Cannot use import statement outside a module
```

**Solutions:**
```json
// package.json
{
  "type": "module",
  "scripts": {
    "test": "node --experimental-vm-modules ./node_modules/jest/bin/jest.js"
  }
}
```

#### Issue: Mock Import Problems
```
Error: Cannot mock module that was already imported
```

**Solutions:**
```javascript
// Mock BEFORE importing
jest.unstable_mockModule('../models/User.js', () => ({
  default: MockUser
}));

// Then import
let User;
beforeAll(async () => {
  User = (await import('../models/User.js')).default;
});
```

#### Issue: Database Tests Interfering
```
MongoServerError: E11000 duplicate key error
```

**Solutions:**
```javascript
// Clean database before each test
beforeEach(async () => {
  await User.deleteMany({});
  await Blacklist.deleteMany({});
});

// Use test database
const testUri = 'mongodb://localhost:27017/express-auth-test';
```

### 🐳 Docker Issues

#### Issue: Container Won't Start
```
Error: Cannot find module '/app/server.js'
```

**Solutions:**
```dockerfile
# Check file copying in Dockerfile
COPY . .

# Verify working directory
WORKDIR /app

# Check file permissions
RUN chown -R node:node /app
```

#### Issue: Docker Network Problems
```
Error: getaddrinfo ENOTFOUND mongo
```

**Solutions:**
```yaml
# docker-compose.yml
services:
  app:
    depends_on:
      - mongo
    environment:
      - URI=mongodb://mongo:27017/express-auth  # Use service name
```

### ⚡ Performance Issues

#### Issue: Slow Response Times
```
Request timeout after 30 seconds
```

**Solutions:**

1. **Database indexing**
   ```javascript
   // Add indexes to frequently queried fields
   userSchema.index({ email: 1 });
   userSchema.index({ googleId: 1 });
   ```

2. **Connection pooling**
   ```javascript
   mongoose.connect(uri, {
     maxPoolSize: 10,
     serverSelectionTimeoutMS: 5000,
     socketTimeoutMS: 45000
   });
   ```

3. **Rate limiting tuning**
   ```javascript
   const limiter = rateLimit({
     windowMs: 15 * 60 * 1000,
     max: 100, // Increase if needed
     standardHeaders: true
   });
   ```

## 🔍 Debugging Techniques

### 1. Environment Debugging

```javascript
// Add to server.js for debugging
console.log('Environment Variables:');
console.log('NODE_ENV:', process.env.NODE_ENV);
console.log('PORT:', process.env.PORT);
console.log('URI:', process.env.URI ? 'Set' : 'Not Set');
console.log('SECRET_ACCESS_TOKEN:', process.env.SECRET_ACCESS_TOKEN ? 'Set' : 'Not Set');
```

### 2. Request/Response Debugging

```javascript
// Middleware for debugging
const debugMiddleware = (req, res, next) => {
    console.log(`${new Date().toISOString()} - ${req.method} ${req.path}`);
    console.log('Headers:', req.headers);
    console.log('Body:', req.body);
    console.log('Cookies:', req.cookies);
    
    const originalSend = res.send;
    res.send = function(data) {
        console.log('Response:', data);
        originalSend.call(this, data);
    };
    
    next();
};

// Use only in development
if (process.env.NODE_ENV === 'development') {
    app.use(debugMiddleware);
}
```

### 3. Database Debugging

```javascript
// Enable Mongoose debugging
mongoose.set('debug', true);

// Manual connection test
const testConnection = async () => {
    try {
        await mongoose.connect(process.env.URI);
        console.log('✅ Database connected successfully');
        
        const collections = await mongoose.connection.db.listCollections().toArray();
        console.log('Available collections:', collections.map(c => c.name));
        
    } catch (error) {
        console.error('❌ Database connection failed:', error);
    }
};
```

### 4. JWT Debugging

```javascript
// JWT debugging utility
const debugJWT = (token) => {
    try {
        const decoded = jwt.decode(token, { complete: true });
        console.log('JWT Header:', decoded.header);
        console.log('JWT Payload:', decoded.payload);
        console.log('JWT Signature:', decoded.signature);
        
        const verified = jwt.verify(token, process.env.SECRET_ACCESS_TOKEN);
        console.log('JWT Verified:', verified);
        
    } catch (error) {
        console.error('JWT Error:', error.message);
    }
};
```

## 📋 Error Code Reference

### HTTP Status Codes

| Code | Meaning | Common Causes |
|------|---------|---------------|
| 400 | Bad Request | Invalid input data, missing required fields |
| 401 | Unauthorized | Invalid/missing JWT token, wrong credentials |
| 403 | Forbidden | Valid token but insufficient permissions |
| 404 | Not Found | Route doesn't exist, user not found |
| 422 | Unprocessable Entity | Validation errors, invalid email format |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Database errors, unhandled exceptions |

### Application-Specific Error Codes

```javascript
// Custom error codes for easier debugging
const ERROR_CODES = {
    // Authentication
    AUTH_001: 'Invalid credentials',
    AUTH_002: 'Token expired',
    AUTH_003: 'Token blacklisted',
    AUTH_004: 'Missing authorization header',
    
    // Registration
    REG_001: 'User already exists',
    REG_002: 'Invalid email format',
    REG_003: 'Password too weak',
    
    // OAuth
    OAUTH_001: 'OAuth provider error',
    OAUTH_002: 'Email not verified',
    OAUTH_003: 'OAuth state mismatch',
    
    // Database
    DB_001: 'Connection failed',
    DB_002: 'Query timeout',
    DB_003: 'Validation error'
};
```

## 🛠️ Diagnostic Commands

### System Health Check

```bash
# Check Node.js version
node --version

# Check npm version
npm --version

# Check MongoDB status
# Windows
sc query MongoDB

# macOS
brew services list | grep mongo

# Linux
sudo systemctl status mongod

# Test database connection
mongo --eval "db.runCommand('ping')"
```

### Application Health Check

```bash
# Test server is running
curl http://localhost:5005/health

# Test registration endpoint
curl -X POST http://localhost:5005/auth/register \
  -H "Content-Type: application/json" \
  -d '{"first_name":"Test","last_name":"User","email":"test@example.com","password":"password123"}'

# Test login endpoint
curl -X POST http://localhost:5005/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```

### Network Diagnostics

```bash
# Check port availability
netstat -an | grep 5005

# Test DNS resolution
nslookup your-mongodb-host.com

# Test connectivity
telnet your-mongodb-host.com 27017
```

## 📞 Getting Help

### Before Asking for Help

1. **Check logs carefully** - Most issues have clear error messages
2. **Verify environment variables** - Many issues are configuration-related
3. **Test with minimal setup** - Isolate the problem
4. **Check recent changes** - What was the last thing that worked?

### Information to Include

When reporting issues, include:

- **Error message** (complete stack trace)
- **Environment** (OS, Node.js version, npm version)
- **Configuration** (relevant .env variables, without secrets)
- **Steps to reproduce**
- **Expected vs actual behavior**

### Support Channels

- **GitHub Issues**: [Create an issue](https://github.com/yunji0387/express-auth-server/issues)
- **Documentation**: Check this wiki for common solutions
- **Stack Overflow**: Tag with `express`, `nodejs`, `jwt`, `mongodb`

---

**Need more help?** Check other wiki pages:
- [Installation Guide](Installation-Guide) for setup issues
- [Environment Configuration](Environment-Configuration) for config problems
- [Testing Guide](Testing-Guide) for test-related issues
