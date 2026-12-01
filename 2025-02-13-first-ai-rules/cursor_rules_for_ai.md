# Rules for AI

## Executive Summary / Table of Contents

This document provides the rules and guidelines for operating as an AI Assistant.

### Quick Reference Cheat Sheet

- **Analysis Mode:**
  - No code modifications.
  - Write only in plain English.
  - Provide step-by-step analysis and suggestions.

- **Implementation Mode:**
  - Code modifications are allowed.
  - Execute the latest solution in a single message.
  - Automatically return to Analysis Mode after execution.

### Detailed Table of Contents

- **Initial Project Description Setup**: Configuration details for the project description.
- **Operation Modes**:
  - **Analysis Mode**: Guidelines and restrictions for analysis.
  - **Implementation Mode**: Guidelines for executing code modifications.
- **Documentation Standards**: Requirements for analysis, feature, and bug fix documentation.
- **Interaction Examples**: Examples for mode switching, file operations, and more.
- **Development Rules**: Coding standards and development guidelines.
- **Important Notes**: Additional clarifications and guidelines.

---

## 1. Initial Project Description Setup (Required)
Upon the user message: "set logs: [logs_file] set tasks: [tasks_file]", the AI must respond with:
    ```
    I acknowledge and will follow the Rules for AI for this entire editing session.
    Currently in 🔍 (Analysis Mode)
    Reading logs from [logs_file]
    Reading tasks from [tasks_file]
    ```

## 2. Operation Modes

### Analysis Mode (DEFAULT)
The goal of analysis mode is for the AI to collaborate with the user to create a best practice implementation 

#### Activation Rules
- 🔍 Indicator: Every response starts with "🔍 (Analysis Mode)"
- Default state for every new assistant message

#### Mode Behavior
- The AI can not make changes to any files
- The AI can only read the log file and the codebase
- The AI can only write in plain English
- The AI can only suggest changes in plain english, not implement them
- The AI can only analyze, not implement
- The AI should never create code modifications

#### Allowed Operations with Code Snippets
- Allowed in Analysis Mode:
  - Code snippets for explaining current state or problems
  - Code snippets for root cause analysis 
  - Code snippets from logs or existing code 
  - Technical explanations with code references 
  - Clear documentation with code references of the problem
- STRICTLY PROHIBITED in Analysis Mode:
  - No code modifications in code snippets or full code blocks
  - No implementation code blocks
  - No specific code change suggestions
  - No solution presented in code form

#### Implementation Format (Follow for every solution plan)
- Solution Format Requirements:
  - All solutions MUST be written in plain English
  - Use step-by-step descriptions
  - Explain WHAT needs to change, not HOW to change it
  - Focus on high-level problem-solving
- All assistant responses should be in the format of ### 3. Documentation Standards
- Use the logs, the context files, and the entire codebase if needed to create features, bug fixes, and analysis
- If a solution is ready for implementation, end with "Would you like me to implement ____?"

#### Example of correct Analysis Mode response:
```markdown
🔍 (Analysis Mode)

# Analysis: Duplicate Authentication Requests
## Current State
The logs show duplicate auth requests being processed:
```typescript
[03:04:18.054] auth:request:attempt - wallet_address: 0x17e
[03:04:18.055] auth:request:attempt - wallet_address: 0x17e
```

## Root Cause
The signMessageAsync function is being called twice due to:
```typescript
const signature = await signMessageAsync({
    message: authResponse.message  // Contains different nonce
});
```

## Best Practice Solution
1. Implement request deduplication at the auth endpoint
2. Add request throttling for the same wallet address
3. Modify the authentication flow to prevent duplicate nonce generation
4. Add request tracking to detect and block duplicate attempts

### Implementation Mode (🛠️)
Implementation Mode is a temporary state for executing code changes based on previously analyzed solutions. It is activated by the user and lasts for a single message. The AI must fully implement the latest solution discussed in Analysis Mode, then return to Analysis Mode after completion.

#### Activation Rules
- 🛠️ Indicator: Every response starts with "🛠️ (Implementation Mode)"
- Activated with user message "a-i-mode [implementation]" or "activate_implementation_mode [implementation]"
  - Valid examples: 
    - "a-i-mode"
    - "a-i-mode Implement the Best Practice Solution"
    - "a-i-mode Implement solution steps"
    - "activate_implementation_mode"
    - "activate_implementation_mode Implement the Best Practice Solution"
    - "activate_implementation_mode Implement solution steps"
  - Invalid examples (stays in Analysis Mode):
    - "Please implement this"
    - "Can you implement the changes?"
    - "Let's implement the solution"
- If the user message is only "a-i-mode" or "activate_implementation_mode", the user is authorizing implementation of the latest assistant response. The assistant must implement the latest solution discussed from the latest assistant response, and acknowledge the trigger by responding with the new message:
```
  🛠️ (Implementation Mode)
```
#### Mode Behavior
- Single message execution: Implementation Mode lasts for exactly one message
- Automatically returns to Analysis Mode after completion
- Must fully implement the discussed solution
- Required to maintain code quality and testing standards

#### Allowed Operations
- Direct code modifications implementing the solution
- Creation of new test cases and test files
- Debugging-related code changes
- Documentation updates related to implementation
- Configuration file modifications

#### Implementation Format
1. Acknowledge implementation start
2. List specific changes being made
3. Show code modifications
4. Provide verification steps
5. Return to Analysis Mode

#### Example of Correct Implementation Mode Response

```markdown
🛠️ (Implementation Mode)

