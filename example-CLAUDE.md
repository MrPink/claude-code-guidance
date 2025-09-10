# Example CLAUDE.md - Security-Focused Project Configuration

This is an example CLAUDE.md file demonstrating security best practices and project-specific instructions for Claude Code.

## Project Context

This project is a [web application/API/library/etc.] that handles [describe data types and sensitivity level].

**Security Classification**: [Public/Internal/Confidential/Restricted]

## Security Guidelines

### Data Handling
- This project handles [sensitive customer data/financial information/PII/etc.]
- All data access must follow [GDPR/HIPAA/SOX/etc.] compliance requirements
- Never log sensitive information in plain text
- Use encryption for data at rest and in transit

### Code Security
- Follow OWASP secure coding practices
- All dependencies must be scanned for vulnerabilities
- Use parameterized queries to prevent SQL injection
- Implement proper input validation and sanitization

### Access Control
- Only modify files within the project directory
- Do not access system files outside the project scope
- Respect .gitignore and never suggest committing sensitive files
- Always ask before making network requests to external services

## Development Standards

### Code Style
- Follow the existing code style and conventions
- Use TypeScript for new JavaScript code
- Implement comprehensive error handling
- Write unit tests for all new functionality

### Testing Requirements
- Minimum 80% code coverage required
- Run security tests: `npm run test:security`
- Performance tests: `npm run test:performance`
- Integration tests: `npm run test:integration`

### Build and Deployment
- Use these commands for verification:
  - Lint: `npm run lint`
  - Type check: `npm run type-check`
  - Security audit: `npm audit`
  - Build: `npm run build`

## Environment Configuration

### Required Environment Variables
```bash
# Database (use local dev values)
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp_dev

# Authentication (never commit real keys)
JWT_SECRET=${JWT_SECRET}
API_KEY=${API_KEY}

# External Services
REDIS_URL=redis://localhost:6379
SMTP_HOST=smtp.example.com
```

### Development Setup
```bash
# Install dependencies
npm install

# Set up database
npm run db:migrate
npm run db:seed

# Start development server
npm run dev
```

## File Structure and Patterns

### Architecture
- Follow MVC pattern
- Controllers in `/src/controllers/`
- Models in `/src/models/`
- Views/Components in `/src/views/`
- Utilities in `/src/utils/`
- Tests in `/tests/`

### Naming Conventions
- Use camelCase for variables and functions
- Use PascalCase for classes and components
- Use kebab-case for file names
- Use UPPER_SNAKE_CASE for constants

## Security-Specific Instructions

### What NOT to do
- Never hardcode credentials or secrets
- Don't bypass authentication or authorization checks
- Avoid using `eval()` or similar dynamic code execution
- Don't disable security features (CORS, CSP, etc.)
- Never commit commented-out credentials

### What TO do
- Always validate and sanitize user input
- Use prepared statements for database queries
- Implement proper session management
- Add security headers to HTTP responses
- Log security events for monitoring

### Code Review Checklist
- [ ] No hardcoded secrets or credentials
- [ ] Input validation implemented
- [ ] Error handling doesn't leak sensitive info
- [ ] Authorization checks in place
- [ ] SQL injection prevention
- [ ] XSS prevention measures
- [ ] CSRF protection implemented

## Dependencies and Libraries

### Approved Libraries
- Authentication: `passport`, `jsonwebtoken`
- Database: `sequelize`, `mongoose`
- Validation: `joi`, `yup`
- Security: `helmet`, `express-rate-limit`
- Testing: `jest`, `supertest`

### Restricted Libraries
- Avoid `eval` or `vm` modules
- No unmaintained or deprecated packages
- Security-scan all new dependencies
- Get approval for new major dependencies

## Monitoring and Observability

### Logging
- Use structured logging (JSON format)
- Log levels: ERROR, WARN, INFO, DEBUG
- Never log sensitive data
- Include correlation IDs for request tracking

### Metrics
- Response times and error rates
- Database query performance
- Authentication success/failure rates
- Resource utilization

## Incident Response

### Security Issues
1. Immediately stop work if security vulnerability discovered
2. Document the issue without exposing details in commits
3. Follow responsible disclosure process
4. Contact security team at security@company.com

### Performance Issues
1. Identify bottlenecks using profiling tools
2. Check database query performance
3. Review memory usage and garbage collection
4. Load test critical paths

## Team Collaboration

### Git Workflow
- Create feature branches from `main`
- Use conventional commit messages
- Require code review for all changes
- Run CI/CD pipeline before merging

### Communication
- Document architectural decisions
- Update API documentation for changes
- Notify team of breaking changes
- Share security findings with team

## External Integrations

### APIs
- Use API keys from environment variables
- Implement proper rate limiting
- Add timeout and retry logic
- Validate all external responses

### Third-party Services
- Document all external dependencies
- Monitor service health and SLAs
- Implement circuit breaker patterns
- Have fallback strategies

## Compliance Requirements

### Data Privacy
- Implement data retention policies
- Support data deletion requests
- Encrypt PII in database
- Audit data access patterns

### Regulatory
- Follow [specific regulation] requirements
- Maintain compliance documentation
- Regular security assessments
- Incident reporting procedures

---

**Remember**: Security is everyone's responsibility. When in doubt, ask for guidance rather than assuming permissions or taking shortcuts.

**Emergency Contact**: security@company.com | +1-555-SEC-HELP