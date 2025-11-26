# Working with AI Agents

Learn to collaborate effectively with AI agents in Windsurf.

## The Partnership Model

Think of AI as your **junior developer** who:
- Codes faster than you
- Never gets tired
- Follows instructions literally
- Needs clear direction
- Makes mistakes you need to catch

Your job: **Guide, review, and refine.**

---

## Starting a Project

### Step 1: Have Your Spec Ready
Don't start coding without a clear spec. AI needs direction.

### Step 2: Open Windsurf
1. Open your project folder
2. Press `Cmd/Ctrl + L` to open AI panel
3. You're ready to collaborate

### Step 3: Give Clear Instructions

**Good first message:**
```
Please implement the specification in SPEC.md

Create a REST API with these features:
- CRUD operations for todos
- In-memory storage
- Express.js server
- Port 3000

Follow the requirements exactly as specified.
```

**Bad first message:**
```
Build a todo app.
```

Be specific about what you want, reference your spec.

---

## The Collaboration Loop

```
1. You give instructions
   ↓
2. AI implements
   ↓
3. You review code
   ↓
4. You test it
   ↓
5. You give feedback
   ↓
[Repeat until perfect]
```

This is **iterative development**. Embrace it.

---

## Reviewing AI Output

**Don't blindly trust AI code.** Always:

### 1. Read the Code
- Do you understand what it does?
- Does it match your spec?
- Are variable names clear?
- Is it organized logically?

### 2. Run the Code
- Does it start without errors?
- Test the happy path
- Test edge cases
- Try to break it

### 3. Check the Spec
- All features implemented?
- Correct behavior?
- Error handling present?

---

## Giving Effective Feedback

### ❌ Bad Feedback
```
This doesn't work.
Fix it.
Make it better.
```

### ✅ Good Feedback
```
When I run `npm start`, I get this error:
"Cannot find module express"

The error suggests express isn't installed.
Can you add it to package.json?
```

**Be specific:**
- What's wrong
- Why it's wrong
- What you want instead
- Show error messages

---

## Common Scenarios

### Scenario 1: AI Asks Questions

**AI:** "Should I use MongoDB or in-memory storage?"

**You:** "Use in-memory storage (JavaScript array) as specified in the requirements."

**Lesson:** Update your spec to be clearer next time.

---

### Scenario 2: AI Makes Different Choices

**You expected:** One file with all code

**AI created:** Multiple organized files

**Your response:**
```
I see you organized code into separate files.
For this beginner example, let's keep it simple with one file.
Can you consolidate everything into server.js?
```

Or if you like it:
```
Actually, this organization is better!
Can you explain why you structured it this way?
```

---

### Scenario 3: Code Has Bugs

**You found:** Function returns undefined instead of error

**Your response:**
```
Bug in getUserById (line 23):

When user not found, it returns undefined.
Spec says it should throw Error("User not found").

Can you fix line 23?
```

---

### Scenario 4: Partial Implementation

**AI built:** Basic features only

**Your response:**
```
Good start! Now let's add error handling:

1. Validate email format before saving
2. Return 400 status for invalid data
3. Return 404 when user not found

As specified in section 3 of the spec.
```

---

## Best Practices

### DO: Build Incrementally
```
You: Create the server first
AI: [creates server]
You: Great! Now add the routes
AI: [adds routes]
You: Perfect! Now implement validation
```

### DO: Ask for Explanations
```
"Why did you use async/await here?"
"Can you explain this validation logic?"
"What's the purpose of this middleware?"
```

Understanding > Copying

### DO: Give Positive Feedback
```
"This looks great! The error handling is clean."
"Nice organization of the code."
"Perfect - this matches the spec exactly."
```

AI responds well to encouragement (and so do humans reviewing later).

### DON'T: Give Up Quickly
If first attempt isn't perfect:
```
✅ "Close, but let me clarify: [specific requirement]"
❌ "This is wrong, I'll just code it myself"
```

### DON'T: Assume AI Knows Context
Always be explicit:
```
✅ "Use the OpenWeatherMap API as specified"
❌ "Use the weather API" (which one?)
```

---

## When Things Go Wrong

### AI Doesn't Understand

**Try:**
1. Rephrase more specifically
2. Show an example
3. Break it into smaller steps
4. Reference the exact spec section

**Example:**
```
Let me be more specific about the validation:

Email must:
1. Contain exactly one @ symbol
2. Have at least one character before @
3. Have at least one . after @
4. End with 2-4 letters (.com, .org, .co.uk)

Example valid: alice@example.com
Example invalid: alice@, @example.com, alice@com
```

### AI Creates Different Structure

**Ask yourself:** Is AI's way actually better?
- More organized?
- More scalable?
- Follows best practices?

If yes, adapt. If no, clarify your requirements.

### Code Doesn't Work

**Debug together:**
```
I'm getting this error: [paste error]

It happens when I [describe steps].

The error suggests [your hypothesis].
Can you check [specific area]?
```

---

## The Human Touch

AI can't (yet):
- Understand your users' real needs
- Make subjective design decisions
- Catch all edge cases without guidance
- Know your business requirements
- Test with real-world data

**You bring:** Vision, judgment, domain knowledge, testing

**AI brings:** Speed, syntax knowledge, implementation, tirelessness

**Together:** You build better software faster.

---

## Quick Reference

### Starting
```
"Implement the spec in SPEC.md.
Create [specific files/structure].
Follow requirements exactly."
```

### Feedback
```
"[What's wrong] + [Why] + [What you want]"

Example: "Email validation accepts 'test@'
but spec requires a domain. Can you add
domain validation?"
```

### Iteration
```
"Good start! Now add: [next requirement]"
"Almost there. Fix: [specific issue]"
"Perfect! Next step: [build on it]"
```

### Understanding
```
"Can you explain [concept]?"
"Why did you choose [approach]?"
"What does [code section] do?"
```

---

## Success Formula

**1. Clear spec** → AI knows what to build
**2. Review code** → Catch issues early
**3. Test thoroughly** → Find edge cases
**4. Specific feedback** → AI improves quickly
**5. Iterate** → Reach perfection together

---

## Next Steps

1. Open [Example 1](../examples/01-hello-cli/)
2. Read the SPEC.md
3. Open Windsurf and start collaborating
4. Practice the feedback loop

**Remember:** AI is your partner, not your replacement. Guide it well, and you'll build amazing things together.

Ready to build? Let's go! 🚀