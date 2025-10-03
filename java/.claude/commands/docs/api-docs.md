---
description: Generate REST API documentation using OpenAPI/Swagger
---

# API Docs Command

Generate REST API documentation using OpenAPI/Swagger.

## Instructions

Follow this systematic approach:

1. **Set Up Swagger/OpenAPI**
   - Add springdoc-openapi-ui dependency to project
   - Configure Swagger UI at /swagger-ui.html
   - Set up OpenAPI endpoint at /v3/api-docs
   - Configure API metadata (title, version, description, contact)
   - Enable Swagger in development, optionally disable in production

2. **Document API Overview**
   - Add @OpenAPIDefinition with API information
   - Describe API purpose and capabilities
   - List API version and contact information
   - Document authentication requirements
   - Include server URLs for different environments

3. **Annotate Controllers**
   - Use @Tag on controller classes for grouping
   - Add @Operation on each endpoint with summary and description
   - Document request parameters with @Parameter
   - Describe request body with @RequestBody schema
   - Document responses with @ApiResponse

4. **Document Request Models**
   - Use @Schema on DTOs to describe model
   - Add @Schema(description) on fields
   - Specify required fields with required=true
   - Document field formats and patterns
   - Provide example values with @Schema(example)

5. **Document Response Models**
   - Annotate response DTOs with @Schema
   - Describe each response field
   - Document possible null values
   - Specify data types and formats
   - Include nested object documentation

6. **Document HTTP Methods and Paths**
   - Ensure all endpoints are discovered
   - Document GET, POST, PUT, PATCH, DELETE methods
   - Describe path variables and query parameters
   - Document request headers if needed
   - Specify content types (JSON, XML)

7. **Document Status Codes**
   - Use @ApiResponse for each possible status
   - Document 200 OK for successful GET, PUT, PATCH
   - Document 201 Created for successful POST
   - Document 204 No Content for successful DELETE
   - Add 400 Bad Request for validation errors
   - Include 401 Unauthorized and 403 Forbidden
   - Document 404 Not Found for missing resources
   - Add 500 Internal Server Error

8. **Document Authentication**
   - Add @SecurityScheme for authentication method
   - Document Bearer token authentication
   - Describe OAuth2 flows if used
   - Document API key authentication if applicable
   - Use @SecurityRequirement on protected endpoints

9. **Add Request/Response Examples**
   - Provide example request bodies
   - Include example responses for each status
   - Show error response formats
   - Document pagination examples
   - Include filtering and sorting examples

10. **Generate and Review Documentation**
    - Access Swagger UI to view generated documentation
    - Test endpoints directly from Swagger UI
    - Export OpenAPI specification (YAML or JSON)
    - Share API documentation URL with team
    - Verify all endpoints are documented
    - Check that examples work correctly
    - Review generated schemas for completeness
    - Validate documentation matches actual API behavior