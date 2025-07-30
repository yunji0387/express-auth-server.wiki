Guide for contributing to the Express Authentication Server project, including Git workflow, coding standards, and collaboration practices.

## 🚀 Getting Started

### 1. Fork and Clone

```bash
# Fork the repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR_USERNAME/express-auth-server.git
cd express-auth-server

# Add upstream remote
git remote add upstream https://github.com/yunji0387/express-auth-server.git
```

### 2. Development Setup

```bash
# Install dependencies
npm install

# Copy environment file
cp .env.example .env
# Edit .env with your configuration

# Start development server
npm run dev

# Run tests
npm test
```

## 📂 Branch Strategy

### Main Branches

- **`main`**: Production-ready code
- **`develop`**: Integration branch for features
- **Feature branches**: `feature/feature-name`
- **Bug fixes**: `fix/bug-description`
- **Hotfixes**: `hotfix/critical-fix`

### Branch Naming Convention

```bash
# Features
feature/user-registration
feature/password-reset
feature/oauth-google

# Bug fixes
fix/jwt-expiration-issue
fix/cors-headers
fix/email-validation

# Hotfixes
hotfix/security-vulnerability
hotfix/production-crash

# Chores/Maintenance
chore/update-dependencies
chore/improve-documentation
```

## 🔄 Git Workflow

### 1. Starting New Work

```bash
# Switch to main branch
git checkout main

# Pull latest changes
git pull upstream main

# Create new feature branch
git checkout -b feature/new-feature

# Push branch to your fork
git push -u origin feature/new-feature
```

### 2. Making Changes

```bash
# Make your changes
# Add files
git add .

# Commit with descriptive message
git commit -m "feat: add user registration validation

- Add email format validation
- Add password strength requirements
- Add comprehensive error messages
- Update tests for new validation rules"
```

### 3. Keeping Branch Updated

```bash
# Fetch latest changes from upstream
git fetch upstream

# Rebase your branch on latest main
git rebase upstream/main

# Push updated branch (force push after rebase)
git push --force-with-lease origin feature/new-feature
```

### 4. Creating Pull Request

1. **Push your branch** to your fork
2. **Open Pull Request** on GitHub
3. **Fill out PR template** completely
4. **Link related issues**
5. **Request review** from maintainers

## 📝 Commit Message Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/) specification:

### Format
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style changes (formatting, etc.)
- **refactor**: Code refactoring
- **test**: Adding or updating tests
- **chore**: Maintenance tasks
- **ci**: CI/CD changes
- **perf**: Performance improvements
- **security**: Security fixes

### Examples

```bash
# New feature
git commit -m "feat(auth): add Google OAuth integration

- Implement Google OAuth strategy with Passport.js
- Add OAuth routes and callbacks
- Update user model to support OAuth providers
- Add environment configuration for Google credentials"

# Bug fix
git commit -m "fix(jwt): resolve token expiration validation

- Fix JWT token expiration check in middleware
- Update token blacklisting logic
- Add proper error messages for expired tokens"

# Documentation
git commit -m "docs: update API documentation

- Add OAuth endpoints documentation
- Update environment variables section
- Fix code examples formatting"

# Breaking change
git commit -m "feat!: update user authentication flow

BREAKING CHANGE: User registration now requires email verification
- Add email verification step to registration
- Update API responses for pending verification
- Migrate existing users to verified status"
```

## 🧪 Testing Requirements

### Before Submitting PR

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Ensure minimum coverage (85%)
# Check coverage/lcov-report/index.html

# Run linting
npm run lint

# Fix linting issues
npm run lint:fix
```

### Writing Tests

#### 1. Test Structure

```javascript
// __tests__/feature/new-feature.test.js
import { jest } from '@jest/globals';

describe('New Feature', () => {
    beforeEach(() => {
        // Setup for each test
    });
    
    afterEach(() => {
        // Cleanup after each test
    });
    
    describe('Happy Path', () => {
        it('should handle valid input correctly', async () => {
            // Test implementation
        });
    });
    
    describe('Error Cases', () => {
        it('should handle invalid input gracefully', async () => {
            // Test implementation
        });
    });
});
```

#### 2. Test Coverage Requirements

- **Statements**: 85%+
- **Branches**: 80%+
- **Functions**: 85%+
- **Lines**: 85%+

#### 3. Test Categories

```bash
# Unit tests - test individual functions
npm test -- --testPathPattern="unit"

# Integration tests - test route handlers
npm test -- --testPathPattern="integration"

# Specific feature tests
npm test -- --testPathPattern="auth"
```

## 📋 Code Review Process

### 1. Self Review Checklist

Before requesting review:

- [ ] **Tests**: All tests pass, new features have tests
- [ ] **Documentation**: Code is documented, README updated if needed
- [ ] **Code Quality**: Follows style guide, no linting errors
- [ ] **Security**: No hardcoded secrets, proper validation
- [ ] **Performance**: No obvious performance issues
- [ ] **Breaking Changes**: Documented and justified

### 2. Review Criteria

Reviewers will check:

- **Functionality**: Does it work as intended?
- **Code Quality**: Is it readable, maintainable?
- **Security**: Are there security implications?
- **Performance**: Any performance concerns?
- **Tests**: Adequate test coverage?
- **Documentation**: Is it documented properly?

### 3. Addressing Review Comments

```bash
# Make requested changes
git add .
git commit -m "refactor: address review comments

