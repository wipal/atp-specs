# NodeBEDev's Knowledge Base

## ATPost Architecture

### Project Structure
```
ATPost/
├── web/                 # React/TypeScript frontend
├── mobile/              # React Native mobile app
├── services/            # Node.js backend services (5 services)
├── database/            # PostgreSQL schemas and migrations
├── storage/             # AWS S3/MinIO storage service
├── automation-test/     # Jest/Cypress testing infrastructure
├── devops/              # Docker/K8s CI/CD and deployment
└── creds/               # HashiCorp Vault credentials
```

### Required Services
1. **Authentication Service** - User management and JWT tokens
2. **Core API Service** - Main business logic
3. **Notification Service** - Email, push, and SMS notifications
4. **Analytics Service** - Usage metrics and reporting
5. **Integration Service** - Third-party API integrations

## tRPC Framework Knowledge

### Core Concepts
- **Router**: Groups related procedures together
- **Procedure**: Individual API endpoint with input/output types
- **Middleware**: Cross-cutting concerns (auth, logging, validation)
- **Type Safety**: End-to-end TypeScript validation

### Best Practices
- Use strict TypeScript types throughout
- Implement proper error handling with tRPC error formatting
- Create reusable middleware for common functionality
- Use context for user authentication and request data
- Implement proper input validation and sanitization

## Node.js Development Patterns

### Project Structure
```
service-name/
├── src/
│   ├── server.ts         # tRPC server setup
│   ├── router/           # tRPC routers
│   ├── procedures/       # Individual procedures
│   ├── middleware/       # Custom middleware
│   ├── utils/            # Utility functions
│   └── types/            # TypeScript type definitions
├── prisma/
│   ├── schema.prisma     # Database schema
│   ├── migrations/       # Database migrations
│   └── seed.ts          # Database seeding
├── tests/               # Test files
├── docker/              # Docker configurations
└── docs/                # API documentation
```

### Package Dependencies
```json
{
  "dependencies": {
    "@trpc/server": "^10.0.0",
    "@trpc/client": "^10.0.0",
    "prisma": "^5.0.0",
    "@prisma/client": "^5.0.0",
    "jsonwebtoken": "^9.0.0",
    "bcryptjs": "^2.4.3",
    "zod": "^3.22.0",
    "redis": "^4.6.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "jest": "^29.0.0",
    "supertest": "^6.3.0",
    "eslint": "^8.0.0",
    "prettier": "^3.0.0"
  }
}
```

## Database Design Patterns

### Schema Design
- Use UUIDs for primary keys
- Implement soft deletes with `deleted_at` timestamps
- Add `created_at` and `updated_at` for all tables
- Use proper foreign key relationships
- Consider indexing for frequently queried columns

### Migration Strategy
- Name migrations descriptively
- Include rollback procedures
- Test migrations on staging environment
- Document breaking changes
- Use Prisma migration best practices

## Testing Strategies

### Unit Testing
- Test business logic in isolation
- Mock external dependencies
- Test error conditions and edge cases
- Maintain high code coverage
- Use descriptive test names

### Integration Testing
- Test API endpoints thoroughly
- Test database operations
- Test authentication and authorization
- Use test database with known state
- Clean up after each test

### End-to-End Testing
- Test complete user workflows
- Use real browser environments
- Test mobile responsiveness
- Include performance testing
- Test error scenarios

## Security Best Practices

### Authentication
- Use JWT with proper expiration
- Implement refresh token rotation
- Store passwords securely (bcrypt)
- Use secure cookie settings
- Implement rate limiting

### Authorization
- Role-based access control (RBAC)
- Principle of least privilege
- Resource-level permissions
- Audit logging for sensitive actions
- Regular security reviews

### Data Validation
- Use Zod schemas for input validation
- Sanitize all user inputs
- Validate file uploads
- Implement content security policies
- Use parameterized queries

## Performance Optimization

### Database Optimization
- Use appropriate indexes
- Implement connection pooling
- Optimize query performance
- Use read replicas for read-heavy workloads
- Monitor slow queries

### Caching Strategies
- Implement Redis caching
- Use appropriate cache invalidation
- Cache frequently accessed data
- Implement edge caching where appropriate
- Monitor cache hit rates

### API Performance
- Implement request compression
- Use appropriate HTTP methods
- Implement pagination for large datasets
- Use efficient serialization
- Monitor response times

## DevOps and Deployment

### Docker Configuration
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

### CI/CD Pipeline
- Automated testing on pull requests
- Code quality checks (ESLint, Prettier)
- Security vulnerability scanning
- Automated deployments to staging
- Manual promotion to production

### Monitoring and Logging
- Structured logging with Winston
- Application performance monitoring
- Error tracking with Sentry
- Health check endpoints
- Metrics collection and alerting

## Common Issues and Solutions

### tRPC Issues
- **Type Mismatches**: Ensure client and server types are synchronized
- **Middleware Order**: Place authentication middleware before authorization
- **Error Handling**: Use tRPC built-in error formatting
- **Context Access**: Use proper context typing

### Database Issues
- **Connection Limits**: Implement proper connection pooling
- **Migration Conflicts**: Resolve conflicts manually when needed
- **Performance Issues**: Analyze query plans and add indexes
- **Data Integrity**: Use transactions for multi-table operations

### Performance Issues
- **Memory Leaks**: Monitor memory usage and profile applications
- **Slow Queries**: Use EXPLAIN ANALYZE and optimize queries
- **High CPU Usage**: Profile CPU usage and optimize algorithms
- **Network Latency**: Implement caching and reduce round trips