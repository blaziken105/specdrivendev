# Hello CLI - Starter

This is your starting point for building the Hello CLI project.

## Your Mission

Implement the specification in `../SPEC.md` using Windsurf AI agents.

## Getting Started

### Step 1: Read the Spec

Open and carefully read: `../SPEC.md`

This detailed specification tells you exactly what to build.

### Step 2: Open in Windsurf

```bash
# From the specdrivendev root
cd examples/01-hello-cli/starter
```

Then open this folder in Windsurf: File → Open Folder

### Step 3: Start AI Agent

1. Open Windsurf AI panel (Cmd/Ctrl + L)
2. Give it the specification:

```
Please implement the specification in ../SPEC.md

Create all necessary files:
- hello.py (main program)
- README.md (usage instructions)

The program should:
- Accept a name as command-line argument
- Show time-appropriate greetings
- Save greetings to greetings.json
- Display statistics with --stats flag

Follow the spec exactly!
```

### Step 4: Review & Test

Once the AI generates the code:

1. **Read the code** - understand what it does
2. **Test basic greeting:**
   ```bash
   python hello.py Alice
   ```

3. **Test statistics:**
   ```bash
   python hello.py --stats
   ```

4. **Test errors:**
   ```bash
   python hello.py
   python hello.py very-long-name-that-exceeds-fifty-characters-limit
   ```

5. **Check the spec** - does everything match?

### Step 5: Iterate

Found issues? Give feedback to the AI:
```
The greeting works but I found an issue:
[describe the specific problem]

Can you fix this by [specific solution]?
```

## Success Criteria

You're done when:
- ✅ Program accepts name and shows greeting
- ✅ Greeting changes based on time of day
- ✅ Greetings are saved to greetings.json
- ✅ --stats flag shows statistics
- ✅ Error messages are clear and helpful
- ✅ All test cases from SPEC.md pass

## Stuck?

- Check `../solution/` for reference (but try on your own first!)
- Review [docs/03-WORKING-WITH-AGENTS.md](../../../docs/03-WORKING-WITH-AGENTS.md)
- Ask questions in the workshop Discord

## What You'll Learn

- Writing clear specifications
- Working with command-line arguments
- File I/O operations
- JSON data handling
- Error handling
- Collaborating with AI agents

---

**Remember:** The goal isn't just to finish - it's to understand how spec-driven development works!

Good luck! 🚀