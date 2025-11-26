# Hello CLI - Specification

## Overview

A friendly command-line greeter that welcomes users by name with time-appropriate messages and keeps a history of all greetings.

**Purpose:** Learn spec-driven development basics through a simple, practical project.

---

## What Users Can Do

1. Get greeted by name with a time-appropriate message
2. See greetings saved automatically to a history file
3. View statistics about all past greetings
4. Get clear error messages when something goes wrong

---

## Requirements

### Feature 1: Time-Based Greeting

**Input:**
- User's name as command-line argument
- Any text, 1-50 characters

**Output:**
- Personalized greeting message with emoji
- Format: `[Greeting], [Name]! [Emoji]`

**Behavior:**
- Morning (5 AM - 11:59 AM): "Good morning" ☀️
- Afternoon (12 PM - 4:59 PM): "Good afternoon" 🌤️
- Evening (5 PM - 8:59 PM): "Good evening" 🌆
- Night (9 PM - 4:59 AM): "Good night" 🌙

**Examples:**
```bash
$ python hello.py Alice
Good morning, Alice! ☀️

$ python hello.py Bob
Good afternoon, Bob! 🌤️
```

---

### Feature 2: Greeting History

**What It Does:**
Automatically save every greeting to a JSON file for later review.

**File:** `greetings.json` in same directory

**Data Format:**
```json
[
    {
        "name": "Alice",
        "greeting": "Good morning",
        "timestamp": "2025-01-15T10:30:00",
        "emoji": "☀️"
    }
]
```

**Behavior:**
- Create file on first run if doesn't exist
- Append new greeting to existing data
- Never overwrite previous greetings

---

### Feature 3: Statistics

**Command:** `python hello.py --stats`

**Output:**
```
Greeting Statistics:
═══════════════════════════════
Total greetings: 7
Unique people: 3
Most recent: Alice (2025-01-15 10:30)
```

**If No History:**
```
Greeting Statistics:
═══════════════════════════════
No greetings yet! Run with a name to get started.
```

---

### Feature 4: Error Handling

**No Name Provided:**
```
Error: Please provide a name.
Usage: python hello.py <name>
       python hello.py --stats
```

**Name Too Long (>50 characters):**
```
Error: Name must be 50 characters or less.
```

**File Error (can't save):**
- Still show the greeting
- Print warning: `Warning: Could not save greeting to history.`

---

## Success Criteria

Test these scenarios to verify completion:

**Test 1: Basic greeting**
```bash
python hello.py Alice
→ Shows time-appropriate greeting with emoji
```

**Test 2: Greeting saved**
```bash
python hello.py Bob
→ Check greetings.json contains new entry
```

**Test 3: Multiple greetings accumulate**
```bash
python hello.py Alice
python hello.py Bob
python hello.py Alice
→ greetings.json has 3 entries
```

**Test 4: Statistics work**
```bash
python hello.py --stats
→ Shows total: 3, unique: 2, most recent: Alice
```

**Test 5: Error handling**
```bash
python hello.py
→ Shows usage error

python hello.py verylongnamethatexceedsfiftycharacterslimitbyalot
→ Shows length error
```

---

## Technical Requirements

**Language:** Python 3.10+ (or Node.js 18+ as alternative)

**Libraries:** Standard library only
- `sys` for command-line arguments
- `json` for file operations
- `datetime` for timestamps

**File Structure:**
```
hello-cli/
├── hello.py           # Main program
├── greetings.json     # Created automatically
└── README.md          # Usage instructions
```

---

## What Makes This a Good First Project

- **Simple concept:** Everyone understands greetings
- **Clear input/output:** Easy to test
- **Progressive complexity:** Starts simple, adds features
- **Real file operations:** Learn persistence
- **Error handling practice:** Handle edge cases
- **Immediate feedback:** See results instantly

---

## Tips for AI Agent

When giving this spec to Windsurf:

1. **Start simple:** Get basic greeting working first
2. **Add features incrementally:** Greeting → History → Stats → Errors
3. **Test each step:** Verify before moving to next feature
4. **Review the code:** Understand what AI generates

**Good first message to AI:**
```
Implement this Hello CLI specification.

Create a Python program that:
1. Greets users by name with time-based messages
2. Saves greetings to greetings.json
3. Shows statistics with --stats flag
4. Handles errors gracefully

Use only standard library (sys, json, datetime).
Follow the specification exactly.
```

---

**Remember:** The goal is learning to collaborate with AI through clear specifications, not just getting code that works!