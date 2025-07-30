Complete guide for containerizing and deploying the Express Authentication Server using Docker.

## 🐳 Docker Overview

The project includes Docker support for:
- **Development**: Consistent development environment
- **Testing**: Isolated testing environment
- **Production**: Scalable production deployment

## 📁 Docker Files

### Dockerfile

```dockerfile
FROM node:16-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S expressauth -u 1001

# Change ownership
RUN chown -R expressauth:nodejs /app

# Switch to non-root user
USER expressauth

# Expose port
EXPOSE 5005

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:5005/health || exit 1

# Start application
CMD ["npm", "start"]
```

### .dockerignore

```dockerignore
node_modules
npm-debug.log
coverage
.nyc_output
.env
.env.*
.git
.gitignore
README.md
Dockerfile
.dockerignore
__tests__
*.test.js
jest.config.js
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "5005:5005"
    environment:
      - NODE_ENV=production
      - PORT=5005
    env_file:
      - .env
    depends_on:
      - mongo
      - redis
    restart: unless-stopped
    networks:
      - app-network

  mongo:
    image: mongo:5.0
    ports:
      - "27017:27017"
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=password
      - MONGO_INITDB_DATABASE=express_auth
    volumes:
      - mongo-data:/data/db
      - ./init-mongo.js:/docker-entrypoint-initdb.d/init-mongo.js:ro
    restart: unless-stopped
    networks:
      - app-network

  redis:
    image: redis:6-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data
    restart: unless-stopped
    networks:
      - app-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - app
    restart: unless-stopped
    networks:
      - app-network

volumes:
  mongo-data:
  redis-data:

networks:
  app-network:
    driver: bridge
```

### docker-compose.dev.yml

```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "5005:5005"
    environment:
      - NODE_ENV=development
      - PORT=5005
    env_file:
      - .env.development
    volumes:
      - .:/app
      - /app/node_modules
    depends_on:
      - mongo
    command: npm run dev
    networks:
      - app-network

  mongo:
    image: mongo:5.0
    ports:
      - "27017:27017"
    volumes:
      - mongo-dev-data:/data/db
    restart: unless-stopped
    networks:
      - app-network

volumes:
  mongo-dev-data:

networks:
  app-network:
    driver: bridge
```

## 🚀 Quick Start

### 1. Production Deployment

```bash
# Clone repository
git clone https://github.com/yunji0387/express-auth-server.git
cd express-auth-server

# Create environment file
cp .env.example .env
# Edit .env with your production values

# Build and start services
docker-compose up -d

# View logs
docker-compose logs -f app
```

### 2. Development Setup

```bash
# Start development environment
docker-compose -f docker-compose.dev.yml up -d

# Start with rebuild
docker-compose -f docker-compose.dev.yml up --build
```

### 3. Single Container

```bash
# Build image
docker build -t express-auth-server .

# Run container
docker run -d \
  --name express-auth \
  -p 5005:5005 \
  --env-file .env \
  express-auth-server
```

## 🔧 Docker Commands

### Image Management

```bash
# Build image
docker build -t express-auth-server .

# Build with custom tag
docker build -t express-auth-server:v1.0.0 .

# List images
docker images

# Remove image
docker rmi express-auth-server
```

### Container Management

```bash
# Run container in background
docker run -d --name express-auth -p 5005:5005 express-auth-server

# Run with environment variables
docker run -d --name express-auth -p 5005:5005 --env-file .env express-auth-server

# Stop container
docker stop express-auth

# Remove container
docker rm express-auth

# View logs
docker logs express-auth

# Follow logs
docker logs -f express-auth

# Execute commands in container
docker exec -it express-auth /bin/sh
```

### Docker Compose Commands

```bash
# Start services
docker-compose up -d

# Start with rebuild
docker-compose up --build

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# View service logs
docker-compose logs -f app

# Scale services
docker-compose up -d --scale app=3

# Check service status
docker-compose ps
```

## 🌍 Environment Configuration

### Production Environment (.env)

```bash
# Database (MongoDB Atlas recommended)
URI=mongodb+srv://username:password@cluster.mongodb.net/express_auth_prod

# Server
NODE_ENV=production
PORT=5005

# Security
SECRET_ACCESS_TOKEN=your-super-secure-production-jwt-secret

# Email
EMAIL_USER=your-production-email@domain.com
NODEMAILER_PASS=your-app-password

# OAuth
GOOGLE_CLIENT_ID=your-production-google-client-id
GOOGLE_CLIENT_SECRET=your-production-google-client-secret
```

### Development Environment (.env.development)

