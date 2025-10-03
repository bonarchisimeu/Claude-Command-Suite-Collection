---
description: Generate comprehensive README with project setup and usage instructions
---

# README Generate Command

Generate comprehensive README with project setup and usage instructions.

## Instructions

Follow this systematic approach:

1. **Create Project Overview**
   - Write project title and brief description
   - Explain what the project does and why it exists
   - List key features and capabilities
   - Mention target audience or use cases
   - Include project status/maturity (alpha, beta, stable)

2. **Add Prerequisites Section**
   - List required software and versions (Java 17+, Maven 3.8+, PostgreSQL 14+)
   - Specify required tools (Docker, Git, IDE)
   - Document environment setup needs
   - List required accounts or credentials
   - Mention OS compatibility

3. **Document Installation Steps**
   - Provide git clone command
   - List dependency installation (mvn install or gradle build)
   - Document database setup (create database, run migrations)
   - Explain configuration file setup (application.properties, environment variables)
   - Include Docker setup if available

4. **Write Configuration Guide**
   - List all configuration properties
   - Explain required vs optional settings
   - Document environment variable usage
   - Provide example configurations for dev/prod
   - Explain sensitive configuration (secrets, API keys)

5. **Provide Usage Instructions**
   - Show how to run application (mvn spring-boot:run or java -jar)
   - List available endpoints with examples
   - Provide sample API requests (curl commands)
   - Document command-line options if any
   - Include Docker run commands

6. **Add Development Guidelines**
   - Explain project structure and organization
   - List coding standards and conventions
   - Document branching strategy
   - Provide commit message guidelines
   - Explain testing requirements

7. **Document Testing**
   - Show how to run unit tests (mvn test)
   - Explain how to run integration tests
   - Document how to check code coverage
   - List test requirements for PRs
   - Provide example test commands

8. **Include API Documentation**
   - Link to Swagger/OpenAPI documentation
   - Provide endpoint overview
   - List authentication requirements
   - Include example requests and responses
   - Document error codes and meanings

9. **Add Deployment Information**
   - Explain build process (mvn package)
   - Document deployment steps
   - Provide production configuration guidance
   - List monitoring and logging setup
   - Include scaling considerations

10. **Provide Support Information**
    - Add contributing guidelines or link to CONTRIBUTING.md
    - List how to report bugs or request features
    - Provide contact information or discussion forum
    - Include license information
    - Add acknowledgments or credits
    - Link to related documentation
    - Provide troubleshooting section for common issues