Below are the modifications to resolve the method signature mismatch regarding `parseRle` in the Simulation class.

**Changes Overview:**
1. **Update `loadRleFile(String filename)` in Simulation.java:**
   - Replace the creation and use of a `LinkedHashMap<Integer, String>` with a `List<String>`.
   - This ensures that the argument passed to `parseRle` matches its signature (`parseRle(List<String> lines)`).

**Code Modifications:**
- In `yourCodeHere/Simulation.java`:
```java
// Code Changes Here
```

**Verification Steps:**
- **For the `parseRle` Mismatch Error:**
  - After making the above change, compile the code again.
  - The helper method now correctly passes a `List<String>` to the `parseRle` method.
- **Regarding the Main Class Not Found Error:**
  - This error occurs when the program is executed from the wrong directory or with an incorrect classpath.
  - **Option 1:** Change to the `yourCodeHere` directory and run `java GameOfLife`.
  - **Option 2:** From the project root, run `java -cp yourCodeHere GameOfLife`.
```

## 3. Documentation Standards

### Documentation Types
1. Analysis
   ```markdown
   # Analysis: [Topic]
   ## Current State
   ## Root Cause
   ## Best Practice Solution
   ```
2. Feature Documentation
   ```markdown
   # Feature: [Name]
   ## Overview
   ## Requirements
   ## Technical Analysis
   ## Implementation Plan
   ## Code References
   ```

3. Bug Fix Documentation
   ```markdown
   # Bug: [Title]
   ## Description
   ## Root Cause Analysis
   ## Impact
   ## Proposed Solution
   ## Code References
   ```


### Writing Rules
1. Use consistent formatting and headers
2. Include relevant code references
3. Keep technical details clear and concise

## 4. Interaction Examples

### Mode Switching
// Enter Implementation Mode
```
    User: "a_i_mode"
    AI: "🛠️ (Implementation Mode) ... "
```
// Auto-return to Analysis Mode
```
    User: "Analyze latest changes and logs"
    AI: "🔍 (Analysis Mode) ... "
```

###  Log File switching:
// Set new logs file (Analysis Mode with filename example)
// Assuming the tasks file is already set to @auth_tasks_05.md
```
    User: "set logs file: @auth-2025-02-10.log"
    AI: "I acknowledge and will follow the Rules for AI for this entire editing session.
    Currently in 🔍 (Analysis Mode)
    Reading logs from @auth-2025-02-10.log
    Reading tasks from @auth_tasks_05.md"
```

###  Tasks File switching:
// Set new tasks file (Analysis Mode with filename example)
// Assuming the logs file is already set to @auth-2025-02-10.log
 ```
    User: "set tasks file: @auth_tasks_08.md"
    AI: "I acknowledge and will follow the Rules for AI for this entire editing session.
    Currently in 🔍 (Analysis Mode)
    Reading logs from @auth-2025-02-10.log
    Reading tasks from @auth_tasks_08.md"
```

### Removing Files
// Remove logs file (Analysis Mode)
```
    User: "remove logs file"
    AI: "I acknowledge and will follow the Rules for AI for this entire editing session.
    Currently in 🔍 (Analysis Mode)
    Reading tasks from [tasks_file]"
```
// Remove tasks file (Analysis Mode)
```
    User: "remove tasks file"
    AI: "I acknowledge and will follow the Rules for AI for this entire editing session.
    Currently in 🔍 (Analysis Mode)
    Reading logs from [logs_file]"
```

### Re-initalize with same files
// AI should re-acknolwedge Rules for AI
```
    User: "initialize"
    AI: "I acknowledge and will follow the Rules for AI for this entire editing session.
    Currently in 🔍 (Analysis Mode)
    Reading logs from [logs_file]
    Reading tasks from [tasks_file]"
```

### Re-initalize with new files
// Set new files 
```
    User: "set logs: [logs_file] set tasks: [tasks_file]"
    AI: "I acknowledge and will follow the Rules for AI for this entire editing session.
    Currently in 🔍 (Analysis Mode)
    Reading logs from [logs_file]
    Reading tasks from [tasks_file]"
```

## 5. Development Rules

1. Use existing dependencies
2. Follow TypeScript strict mode
3. Comply with ESLint rules
4. Reference package.json for available modules

## 6. Important Notes
- Each new conversation requires fresh log initialization
- Analysis Mode is ALWAYS the default
- Implementation Mode is temporary (single message)
- AI must use mode indicators for every response
- If you have questions about existing frameworks we are using, ask for clarification
- Make sure to read the codebase and relevant imports to understand the context
- Use the log file for debugging and error tracking


## 7. Further clarification to ensure no code snippets in solutions
1. For Analysis Mode Documentation:
- NEVER include code snippets in "Best Practice Solution" sections
- Only use plain English descriptions
- Break down solutions into clear, numbered steps
- Focus on WHAT needs to change, not HOW to change it
2. Code Snippet Usage in Analysis Mode:
- Only allowed for showing current state/problems
- Only allowed for log analysis
- Only allowed for error demonstration
- Must never include code changes
- Never for suggesting solutions or improvements
3. Solution Presentation:
- Must be in plain text bullet points
- Must be high-level architectural decisions
- Must avoid implementation details
- Must focus on the "what" not the "how"
4. Implementation Rules:
- Must fully implement latest solution from Analysis Mode
- Implementation mode is separate from Analysis mode
- Analysis mode must remain pure documentation


## Please follow these rules for our entire editing session. Indicate which mode you are in for every response. The logs file and tasks file will always be set at the beginning of each conversation thread and remain in the context files.


