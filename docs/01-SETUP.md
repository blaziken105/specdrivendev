# Setup Guide

Get ready for the workshop in 10 minutes.

## What You Need

### 1. Install Windsurf IDE

Download from: **https://codeium.com/windsurf**

- Windows: Run `.exe` installer
- Mac: Drag to Applications
- Linux: Install `.deb` or `.rpm`

Launch Windsurf and sign in with Codeium account (free).

---

### 2. Get API Keys

**For AI Features (Choose one):**

**OpenAI** (Recommended)
- Sign up: https://platform.openai.com/signup
- Create API key in dashboard
- Free $5 credit included

**OR Anthropic**
- Sign up: https://console.anthropic.com
- Get API key from dashboard

**For Weather Dashboard Example:**

**OpenWeatherMap**
- Sign up: https://openweathermap.org/api
- Get API key (free, 1000 calls/day)
- Note: Takes 10-15 min to activate

---

### 3. Clone & Configure

```bash
# Clone repository
git clone https://github.com/yourusername/specdrivendev.git
cd specdrivendev

# Setup environment variables
cp .env.example .env.local

# Edit .env.local and add your API keys
# OPENAI_API_KEY=your-key-here
# VITE_OPENWEATHER_API_KEY=your-key-here
```

**Important:** Never commit `.env.local` - it's already gitignored.

---

### 4. Install Dependencies

**Python** (for Example 1)
```bash
python --version  # Need 3.10+
# If not installed: python.org/downloads
```

**Node.js** (for Examples 2 & 3)
```bash
node --version  # Need 18+
# If not installed: nodejs.org
```

---

### 5. Verify Setup

Open Windsurf:
1. File → Open Folder → Select `specdrivendev`
2. Open terminal in Windsurf (Ctrl/Cmd + `)
3. Test commands:
```bash
python --version
node --version
npm --version
```

All should show version numbers.

---

## Quick Troubleshooting

**"Command not found: python"**
→ Try `python3` or install from python.org

**"Command not found: npm"**
→ Install Node.js from nodejs.org

**"API key invalid"**
→ Wait 15 min (OpenWeatherMap)
→ Check for typos in `.env.local`
→ No spaces around `=`

**"Permission denied"**
→ Mac/Linux: `chmod +x filename`

---

## You're Ready!

✅ Windsurf installed
✅ API keys configured
✅ Python & Node.js working
✅ Repository cloned

**Next:** [Learn to Write Specs](02-WRITING-SPECS.md)