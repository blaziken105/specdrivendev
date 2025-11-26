# Example 1: Hello CLI 👋

**Difficulty:** Beginner
**Estimated Time:** 30 minutes
**Type:** Command Line Tool

## Overview

Build your first project using spec-driven development! Create a friendly command-line greeter that:
- Accepts a name as input
- Greets users differently based on time of day
- Saves greeting history to a file
- Shows greeting statistics

This example teaches you the fundamentals of writing clear specifications and working with AI agents.

## What You'll Learn

- ✅ How to write a complete, detailed specification
- ✅ Working with command-line arguments
- ✅ File I/O operations (reading and writing data)
- ✅ Basic conditional logic (time-based greetings)
- ✅ Data structures (storing and managing history)
- ✅ Using AI agents to implement from spec

## Technologies

- **Language:** Python 3.10+ (or Node.js 18+ as alternative)
- **Libraries:** Standard library only (no external dependencies)
- **Concepts:** CLI arguments, file operations, JSON, datetime

## Project Structure

```
01-hello-cli/
├── README.md          (this file)
├── SPEC.md            (detailed specification)
├── starter/           (empty - your starting point)
│   └── README.md      (instructions)
└── solution/          (reference implementation)
    ├── hello.py       (Python version)
    ├── hello.js       (Node.js version)
    ├── greetings.json (sample data)
    └── README.md      (usage instructions)
```

## How to Complete This Example

### Step 1: Read the Specification (5 min)
Open [SPEC.md](SPEC.md) and read it carefully. This is a **very detailed** specification that shows you exactly what needs to be built.

### Step 2: Set Up Your Environment (2 min)
```bash
cd starter
# For Python:
# Nothing to install - uses standard library only

# For Node.js:
# Nothing to install - uses standard library only
```

### Step 3: Give the Spec to Windsurf (1 min)
1. Open the `starter/` folder in Windsurf
2. Open Windsurf's AI agent panel
3. Copy the contents of `SPEC.md` and paste it to the agent
4. Say: "Please implement this specification"

### Step 4: Review and Test (10 min)
The AI agent will create the code. Your job:
1. Read through the generated code - do you understand it?
2. Test it with different inputs
3. Check if it matches the specification
4. Fix any issues by giving feedback to the agent

### Step 5: Iterate (5 min)
Try enhancing the project:
- Add more greeting variations
- Support additional time periods (afternoon, evening, night)
- Add more statistics (most common name, busiest day)

## Example Usage

Once implemented, you should be able to run:

```bash
# Python version
python hello.py Alice
# Output: Good morning, Alice! ☀️

python hello.py Bob
# Output: Good afternoon, Bob! 🌤️

python hello.py --stats
# Output:
# Greeting Statistics:
# Total greetings: 7
# Unique people: 3
# Most recent: Alice (2025-01-15 10:30)
```

```bash
# Node.js version
node hello.js Alice
# Output: Good morning, Alice! ☀️

node hello.js --stats
# Similar statistics output
```

## Success Criteria

You're done when:
- ✅ The CLI accepts a name and outputs a time-appropriate greeting
- ✅ Greetings are saved to `greetings.json`
- ✅ The `--stats` flag shows greeting statistics
- ✅ The code handles errors gracefully (no crashes)
- ✅ You understand how each part of the code works

## Learning Checkpoints

After completing this example, you should be able to answer:

1. **Specification:** What made the spec effective? What was clear/unclear?
2. **AI Collaboration:** How well did the AI follow the spec? What did you need to clarify?
3. **Code Review:** Did you understand the generated code? What was new to you?
4. **Testing:** How did you verify the code works? What edge cases did you test?

## Common Issues & Solutions

### Issue: greetings.json doesn't exist
**Solution:** The program should create it automatically on first run. Check file permissions.

### Issue: Time zone is wrong
**Solution:** The code uses system time. Adjust your system time zone if needed.

### Issue: Stats aren't updating
**Solution:** Make sure greetings are being saved. Check the JSON file is being written.

## Next Steps

Once you've mastered this example:
- Try [Example 2: Todo API](../02-todo-api/) to learn backend development
- Modify this project: Add emoji options, support different languages
- Use this pattern for your own CLI tools

## Need Help?

- Check the [solution/](solution/) folder for reference implementation
- Review [docs/03-WORKING-WITH-AGENTS.md](../../docs/03-WORKING-WITH-AGENTS.md)
- Ask questions in GitHub Discussions
- Join the workshop Discord

---

**Pro Tip:** Don't just copy the solution! The learning happens when you work with the AI agent and understand the code it generates. Use the solution only as a reference if you get stuck.