- Improve error handling in auth controller
- Add input validation for edge cases
- Update tests for new validation logic"

# Push updates
git push origin feature/branch-name
```

## 🏗️ Code Standards

### 1. JavaScript/ES6+ Style

```javascript
// ✅ Good
const getUserById = async (id) => {
    try {
        const user = await User.findById(id);
        if (!user) {
            throw new Error('User not found');
        }
        return user;
    } catch (error) {
        logger.error('Error fetching user:', error);
        throw error;
    }
};

// ❌ Bad
function getUserById(id, callback) {
    User.findById(id, function(err, user) {
        if (err) return callback(err);
        callback(null, user);
    });
}
```

### 2. Error Handling

```javascript
// ✅ Consistent error format
const sendError = (res, statusCode, message, details = null) => {
    const error = {
        status: statusCode < 500 ? "failed" : "error",
        message
    };
    
    if (details && process.env.NODE_ENV !== 'production') {
        error.details = details;
    }
    
    res.status(statusCode).json({ error });
};

// ✅ Usage
try {
    const user = await User.findById(id);
    if (!user) {
        return sendError(res, 404, "User not found");
    }
    // ... success logic
} catch (error) {
    return sendError(res, 500, "Internal server error", error.message);
}
```

### 3. Validation

```javascript
// ✅ Comprehensive validation
import { check, validationResult } from 'express-validator';

export const validateRegistration = [
    check('email')
        .isEmail()
        .withMessage('Valid email required')
        .normalizeEmail(),
    check('password')
        .isLength({ min: 8 })
        .withMessage('Password must be at least 8 characters')
        .matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/)
        .withMessage('Password must contain uppercase, lowercase, and number'),
    check('first_name')
        .trim()
        .escape()
        .isLength({ min: 1, max: 50 })
        .withMessage('First name required (1-50 characters)'),
    
    (req, res, next) => {
        const errors = validationResult(req);
        if (!errors.isEmpty()) {
            return sendError(res, 422, 'Validation failed', errors.array());
        }
        next();
    }
];
```

### 4. Documentation

```javascript
/**
 * Register a new user account
 * @route POST /auth/register
 * @access Public
 * @param {Object} req.body - User registration data
 * @param {string} req.body.email - User email address
 * @param {string} req.body.password - User password (min 8 chars)
 * @param {string} req.body.first_name - User first name
 * @param {string} req.body.last_name - User last name
 * @returns {Object} Success response with user data
 * @throws {400} User already exists
 * @throws {422} Validation errors
 * @throws {500} Server error
 */
export const Register = async (req, res) => {
    // Implementation...
};
```

## 🚀 Release Process

### 1. Version Numbering

We follow [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes (2.0.0)
- **MINOR**: New features, backwards compatible (1.1.0)
- **PATCH**: Bug fixes, backwards compatible (1.0.1)

### 2. Pre-release Checklist

- [ ] All tests passing
- [ ] Documentation updated
- [ ] CHANGELOG.md updated
- [ ] Version bumped in package.json
- [ ] Security audit passed

### 3. Release Steps

```bash
# Update version
npm version patch  # or minor/major

# Push tags
git push origin main --tags

# GitHub Actions will handle the rest
```

## 🛠️ Development Tools

### 1. Recommended VS Code Extensions

- **ES6 String HTML**: Syntax highlighting in template literals
- **Jest**: Jest test runner integration
- **Thunder Client**: API testing
- **GitLens**: Enhanced Git integration
- **Prettier**: Code formatting
- **ESLint**: Code linting

### 2. Local Development Scripts

```bash
# Development with auto-restart
npm run dev

# Debug mode
npm run debug

# Run tests in watch mode
npm run test:watch

# Run specific test file
npm test -- auth.test.js

# Generate test coverage
npm run test:coverage
```

### 3. Git Hooks (Husky)

```json
// package.json
{
  "husky": {
    "hooks": {
      "pre-commit": "npm run lint && npm test",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS"
    }
  }
}
```

## 🤝 Communication

### 1. Issue Reporting

Use GitHub issues with appropriate labels:

- **bug**: Something isn't working
- **enhancement**: New feature request
- **documentation**: Documentation improvements
- **good first issue**: Good for newcomers
- **help wanted**: Extra attention needed

### 2. Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix (non-breaking change)
- [ ] New feature (non-breaking change)
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Tests pass locally
- [ ] New tests added for new features
- [ ] Test coverage maintained/improved

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

## 📈 Performance Guidelines

### 1. Database Queries

```javascript
// ✅ Good - Use indexes and specific fields
const user = await User.findOne({ email }, 'first_name last_name email');

// ❌ Bad - Full collection scan
const users = await User.find({}).select('+password');
```

### 2. Async Operations

```javascript
// ✅ Good - Parallel execution
const [user, blacklistedToken] = await Promise.all([
    User.findById(userId),
    Blacklist.findOne({ token })
]);

// ❌ Bad - Sequential execution
const user = await User.findById(userId);
const blacklistedToken = await Blacklist.findOne({ token });
```

---

**Ready to contribute?** Start with a [good first issue](https://github.com/yunji0387/express-auth-server/labels/good%20first%20issue) or check the [project roadmap](https://github.com/yunji0387/express-auth-server/projects).
