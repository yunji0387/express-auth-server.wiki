Comprehensive guide for running, writing, and maintaining tests in the Express Authentication Server project.

## 🧪 Testing Overview

The project uses **Jest** as the primary testing framework with the following testing strategies:

- **Unit Tests**: Individual functions and methods
- **Integration Tests**: Route handlers and middleware
- **Mock Testing**: Database operations and external services
- **Coverage Testing**: Code coverage analysis

## 📊 Current Test Coverage

```
---------------|---------|----------|---------|---------|-------------------
File           | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
---------------|---------|----------|---------|---------|-------------------
All files      |   87.58 |    84.21 |   72.72 |   89.11 |                  
 config        |   94.73 |      100 |     100 |   94.73 |                  
 controllers   |   98.75 |      100 |      90 |   98.71 |                  
 middleware    |     100 |      100 |     100 |     100 |                  
 models        |   26.08 |        0 |       0 |      30 |                  
---------------|---------|----------|---------|---------|-------------------
```

**Target**: Maintain 85%+ overall coverage

## 🚀 Running Tests

### Basic Test Commands

```bash
# Run all tests
npm test

# Run tests with coverage report
npm run test:coverage

# Run tests in watch mode
npm test -- --watch

# Run specific test file
npm test -- controllers/__tests__/auth/register.test.js

# Run tests with verbose output
npm test -- --verbose
```

### Advanced Test Commands

```bash
# Run tests matching a pattern
npm test -- --testNamePattern="Register"

# Run tests for specific files
npm test -- --testPathPattern="auth"

# Update snapshots (if any)
npm test -- --updateSnapshot

# Run tests with debugging
npm test -- --detectOpenHandles

# Silent mode (minimal output)
npm test -- --silent
```

## 📁 Test Structure

### Test Directory Organization

```
__tests__/
├── config/
│   └── index.test.js
├── controllers/
│   └── auth/
│       ├── register.test.js
│       ├── login.test.js
│       ├── logout.test.js
│       ├── get-user.test.js
│       ├── verify.test.js
│       └── reset-password.test.js
├── middleware/
│   ├── validate.test.js
│   └── verify.test.js
└── models/
    ├── User.test.js
    └── Blacklist.test.js
```

### Test File Naming Convention

- **Unit tests**: `[filename].test.js`
- **Integration tests**: `[feature].integration.test.js`
- **End-to-end tests**: `[workflow].e2e.test.js`

## ✍️ Writing Tests

### Basic Test Structure

```javascript
import { jest } from '@jest/globals';

// Mock dependencies
const mockFindOne = jest.fn();
const mockSave = jest.fn();

// Mock modules before importing
jest.unstable_mockModule('../../models/User.js', () => ({
  default: class {
    constructor(data) {
      Object.assign(this, data);
      this.save = mockSave;
    }
    static findOne = mockFindOne;
  }
}));

// Import after mocking
let Register;
beforeAll(async () => {
  const auth = await import('../auth.js');
  Register = auth.Register;
});

describe('Register Controller', () => {
  let req, res;

  beforeEach(() => {
    // Setup request/response mocks
    req = {
      body: {
        first_name: 'John',
        last_name: 'Doe',
        email: 'john@example.com',
        password: 'password123'
      }
    };
    
    res = {
      status: jest.fn().mockReturnThis(),
      json: jest.fn(),
      end: jest.fn()
    };

    // Reset mocks
    mockFindOne.mockReset();
    mockSave.mockReset();
  });

  it('should successfully register a new user', async () => {
    // Arrange
    mockFindOne.mockResolvedValue(null);
    mockSave.mockResolvedValue({});

    // Act
    await Register(req, res);

    // Assert
    expect(mockFindOne).toHaveBeenCalledWith({ 
      email: { $eq: 'john@example.com' } 
    });
    expect(mockSave).toHaveBeenCalled();
    expect(res.status).toHaveBeenCalledWith(200);
    expect(res.json).toHaveBeenCalledWith({
      status: 'success',
      data: [{
        first_name: 'John',
        last_name: 'Doe',
        email: 'john@example.com'
      }],
      message: 'Thank you for registering with us. Your account has been successfully created.'
    });
  });
});
```

### Mocking Strategies

#### 1. Database Models

```javascript
// Mock User model
jest.unstable_mockModule('../../models/User.js', () => ({
  default: class MockUser {
    constructor(data) {
      Object.assign(this, data);
      this.save = jest.fn().mockResolvedValue(this);
    }
    
    static findOne = jest.fn();
    static findById = jest.fn();
    static findByIdAndUpdate = jest.fn();
    static deleteOne = jest.fn();
  }
}));
```

#### 2. External Services

```javascript
// Mock nodemailer
jest.unstable_mockModule('nodemailer', () => ({
  createTransporter: jest.fn(() => ({
    sendMail: jest.fn().mockResolvedValue({ messageId: 'test-id' })
  }))
}));
```

#### 3. JWT Operations

```javascript
// Mock jsonwebtoken
jest.unstable_mockModule('jsonwebtoken', () => ({
  sign: jest.fn(() => 'mock-jwt-token'),
  verify: jest.fn(() => ({ id: 'user-id', email: 'test@example.com' }))
}));
```

### Test Categories

#### 1. Controller Tests

```javascript
describe('Auth Controller', () => {
  describe('Register', () => {
    it('should register new user successfully', async () => {
      // Test successful registration
    });

    it('should return error if user already exists', async () => {
      // Test duplicate user
    });

    it('should handle database errors', async () => {
      // Test error handling
    });
  });

  describe('Login', () => {
    it('should login with valid credentials', async () => {
      // Test successful login
    });

    it('should reject invalid credentials', async () => {
      // Test authentication failure
    });
  });
});
```

