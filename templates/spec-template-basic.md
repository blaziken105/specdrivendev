# [Project Name] - Specification

## 1. Project Overview

### Brief Description
[2-3 sentences describing what this project does and why it's useful]

### Target Outcome
[What will the user be able to do when this project is complete?]

### Key Technologies/Concepts
- **Primary Language:** [e.g., Python, JavaScript, etc.]
- **Key Concepts:** [e.g., File I/O, Command-line arguments, Data structures]

---

## 2. User Stories

### Must-Have Features
1. **As a** [type of user], **I want** [some goal], **so that** [some benefit]
2. **As a** [type of user], **I want** [some goal], **so that** [some benefit]
3. **As a** [type of user], **I want** [some goal], **so that** [some benefit]

### Nice-to-Have Features
1. **As a** [type of user], **I want** [some goal], **so that** [some benefit]

---

## 3. Functional Requirements

### Feature 1: [Feature Name]
- **Description:** [Detailed description of what this feature does]
- **Input:** [What input does it accept? Be specific about format, type, validation rules]
- **Output:** [What output does it produce? Be specific about format]
- **Behavior:** [Step-by-step description of how it should work]
- **Edge Cases:** [How should it handle errors, empty input, etc.?]

**Example:**
```
Input: [show example input]
Output: [show expected output]
```

### Feature 2: [Feature Name]
[Follow same structure as Feature 1]

### Error Handling
- **Invalid Input:** [What message to show? What to do?]
- **Missing Data:** [How to handle?]
- **Unexpected Errors:** [Fallback behavior?]

---

## 4. Technical Specifications

### Tech Stack
- **Language:** [Python 3.10+ / Node.js 18+ / etc.]
- **Libraries/Packages:**
  - `[package-name]` - [why this package?]
  - `[package-name]` - [why this package?]
- **Development Tools:** [e.g., npm, pip, git]

### File Structure
```
project-folder/
├── [main-file.py/js]           # [what this file does]
├── [helper-file.py/js]         # [what this file does]
├── [data-folder]/               # [what goes here]
│   └── [example-file.txt]
├── README.md                    # Usage instructions
└── requirements.txt / package.json
```

### Data Models

#### [Model/Structure Name]
```
[Show the data structure]

Example for Python:
{
    "field1": "type (e.g., string, required)",
    "field2": "type (e.g., integer, optional, default: 0)",
    "field3": "type (e.g., list of strings)"
}

Example for JavaScript:
{
    field1: string (required),
    field2: number (optional, default: 0),
    field3: string[] (array of strings)
}
```

### Core Functions/Methods

#### Function 1: `functionName(param1, param2)`
- **Purpose:** [What does this function do?]
- **Parameters:**
  - `param1` (type): [description]
  - `param2` (type): [description]
- **Returns:** [type and description]
- **Example:**
  ```
  input: functionName("example", 42)
  output: "result"
  ```

#### Function 2: `anotherFunction(param1)`
[Follow same structure]

---

## 5. Non-Functional Requirements

### Code Quality
- Use descriptive variable names (e.g., `user_name` not `un`)
- Add comments for complex logic
- Follow language conventions:
  - Python: snake_case, PEP 8
  - JavaScript: camelCase, ES6+

### Documentation
- **README.md** must include:
  - Project description
  - How to install dependencies
  - How to run the program
  - Example usage
  - Known limitations

---

## 6. Constraints & Assumptions

### In Scope
- [What this project includes]
- [What features are included]

### Out of Scope
- [What this project does NOT include]
- [What features are explicitly excluded]

### Assumptions
- [What can we assume about the environment?]
- [What can we assume about the user?]
- [What dependencies are assumed to be available?]

---

## 7. Success Criteria

### How to Verify Completion

#### Test Case 1: [Scenario Name]
- **Steps:**
  1. [Action to take]
  2. [Action to take]
  3. [Action to take]
- **Expected Result:** [What should happen?]

#### Test Case 2: [Scenario Name]
[Follow same structure]

#### Test Case 3: [Error Scenario]
[Test that error handling works correctly]

### Example Usage
```bash
# Show exact commands and expected output
$ [command]
[expected output]

$ [another command]
[expected output]
```

---

## 8. AI Agent Guidance

### Implementation Order
1. **Step 1:** [Create file structure]
   - Create folder `[folder-name]`
   - Create file `[file-name.ext]`

2. **Step 2:** [Implement core data structures]
   - Define [data model/class/structure name]
   - Initialize with [specific fields]

3. **Step 3:** [Implement Feature 1]
   - Create function `[exact-function-name]`
   - Add logic for [specific behavior]

4. **Step 4:** [Implement Feature 2]
   [Be specific about what to do]

5. **Step 5:** [Add error handling]
   [Specific error cases to handle]

6. **Step 6:** [Create documentation]
   - Write README with examples
   - Add inline comments

### Specific Instructions for AI
- **File naming:** Use lowercase with hyphens (e.g., `data-processor.py`)
- **Code style:** [Specific style preferences]
- **Libraries:** Must use `[specific library]` for `[specific task]`
- **Error messages:** Use format: `"Error: [description]"`

### Code Patterns to Follow

#### Pattern 1: [Pattern Name]
```[language]
# Show exact code pattern to use
[code example]
```

#### Pattern 2: [Pattern Name]
```[language]
[code example]
```

### Common Pitfalls to Avoid
- ❌ Don't [common mistake]
- ❌ Don't [another common mistake]
- ✅ Do [correct approach]
- ✅ Do [another correct approach]

---

## Notes for Implementation

[Any additional context, tips, or clarifications that will help the AI agent build this correctly]

---

**Remember:** The more specific and detailed this spec is, the better the AI agent will be able to build exactly what you want!