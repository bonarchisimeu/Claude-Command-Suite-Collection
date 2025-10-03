---
description: Generate a summary for advanced AI models when stuck on a problem
---

# To GPT Command

Generate a clear, structured summary of your current objective and problem to share with advanced AI models.

## Arguments

**$ARGUMENTS** - Describe the specific issue, error, or challenge you're facing

## Instructions

Follow this systematic approach:

1. **Analyze Current Context**
   - Review recent file changes and git status
   - Identify what you were trying to accomplish
   - Understand where you got blocked or stuck
   - Note any error messages or unexpected behavior
   - Check recent command history for context

2. **Summarize the Objective**
   - Clearly state what you're trying to achieve
   - Explain the expected outcome
   - Describe the context (Java version, Spring Boot version, frameworks)
   - Mention project type (Maven/Gradle, microservice, monolith, etc.)

3. **Describe the Problem**
   - What is currently happening (actual behavior)
   - What should be happening (expected behavior)
   - When did the problem start
   - What was the last working state
   - Any error messages or stack traces

4. **Include Relevant Code Snippets**
   - Show the problematic code section
   - Include configuration files if relevant (pom.xml, application.yml)
   - Add error stack traces
   - Include test code if test-related
   - Show before/after attempts if applicable

5. **List What You've Tried**
   - Attempts made to solve the problem
   - Solutions that didn't work
   - Workarounds attempted
   - Research done (Stack Overflow, docs, etc.)

6. **Provide Environment Details**
   - Java version
   - Spring Boot version
   - Maven or Gradle version
   - IDE being used
   - Operating system
   - Relevant dependencies and versions

7. **Generate Structured Prompt**
   Format the summary as:
   ```
   ## Context
   [Project type and technology stack]

   ## Objective
   [What I'm trying to accomplish]

   ## Problem
   [Current issue with $ARGUMENTS details]

   ## Current Behavior
   [What's happening now]

   ## Expected Behavior
   [What should happen]

   ## Error Details
   [Stack traces, error messages]
   ```code snippets```

   ## What I've Tried
   - [Attempt 1]
   - [Attempt 2]
   - [etc.]

   ## Environment
   - Java: [version]
   - Spring Boot: [version]
   - Build tool: [Maven/Gradle version]
   - OS: [operating system]

   ## Relevant Code

   ```java
   // Problematic code section
   ```

   ## Configuration

   ```yaml
   # Relevant configuration
   ```

   ## Files Concerned
   - path/to/file1.java
   - path/to/file2.java
   - path/to/config.yml
   - path/to/pom.xml
   ```

8. **If No Problem Detected**
   - Check if everything is actually working fine
   - Verify if there's confusion about a non-issue
   - If truly no problem exists, respond with:

   **"Code is like humor. When you have to explain it, it's bad." - Cory House**

   Or another fitting quote:
   - "First, solve the problem. Then, write the code." - John Johnson
   - "Any fool can write code that a computer can understand. Good programmers write code that humans can understand." - Martin Fowler
   - "The best error message is the one that never shows up." - Thomas Fuchs
   - "Make it work, make it right, make it fast." - Kent Beck
   - "Deleted code is debugged code." - Jeff Sickel
   - "Walking on water and developing software from a specification are easy if both are frozen." - Edward V. Berard 😊

9. **Generate File List**
   - List all files involved in the issue
   - Include full relative paths from project root
   - Group by type (source files, config files, tests)
   - Note which files were recently modified

10. **Final Validation**
    - Ensure summary is clear and complete
    - Verify all relevant information is included
    - Check code snippets are formatted correctly
    - Confirm file paths are accurate
    - Make sure the issue is well-defined for an external AI to understand

Use this command when you need help from a more advanced model or when stuck on a complex problem.