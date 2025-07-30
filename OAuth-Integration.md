Complete guide for implementing and configuring OAuth authentication, specifically Google OAuth, in the Express Authentication Server.

## 🌐 OAuth Overview

OAuth 2.0 provides secure, token-based authorization allowing users to sign in with existing accounts from Google, GitHub, Facebook, and other providers without sharing passwords.

**Benefits:**
- **Security**: No password storage for third-party accounts
- **User Experience**: Faster registration/login process
- **Trust**: Users trust established providers
- **Reduced Liability**: Less sensitive data to protect

## 🔧 Google OAuth Setup

### 1. Google Cloud Console Configuration

#### Create OAuth Credentials

1. **Go to Google Cloud Console**
   - Visit [Google Cloud Console](https://console.cloud.google.com/)
   - Select or create a project

2. **Enable Google+ API**
   ```bash
   # APIs & Services > Library > Google+ API > Enable
   ```

3. **Create OAuth 2.0 Credentials**
   - Go to **APIs & Services > Credentials**
   - Click **Create Credentials > OAuth 2.0 Client IDs**
   - Configure the OAuth consent screen first if prompted

4. **Configure OAuth Consent Screen**
   ```yaml
   Application Type: Web Application
   Application Name: Express Auth Server
   User Support Email: your-email@domain.com
   Developer Contact Email: your-email@domain.com
   
   Scopes:
     - email
     - profile
     - openid
   
   Test Users: (for development)
     - your-test-email@gmail.com
   ```

5. **Set Authorized Redirect URIs**
   ```
   Development: http://localhost:5005/auth/google/callback
   Production: https://your-domain.com/auth/google/callback
   ```

### 2. Environment Configuration

```bash
# .env file
GOOGLE_CLIENT_ID=123456789-abcdefghijklmnop.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-abcdefghijklmnopqrstuvwxyz
```

**Security Notes:**
- **Never commit** OAuth secrets to version control
- Use different credentials for development/production
- Rotate secrets regularly

## 💻 Implementation

### 1. Passport Configuration

```javascript
// config/index.js
import passport from 'passport';
import { Strategy as GoogleStrategy } from 'passport-google-oauth20';
import User from '../models/User.js';
import jwt from 'jsonwebtoken';

passport.use(new GoogleStrategy({
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: "/auth/google/callback",
    scope: ['profile', 'email']
}, async (accessToken, refreshToken, profile, done) => {
    try {
        console.log('Google Profile:', profile);
        
        // Extract user data
        const googleId = profile.id;
        const email = profile.emails[0].value;
        const firstName = profile.name.givenName;
        const lastName = profile.name.familyName;
        const profilePicture = profile.photos[0].value;
        
        // Check if user already exists
        let user = await User.findOne({ 
            $or: [
                { googleId: googleId },
                { email: email }
            ]
        });
        
        if (user) {
            // Update existing user with Google data
            if (!user.googleId) {
                user.googleId = googleId;
                user.profilePicture = profilePicture;
                await user.save();
            }
        } else {
            // Create new user
            user = new User({
                googleId: googleId,
                first_name: firstName,
                last_name: lastName,
                email: email,
                profilePicture: profilePicture,
                emailVerified: true, // Google emails are pre-verified
                provider: 'google'
            });
            await user.save();
        }
        
        // Generate JWT token
        const token = jwt.sign(
            { 
                id: user._id,
                email: user.email,
                provider: 'google'
            }, 
            process.env.SECRET_ACCESS_TOKEN, 
            { expiresIn: '20m' }
        );
        
        return done(null, { user, token });
        
    } catch (error) {
        console.error('Google OAuth Error:', error);
        return done(error, null);
    }
}));

// Serialize user for session
passport.serializeUser((data, done) => {
    done(null, data);
});

// Deserialize user from session
passport.deserializeUser(async (data, done) => {
    try {
        const user = await User.findById(data.user._id);
        done(null, { user, token: data.token });
    } catch (error) {
        done(error, null);
    }
});
```

### 2. User Model Updates

```javascript
// models/User.js
const UserSchema = new mongoose.Schema({
    // Existing fields...
    first_name: {
        type: String,
        required: [true, "Please provide first name"],
        trim: true
    },
    last_name: {
        type: String,
        required: [true, "Please provide last name"],
        trim: true
    },
    email: {
        type: String,
        required: [true, "Please provide email"],
        unique: true,
        lowercase: true
    },
    password: {
        type: String,
        required: function() {
            // Password required only for non-OAuth users
            return !this.googleId && !this.githubId;
        },
        minlength: [8, "Password must be at least 8 characters"],
        select: false
    },
    
    // OAuth-specific fields
    googleId: {
        type: String,
        sparse: true, // Allow multiple null values
        unique: true
    },
    profilePicture: {
        type: String,
        default: null
    },
    emailVerified: {
        type: Boolean,
        default: false
    },
    provider: {
        type: String,
        enum: ['local', 'google', 'github'],
        default: 'local'
    },
    
    // OAuth tokens (optional - for API access)
    oauth: {
        google: {
            accessToken: String,
            refreshToken: String
        }
    }
}, {
    timestamps: true
});

// Don't hash password for OAuth users
UserSchema.pre("save", async function(next) {
    // Skip password hashing for OAuth users
    if (!this.password || !this.isModified("password")) {
        return next();
    }
    
    try {
        const salt = await bcrypt.genSalt(12);
        this.password = await bcrypt.hash(this.password, salt);
        next();
    } catch (error) {
        next(error);
    }
});
```

### 3. OAuth Routes

```javascript
// routes/auth.js
import express from "express";
import { passport } from '../config/index.js';
import { GoogleAuth } from "../controllers/auth.js";

const router = express.Router();

// Initiate Google OAuth
router.get("/google", GoogleAuth);

// Google OAuth callback
router.get("/google/callback",
    passport.authenticate('google', { 
        failureRedirect: '/',
        session: false  // We use JWT, not sessions
    }),
    (req, res) => {
        try {
            // Successful authentication
            const token = req.user.token;
            
            // Set secure cookie
            res.cookie("SessionID", token, {
                maxAge: 20 * 60 * 1000, // 20 minutes
                httpOnly: true,
                secure: process.env.NODE_ENV === 'production',
                sameSite: process.env.NODE_ENV === 'production' ? 'None' : 'Lax',
            });
            
            // Redirect to frontend
            const redirectUrl = process.env.CLIENT_URL || 'http://localhost:3000';
            res.redirect(`${redirectUrl}/dashboard`);
            
        } catch (error) {
            console.error('OAuth callback error:', error);
            res.redirect(`${process.env.CLIENT_URL || 'http://localhost:3000'}/login?error=oauth`);
        }
    }
);

export default router;
```

### 4. OAuth Controller

```javascript
// controllers/auth.js
export async function GoogleAuth(req, res, next) {
    try {
        // Use Passport middleware
        passport.authenticate('google', {
            scope: ['profile', 'email'],
            prompt: 'select_account' // Force account selection
        })(req, res, next);
        
    } catch (error) {
        console.error('Google Auth initiation error:', error);
        res.status(500).json({
            error: {
                status: "error",
                message: "OAuth initialization failed"
            }
        });
    }
}
```

## 🔐 Security Considerations

### 1. State Parameter (CSRF Protection)

```javascript
// Generate state parameter for CSRF protection
const generateState = () => {
    return crypto.randomBytes(32).toString('hex');
};

// Store state in session or JWT
router.get("/google", (req, res, next) => {
    const state = generateState();
    req.session.oauthState = state;
    
    passport.authenticate('google', {
        scope: ['profile', 'email'],
        state: state
    })(req, res, next);
});

// Verify state in callback
router.get("/google/callback", (req, res, next) => {
    const receivedState = req.query.state;
    const expectedState = req.session.oauthState;
    
    if (!receivedState || receivedState !== expectedState) {
        return res.status(400).json({
            error: { message: "Invalid state parameter" }
        });
    }
    
    // Clear state from session
    delete req.session.oauthState;
    
    // Continue with OAuth flow
    passport.authenticate('google')(req, res, next);
});
```

### 2. Email Verification

```javascript
// Verify email is confirmed by Google
const strategy = new GoogleStrategy(config, async (accessToken, refreshToken, profile, done) => {
    try {
        const email = profile.emails[0];
        
        // Ensure email is verified by Google
        if (!email.verified) {
            return done(new Error('Email not verified by Google'), null);
        }
        
        // Continue with user creation/login...
    } catch (error) {
        return done(error, null);
    }
});
```

### 3. Scope Limitations

```javascript
// Request minimal necessary scopes
passport.authenticate('google', {
    scope: [
        'profile',           // Basic profile info
        'email'             // Email address
        // Avoid requesting unnecessary permissions
    ]
});
```

## 🎯 Frontend Integration

### 1. OAuth Login Button

```javascript
// React component example
const GoogleLoginButton = () => {
    const handleGoogleLogin = () => {
        // Redirect to backend OAuth endpoint
        window.location.href = `${process.env.REACT_APP_API_URL}/auth/google`;
    };
    
    return (
        <button 
            onClick={handleGoogleLogin}
            className="google-login-btn"
        >
            <img src="/google-icon.svg" alt="Google" />
            Continue with Google
        </button>
    );
};
```

### 2. Handling OAuth Callback

```javascript
// Frontend route handler
const OAuthCallback = () => {
    useEffect(() => {
        const urlParams = new URLSearchParams(window.location.search);
        const error = urlParams.get('error');
        
        if (error) {
            // Handle OAuth error
            console.error('OAuth error:', error);
            // Redirect to login with error message
            navigate('/login?error=oauth-failed');
        } else {
            // OAuth success - user should be logged in via cookie
            // Redirect to dashboard
            navigate('/dashboard');
        }
    }, []);
    
    return <div>Processing login...</div>;
};
```

## 🔄 Account Linking

### 1. Link Existing Account

```javascript
// Link OAuth account to existing user
export async function LinkGoogleAccount(req, res) {
    try {
        const userId = req.user.id; // From JWT middleware
        const { googleId, email } = req.body;
        
        // Verify user owns the Google account
        if (req.user.email !== email) {
            return res.status(400).json({
                error: { message: "Email mismatch" }
            });
        }
        
        // Update user with Google ID
        await User.findByIdAndUpdate(userId, {
            googleId: googleId,
            emailVerified: true
        });
        
        res.json({
            status: "success",
            message: "Google account linked successfully"
        });
        
    } catch (error) {
        res.status(500).json({
            error: { message: "Failed to link account" }
        });
    }
}
```

### 2. Unlink OAuth Account

```javascript
export async function UnlinkGoogleAccount(req, res) {
    try {
        const userId = req.user.id;
        const user = await User.findById(userId);
        
        // Ensure user has password before unlinking
        if (!user.password) {
            return res.status(400).json({
                error: { 
                    message: "Set a password before unlinking Google account" 
                }
            });
        }
        
        // Remove Google ID
        await User.findByIdAndUpdate(userId, {
            $unset: { googleId: 1 },
            provider: 'local'
        });
        
        res.json({
            status: "success",
            message: "Google account unlinked successfully"
        });
        
    } catch (error) {
        res.status(500).json({
            error: { message: "Failed to unlink account" }
        });
    }
}
```

## 🧪 Testing OAuth Integration

### 1. Unit Tests

```javascript
// __tests__/oauth/google.test.js
import { jest } from '@jest/globals';

// Mock Passport
const mockAuthenticate = jest.fn();
jest.unstable_mockModule('passport', () => ({
    authenticate: mockAuthenticate,
    use: jest.fn(),
    serializeUser: jest.fn(),
    deserializeUser: jest.fn()
}));

describe('Google OAuth', () => {
    it('should initiate Google OAuth flow', async () => {
        const req = {};
        const res = {};
        const next = jest.fn();
        
        mockAuthenticate.mockImplementation(() => (req, res, next) => {
            // Simulate redirect to Google
            res.redirect = jest.fn();
            next();
        });
        
        await GoogleAuth(req, res, next);
        
        expect(mockAuthenticate).toHaveBeenCalledWith('google', {
            scope: ['profile', 'email']
        });
    });
});
```

### 2. Integration Tests

```javascript
// Test OAuth callback
it('should handle successful OAuth callback', async () => {
    const mockUser = {
        _id: 'user123',
        email: 'test@gmail.com',
        googleId: 'google123'
    };
    
    // Mock successful OAuth
    mockAuthenticate.mockImplementation(() => (req, res, next) => {
        req.user = { user: mockUser, token: 'jwt-token' };
        next();
    });
    
    const response = await request(app)
        .get('/auth/google/callback')
        .query({ code: 'oauth-code', state: 'csrf-state' });
        
    expect(response.status).toBe(302); // Redirect
    expect(response.headers['set-cookie']).toBeDefined();
});
```

## 🔍 Troubleshooting

### Common Issues

#### 1. "redirect_uri_mismatch" Error
```
Error: The redirect URI in the request doesn't match the one registered
```
**Solution:**
- Verify redirect URI in Google Cloud Console matches exactly
- Include protocol (http/https) and port for development
- Check for trailing slashes

#### 2. "access_denied" Error
```
User denied OAuth consent
```
**Solution:**
- Handle gracefully in callback
- Provide clear messaging to user
- Ensure OAuth consent screen is properly configured

#### 3. Token Verification Failed
```
Error: jwt malformed
```
**Solution:**
- Check JWT secret configuration
- Verify token generation in OAuth callback
- Ensure consistent token format

### Debug Mode

```javascript
// Enable OAuth debugging
process.env.DEBUG = 'passport:*';

// Log OAuth profile data
passport.use(new GoogleStrategy(config, (accessToken, refreshToken, profile, done) => {
    console.log('OAuth Profile:', JSON.stringify(profile, null, 2));
    console.log('Access Token:', accessToken);
    // ... rest of strategy
}));
```

---

**Next Steps**: [Email Configuration](Email-Configuration) | [Troubleshooting](Troubleshooting)
