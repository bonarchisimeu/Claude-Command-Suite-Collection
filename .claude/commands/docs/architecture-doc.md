---
description: Generate architecture documentation for the application
---

# Architecture Doc Command

Generate architecture documentation for the application.

## Instructions

Follow this systematic approach:

1. **Document High-Level Architecture**
   - Create architecture overview diagram
   - Describe architectural style (layered, microservices, hexagonal)
   - Explain major components and their interactions
   - Document technology stack choices and rationale
   - Describe deployment architecture

2. **Describe Layered Architecture**
   - Document presentation layer (controllers, REST APIs)
   - Explain business logic layer (services)
   - Describe data access layer (repositories, entities)
   - Document cross-cutting concerns (security, logging)
   - Show layer dependencies and communication

3. **Document Component Structure**
   - List major components/modules and their responsibilities
   - Explain component boundaries
   - Document inter-component communication
   - Describe component dependencies
   - Show package organization

4. **Explain Data Architecture**
   - Document database schema design
   - Describe entity relationships (ERD)
   - Explain data access patterns
   - Document caching strategy
   - Describe data migration approach

5. **Document API Design**
   - Explain REST API design principles
   - Describe API versioning strategy
   - Document authentication and authorization
   - Explain error handling approach
   - Describe rate limiting and throttling

6. **Describe Security Architecture**
   - Document authentication mechanism
   - Explain authorization model (RBAC, ABAC)
   - Describe data encryption (at rest, in transit)
   - Document security headers and protections
   - Explain secrets management

7. **Document Integration Points**
   - List external services and APIs integrated
   - Describe integration patterns used
   - Document message queues or event buses
   - Explain third-party libraries and their usage
   - Describe fallback and resilience strategies

8. **Explain Scalability and Performance**
   - Document horizontal vs vertical scaling approach
   - Describe caching strategy and levels
   - Explain database read replicas or sharding
   - Document async processing patterns
   - Describe load balancing strategy

9. **Document Development Practices**
   - Explain branching and Git workflow
   - Describe CI/CD pipeline
   - Document testing strategy (unit, integration, E2E)
   - Explain code review process
   - Describe deployment process

10. **Provide Architecture Decisions**
    - Document Architecture Decision Records (ADRs)
    - Explain key technical choices and trade-offs
    - Describe alternatives considered
    - Document constraints and assumptions
    - Explain future considerations
    - Include diagrams using PlantUML or Mermaid
    - Provide component interaction sequences
    - Link to detailed design documents