#### 2. Middleware Tests

```javascript
describe('Validate Middleware', () => {
  it('should pass validation with valid data', () => {
    const req = { body: { email: 'test@example.com' } };
    const res = {};
    const next = jest.fn();

    Validate(req, res, next);

    expect(next).toHaveBeenCalled();
  });

  it('should return 422 with validation errors', () => {
    // Mock validation errors
    validationResult.mockReturnValue({
      isEmpty: () => false,
      array: () => [{ msg: 'Invalid email', param: 'email' }]
    });

    const req = { body: { email: 'invalid-email' } };
    const res = {
      status: jest.fn().mockReturnThis(),
      json: jest.fn()
    };
    const next = jest.fn();

    Validate(req, res, next);

    expect(res.status).toHaveBeenCalledWith(422);
    expect(next).not.toHaveBeenCalled();
  });
});
```

#### 3. Model Tests

```javascript
describe('User Model', () => {
  beforeEach(async () => {
    await User.deleteMany({}); // Clean database
  });

  it('should create user with valid data', async () => {
    const userData = {
      first_name: 'John',
      last_name: 'Doe',
      email: 'john@example.com',
      password: 'password123'
    };

    const user = new User(userData);
    const savedUser = await user.save();

    expect(savedUser.email).toBe(userData.email);
    expect(savedUser.password).not.toBe(userData.password); // Should be hashed
  });

  it('should require email field', async () => {
    const user = new User({
      first_name: 'John',
      last_name: 'Doe',
      password: 'password123'
    });

    await expect(user.save()).rejects.toThrow('email');
  });
});
```

## 🔧 Test Configuration

### Jest Configuration (`package.json`)

```json
{
  "scripts": {
    "test": "node --experimental-vm-modules ./node_modules/jest/bin/jest.js",
    "test:coverage": "node --experimental-vm-modules ./node_modules/jest/bin/jest.js --coverage"
  },
  "jest": {
    "testEnvironment": "node",
    "extensionsToTreatAsEsm": [".js"],
    "globals": {
      "__dirname": true
    },
    "transform": {},
    "coverageDirectory": "coverage",
    "collectCoverageFrom": [
      "**/*.js",
      "!**/node_modules/**",
      "!**/coverage/**",
      "!**/__tests__/**"
    ],
    "coverageThreshold": {
      "global": {
        "branches": 80,
        "functions": 80,
        "lines": 85,
        "statements": 85
      }
    }
  }
}
```

## 🐛 Debugging Tests

### Common Issues and Solutions

#### 1. ES Modules Import Issues

```javascript
// ❌ Wrong
import User from '../models/User.js';

// ✅ Correct - Mock first, then import
jest.unstable_mockModule('../models/User.js', () => ({
  default: MockUser
}));

let User;
beforeAll(async () => {
  User = (await import('../models/User.js')).default;
});
```

#### 2. Async/Await Issues

```javascript
// ❌ Wrong
it('should test async function', () => {
  asyncFunction().then(result => {
    expect(result).toBe('expected');
  });
});

// ✅ Correct
it('should test async function', async () => {
  const result = await asyncFunction();
  expect(result).toBe('expected');
});
```

#### 3. Mock Reset Issues

```javascript
beforeEach(() => {
  // Reset all mocks before each test
  jest.clearAllMocks();
  
  // Or reset specific mocks
  mockFindOne.mockReset();
  mockSave.mockReset();
});
```

### Test Debugging Commands

```bash
# Run with debugging output
npm test -- --verbose --no-cache

# Run single test file with logs
npm test -- --testPathPattern="register.test.js" --verbose

# Debug hanging tests
npm test -- --detectOpenHandles --forceExit
```

## 📈 Test Coverage Analysis

### Viewing Coverage Reports

```bash
# Generate coverage report
npm run test:coverage

# Open coverage report in browser
open coverage/lcov-report/index.html
```

### Coverage Metrics

- **Statements**: Lines of code executed
- **Branches**: Conditional paths taken
- **Functions**: Functions called
- **Lines**: Physical lines covered

### Improving Coverage

```javascript
// Add tests for edge cases
it('should handle network timeout', async () => {
  mockSave.mockRejectedValue(new Error('Network timeout'));
  
  await Register(req, res);
  
  expect(res.status).toHaveBeenCalledWith(500);
});

// Test error conditions
it('should handle invalid input', async () => {
  req.body.email = 'invalid-email';
  
  await Register(req, res);
  
  expect(res.status).toHaveBeenCalledWith(422);
});
```

## 🚀 Continuous Integration

### GitHub Actions Test Workflow

```yaml
name: Run Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '16'
      - run: npm install
      - run: npm test
      - run: npm run test:coverage
```

## 📋 Testing Checklist

### Before Writing Tests
- [ ] Understand the function/feature requirements
- [ ] Identify dependencies to mock
- [ ] Plan test cases (happy path, edge cases, errors)

### Writing Tests
- [ ] Use descriptive test names
- [ ] Follow AAA pattern (Arrange, Act, Assert)
- [ ] Mock external dependencies
- [ ] Test both success and failure scenarios
- [ ] Include edge cases

### After Writing Tests
- [ ] Verify tests pass
- [ ] Check coverage impact
- [ ] Review test readability
- [ ] Ensure tests are independent

---

**Next Steps**: [Security Features](Security-Features) | [Development Workflow](Development-Workflow)
