---
description: Generate comprehensive JavaDoc documentation for classes and methods
---

# JavaDoc Generate Command

Generate comprehensive JavaDoc documentation for classes and methods.

## Instructions

Follow this systematic approach:

1. **Review Current Documentation Coverage**
   - Identify public classes without class-level JavaDoc
   - Find public methods missing JavaDoc comments
   - Locate parameters without @param descriptions
   - Check for missing @return documentation
   - Identify undocumented exceptions (@throws)

2. **Generate Class-Level Documentation**
   - Add JavaDoc to all public classes explaining purpose
   - Include @author tag with creator name
   - Add @since tag with version introduced
   - Document class responsibilities and usage
   - Include usage examples for complex classes

3. **Document Public Methods**
   - Describe what each method does (not how)
   - Explain the purpose and behavior
   - Document all parameters with @param tags
   - Add @return tag describing return value
   - List all checked exceptions with @throws
   - Include usage examples for complex methods

4. **Document Method Parameters**
   - Use @param for each parameter explaining its purpose
   - Describe expected values and constraints
   - Note if parameter can be null
   - Explain relationship between multiple parameters

5. **Document Return Values**
   - Use @return to describe what is returned
   - Explain different return values based on conditions
   - Document if null can be returned and when
   - Describe collection contents for collection returns

6. **Document Exceptions**
   - Add @throws for all checked exceptions
   - Include @throws for important runtime exceptions
   - Explain conditions that cause each exception
   - Document exception hierarchy relationships

7. **Add Code Examples**
   - Include {@code } tags for inline code references
   - Use <pre>{@code ...}</pre> for code blocks
   - Provide usage examples for public APIs
   - Show common use cases
   - Include edge case handling examples

8. **Document Special Cases**
   - Add @deprecated tag for deprecated members with alternatives
   - Use @see to link to related classes/methods
   - Add @link tags for cross-references
   - Document thread safety with notes
   - Add @implNote for implementation details
   - Use @apiNote for API usage notes

9. **Format Documentation Properly**
   - Use HTML tags appropriately (<p>, <ul>, <li>, <b>, <i>)
   - Keep first sentence concise (used in summaries)
   - Use present tense ("Returns" not "Returned")
   - Follow JavaDoc style guidelines
   - Keep line length reasonable for readability

10. **Generate Complete Documentation**
    - Review JavaDoc for all public API elements
    - Ensure consistency in style and format
    - Verify documentation compiles without warnings
    - Check generated HTML documentation
    - Validate all links and references work
    - Generate package-info.java for package documentation
    - Include overview.html for project overview
    - Configure Maven or Gradle JavaDoc plugin
    - Generate and review HTML output