```bash
# Database (Local MongoDB in container)
URI=mongodb://mongo:27017/express_auth_dev

# Server
NODE_ENV=development
PORT=5005

# Security (development only)
SECRET_ACCESS_TOKEN=development-jwt-secret-key

# Email (development)
EMAIL_USER=your-dev-email@gmail.com
NODEMAILER_PASS=your-dev-app-password

# OAuth (development)
GOOGLE_CLIENT_ID=your-dev-google-client-id
GOOGLE_CLIENT_SECRET=your-dev-google-client-secret
```

## 🔒 Security Best Practices

### 1. Multi-stage Builds

```dockerfile
# Build stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production stage
FROM node:16-alpine AS production
WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S expressauth -u 1001

# Copy dependencies and app
COPY --from=builder /app/node_modules ./node_modules
COPY --chown=expressauth:nodejs . .

USER expressauth
EXPOSE 5005
CMD ["npm", "start"]
```

### 2. Security Scanning

```bash
# Scan image for vulnerabilities
docker scan express-auth-server

# Use Snyk for security scanning
npx snyk container test express-auth-server
```

### 3. Resource Limits

```yaml
version: '3.8'
services:
  app:
    build: .
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
    restart: unless-stopped
```

## 📊 Monitoring and Logging

### Health Checks

```dockerfile
# Application health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js || exit 1
```

```javascript
// healthcheck.js
const http = require('http');

const options = {
  hostname: 'localhost',
  port: process.env.PORT || 5005,
  path: '/health',
  method: 'GET',
  timeout: 2000
};

const req = http.request(options, (res) => {
  if (res.statusCode === 200) {
    process.exit(0);
  } else {
    process.exit(1);
  }
});

req.on('error', () => process.exit(1));
req.on('timeout', () => process.exit(1));
req.end();
```

### Logging Configuration

```yaml
version: '3.8'
services:
  app:
    build: .
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

## 🚀 Production Deployment

### 1. Cloud Deployment (AWS ECS)

```json
{
  "family": "express-auth-server",
  "taskRoleArn": "arn:aws:iam::ACCOUNT:role/ecsTaskRole",
  "executionRoleArn": "arn:aws:iam::ACCOUNT:role/ecsTaskExecutionRole",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "express-auth-server",
      "image": "your-registry/express-auth-server:latest",
      "portMappings": [
        {
          "containerPort": 5005,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "NODE_ENV",
          "value": "production"
        }
      ],
      "secrets": [
        {
          "name": "SECRET_ACCESS_TOKEN",
          "valueFrom": "arn:aws:secretsmanager:region:account:secret:name"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/express-auth-server",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

### 2. Container Registry

```bash
# Tag for registry
docker tag express-auth-server:latest your-registry.com/express-auth-server:latest

# Push to registry
docker push your-registry.com/express-auth-server:latest

# Pull and run
docker run -d --name express-auth -p 5005:5005 \
  your-registry.com/express-auth-server:latest
```

### 3. Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: express-auth-server
spec:
  replicas: 3
  selector:
    matchLabels:
      app: express-auth-server
  template:
    metadata:
      labels:
        app: express-auth-server
    spec:
      containers:
      - name: express-auth-server
        image: express-auth-server:latest
        ports:
        - containerPort: 5005
        env:
        - name: NODE_ENV
          value: "production"
        - name: PORT
          value: "5005"
        envFrom:
        - secretRef:
            name: express-auth-secrets
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: express-auth-service
spec:
  selector:
    app: express-auth-server
  ports:
  - protocol: TCP
    port: 80
    targetPort: 5005
  type: LoadBalancer
```

## 🔧 Troubleshooting

### Common Issues

#### 1. Container Won't Start

```bash
# Check logs
docker logs container-name

# Common issues:
# - Environment variables missing
# - Port conflicts
# - Database connection failures
```

#### 2. Database Connection Issues

```bash
# Test MongoDB connection
docker exec -it mongo-container mongo --eval "db.runCommand('ping')"

# Check network connectivity
docker exec -it app-container ping mongo
```

#### 3. Performance Issues

```bash
# Check resource usage
docker stats

# Monitor container metrics
docker exec -it container-name top
```

### Debugging Commands

```bash
# Enter container shell
docker exec -it express-auth /bin/sh

# Check environment variables
docker exec -it express-auth env

# Test application endpoints
docker exec -it express-auth curl http://localhost:5005/health
```

---

**Next Steps**: [Deployment Guide](Deployment-Guide.md) | [Monitoring and Logging](Monitoring-and-Logging.md)
