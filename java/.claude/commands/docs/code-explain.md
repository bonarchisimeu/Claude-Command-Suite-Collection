---
description: Generate clear explanations of complex code sections
---

# Code Explain Command

Generate clear explanations of complex code sections.

## Instructions

Follow this systematic approach:

1. **Identify Code to Explain**
   - Focus on complex algorithms or business logic
   - Target areas with high cyclomatic complexity
   - Select code frequently modified or causing bugs
   - Prioritize onboarding-critical code
   - Choose code with unclear purpose

2. **Explain Overall Purpose**
   - Describe what the code does at high level
   - Explain the problem it solves
   - State why this approach was chosen
   - Mention any constraints or requirements
   - Relate to business domain

3. **Break Down Step-by-Step**
   - Explain code flow from start to finish
   - Describe each major step or phase
   - Clarify conditional logic and branches
   - Explain loop iterations and termination
   - Describe error handling

4. **Clarify Complex Logic**
   - Explain complex boolean expressions
   - Break down nested conditions
   - Describe algorithm approach and time complexity
   - Clarify mathematical calculations
   - Explain bit manipulation or low-level operations

5. **Document Data Flow**
   - Trace input parameters through code
   - Show how data is transformed
   - Explain intermediate variables and their purpose
   - Describe return value construction
   - Document side effects and mutations

6. **Explain Design Patterns**
   - Identify design patterns used (Strategy, Factory, Builder, etc.)
   - Explain why pattern was chosen
   - Describe how pattern is implemented
   - Show benefits of pattern in this context

7. **Clarify Dependencies and Interactions**
   - Explain injected dependencies and their roles
   - Describe method calls to other services
   - Document database queries and their purpose
   - Explain external API calls
   - Describe event publishing or consumption

8. **Add Inline Comments**
   - Comment complex lines or blocks
   - Explain non-obvious variable names
   - Clarify magic numbers with explanations
   - Document assumptions and invariants
   - Note performance considerations

9. **Provide Usage Examples**
   - Show how to call the method/class
   - Provide example inputs and expected outputs
   - Demonstrate edge cases and error scenarios
   - Include integration examples
   - Show testing examples

10. **Generate Complete Explanation**
    - Combine all explanations into coherent documentation
    - Add overview and summary
    - Include code snippets with annotations
    - Provide diagrams for complex flows (flowcharts, sequence diagrams)
    - Link to related documentation
    - Format explanation clearly with sections and examples
    - Make it accessible to developers with varying experience levels