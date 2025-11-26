# Writing Effective Specifications

The better your spec, the better your results. Here's how to write specs that AI agents can execute perfectly.

---

## Anatomy of a Good Spec

### 1. Project Overview (2-3 sentences)
What is it? Why does it exist? Who uses it?

```markdown
A command-line weather tool that shows current conditions for any city.
Helps users quickly check weather without opening a browser.
Target users: developers who live in the terminal.
```

### 2. What It Should Do (User perspective)
List 3-5 things users can do.

```markdown
- Search for any city by name
- See current temperature and conditions
- View 5-day forecast
- Get weather in Fahrenheit
```

### 3. Detailed Requirements (The meat)
For each feature, specify:
- **Input:** What goes in
- **Output:** What comes out
- **Behavior:** What happens in between
- **Edge cases:** What if things go wrong

```markdown
Feature: City Search
- Input: City name (text, 1-100 characters)
- Output: Weather data displayed in terminal
- Behavior: Call OpenWeatherMap API, parse response, format output
- Edge cases:
  - City not found → Show error "City not found"
  - Network error → Show "Connection failed, try again"
  - Empty input → Show "Please enter a city name"
```

### 4. Success Criteria (How to know it's done)
Specific test cases with expected outcomes.

```markdown
Test 1: Search "Tokyo"
→ Shows temperature, condition, humidity

Test 2: Search "InvalidCity123"
→ Shows error "City not found"

Test 3: No internet
→ Shows "Connection failed, try again"
```

---

## The Power of Examples

Don't just describe - **show examples**.

**Bad:**
```markdown
Format the date nicely.
```

**Good:**
```markdown
Format date as "Month DD, YYYY"
- Input: "2025-01-15" → Output: "January 15, 2025"
- Input: "2024-12-25" → Output: "December 25, 2024"
```

---

## Common Mistakes to Avoid

### ❌ Too Vague
```markdown
Make it look nice.
Build a user model.
Add validation.
```

### ✅ Specific
```markdown
Use blue (#3B82F6) buttons with white text, 48px height, rounded corners.

User model has:
- name (string, required, 2-50 chars)
- email (string, required, must have @ and .)
- age (integer, optional, 0-120)

Validate:
- Email must contain @ and .
- Name can't be empty
- Age must be positive if provided
```

### ❌ Prescribing Implementation
```markdown
Use a for loop to iterate through items.
Create a function called processData() with parameters x, y, z.
Store data in a Redis cache.
```

### ✅ Describing Requirements
```markdown
Process all items in the list and return results.
Transform data from format A to format B.
Store frequently accessed data for fast retrieval.
```

Let AI decide the HOW. You focus on WHAT.

---

## Quick Spec Checklist

Before giving your spec to AI, verify:

- [ ] Clear project description (what & why)
- [ ] Specific requirements (not vague terms)
- [ ] Examples for complex concepts
- [ ] Success criteria (testable)
- [ ] Edge cases covered
- [ ] No implementation details (unless critical)

---

## Template Structure

Use this every time:

```markdown
## 1. Overview
[What is this? 2-3 sentences]

## 2. What Users Can Do
- Feature 1
- Feature 2
- Feature 3

## 3. Requirements
### Feature 1: [Name]
- Input: [what goes in]
- Output: [what comes out]
- Behavior: [what happens]
- Errors: [what if it fails]
- Examples: [show it working]

### Feature 2: [Name]
[repeat structure]

## 4. Success Criteria
Test 1: [scenario] → [expected result]
Test 2: [scenario] → [expected result]
```

---

## Example: Todo List Spec

**Bad Version:**
```markdown
Build a todo app. Users can add and remove todos.
```

**Good Version:**
```markdown
## Overview
A simple todo list where users can create, complete, and delete tasks.

## What Users Can Do
- Add new todos with a title
- Mark todos as complete/incomplete
- Delete todos
- See all todos in a list

## Requirements
### Add Todo
- Input: Text (1-200 characters)
- Output: New todo appears in list
- Behavior: Create todo with "incomplete" status
- Errors: Empty text → Show "Please enter a task"
- Example: "Buy milk" → Todo appears with checkbox

### Complete Todo
- Input: Click checkbox next to todo
- Output: Todo gets strikethrough text
- Behavior: Toggle between complete/incomplete
- Errors: None
- Example: Click "Buy milk" → Text shows strikethrough

## Success Criteria
Test 1: Add "Test task" → Appears in list
Test 2: Complete a task → Gets strikethrough
Test 3: Delete a task → Disappears from list
Test 4: Empty text → Shows error
```

---

## The Collaboration Mindset

**You are the architect.** Define the vision clearly.

**AI is the builder.** Trusts your spec to implement.

**Together:** Iterate until perfect.

Your job isn't to know how to code every detail. Your job is to know what you want and communicate it clearly.

---

## Next Steps

1. Review the [Spec Templates](../templates/)
2. Read example specs in [examples/*/SPEC.md](../examples/)
3. Learn to [Work with AI Agents](03-WORKING-WITH-AGENTS.md)
4. Start building!

