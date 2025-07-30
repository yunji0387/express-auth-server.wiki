This page provides detailed information about all environment variables used in the Express Authentication Server.

## 📁 Environment File Setup

Create a `.env` file in your project root directory. **Never commit this file to version control.**

```bash
# Copy the example file
cp .env.example .env
```

## 🔧 Required Environment Variables

### Database Configuration

```bash
# MongoDB Connection String
URI=mongodb://localhost:27017/express-auth

# For MongoDB Atlas (recommended for production)
URI=mongodb+srv://username:password@cluster.mongodb.net/database-name?retryWrites=true&w=majority
```

**Notes:**
- Replace `username`, `password`, `cluster`, and `database-name` with your actual values
- For local MongoDB, ensure the service is running
- For Atlas, ensure your IP is whitelisted

### Server Configuration

```bash
# Server Port
PORT=5005

# Node Environment
NODE_ENV=development
# Options: development, production, test
```

### JWT Configuration

```bash
# JWT Secret Key (CRITICAL - Keep this secure!)
SECRET_ACCESS_TOKEN=your-super-secret-jwt-key-minimum-32-characters-long

# Optional: JWT Expiration
JWT_EXPIRES_IN=20m
```

**🚨 Security Warning:** 
- Use a strong, random secret key (minimum 32 characters)
- Never share or commit this key
- Rotate this key regularly in production

### Email Configuration (Password Reset)

```bash
# Gmail SMTP Configuration
EMAIL_USER=your-email@gmail.com
NODEMAILER_PASS=your-app-specific-password

# Optional: Custom SMTP
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
```

**Setting up Gmail App Password:**
1. Enable 2-Factor Authentication on your Google account
2. Go to Google Account settings > Security > App passwords
3. Generate a new app password for "Mail"
4. Use this password in `NODEMAILER_PASS`

### Google OAuth Configuration (Optional)

```bash
# Google OAuth Credentials
GOOGLE_CLIENT_ID=your-google-client-id.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret

# OAuth Callback URL (for reference)
# http://localhost:5005/auth/google/callback
```

**Setting up Google OAuth:**
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URIs

## 🐳 Docker Environment

For Docker deployment, create a `.env.docker` file:

```bash
# Docker-specific overrides
URI=mongodb://mongo:27017/express-auth
PORT=5005
NODE_ENV=production
```

## 🌍 Environment-Specific Settings

### Development
```bash
NODE_ENV=development
PORT=5005
URI=mongodb://localhost:27017/express-auth-dev
```

### Testing
```bash
NODE_ENV=test
PORT=5006
URI=mongodb://localhost:27017/express-auth-test
```

### Production
```bash
NODE_ENV=production
PORT=80
URI=mongodb+srv://prod-user:password@cluster.mongodb.net/express-auth-prod
```

## ✅ Environment Validation

The application validates required environment variables on startup. Missing variables will cause the server to fail with descriptive error messages.

## 🔒 Security Best Practices

1. **Never commit `.env` files**
2. **Use strong, unique passwords**
3. **Rotate secrets regularly**
4. **Use different credentials per environment**
5. **Enable database authentication**
6. **Use HTTPS in production**

## 📝 Environment Variables Reference

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `URI` | ✅ | - | MongoDB connection string |
| `PORT` | ✅ | 5005 | Server port |
| `NODE_ENV` | ✅ | development | Environment mode |
| `SECRET_ACCESS_TOKEN` | ✅ | - | JWT secret key |
| `EMAIL_USER` | ⚠️ | - | Email for password reset |
| `NODEMAILER_PASS` | ⚠️ | - | Email password |
| `GOOGLE_CLIENT_ID` | ❌ | - | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | ❌ | - | Google OAuth secret |

⚠️ = Required for email features  
❌ = Optional

## 🔧 Environment File Example

```bash
# .env.example
# Database
URI=mongodb://localhost:27017/express-auth

# Server
PORT=5005
NODE_ENV=development

# JWT
SECRET_ACCESS_TOKEN=your-super-secret-jwt-key-minimum-32-characters-long

# Email (for password reset)
EMAIL_USER=your-email@gmail.com
NODEMAILER_PASS=your-app-password

# Google OAuth (optional)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

---

**Next Steps**: [Docker Setup](Docker-Setup.md) | [API Documentation](API-Documentation.md)
