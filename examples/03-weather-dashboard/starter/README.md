# Weather Dashboard - Starter

Build a responsive web application that displays weather data.

## Your Mission

Implement the Weather Dashboard specification in `../SPEC.md` using Windsurf AI agents.

## Prerequisites

Before starting, get your OpenWeatherMap API key:
1. Go to https://openweathermap.org/api
2. Sign up for free account
3. Get API key (takes 10-15 minutes to activate)
4. Add to `.env.local` file (see Step 2 below)

## Getting Started

### Step 1: Read the Spec

Carefully read: `../SPEC.md`

Key sections:
- UI/UX layout (Section 3)
- Component specifications (Section 4)
- API integration (Section 5)
- Success criteria (Section 9)

### Step 2: Setup Environment

Create `.env.local` in this folder:
```bash
VITE_OPENWEATHER_API_KEY=your-api-key-here
```

**Important:** Never commit this file! It's in `.gitignore`.

### Step 3: Open in Windsurf

```bash
cd examples/03-weather-dashboard/starter
```

Open this folder in Windsurf.

### Step 4: Start AI Agent

Give the spec to AI:

```
Please implement the Weather Dashboard specification in ../SPEC.md

Create a React + Vite application with:
- Search bar for city names
- Current weather display
- 5-day forecast
- Responsive design with Tailwind CSS
- OpenWeatherMap API integration

Tech stack:
- React 18+ with Vite
- Tailwind CSS for styling
- TypeScript (optional but recommended)

Follow the UI mockups and component structure in the spec!
```

### Step 5: Install & Run

Once AI generates code:

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

Open browser to: http://localhost:5173

### Step 6: Test

**Basic functionality:**
1. Enter "San Francisco" and search
2. Should see current weather and forecast
3. Verify all data displays correctly

**Different cities:**
- Try "London", "Tokyo", "Sydney"
- Verify data updates correctly

**Error handling:**
- Try "InvalidCityXYZ123"
- Should show error message
- Previous data should remain

**Responsive design:**
- Resize browser window
- Check mobile view (< 640px)
- Check tablet view (640-1024px)
- Check desktop view (> 1024px)

**Loading states:**
- Observe spinner during API call
- Should show before data appears

## Success Criteria

You're done when:
- ✅ Search works for valid cities
- ✅ Current weather displays all fields
- ✅ 5-day forecast shows proper data
- ✅ Weather icons match conditions
- ✅ Error handling works
- ✅ Loading states display
- ✅ Responsive on all screen sizes
- ✅ No console errors
- ✅ API key loaded from environment

## Component Checklist

Verify these components exist and work:
- [ ] SearchBar - Input and button
- [ ] CurrentWeather - Shows current conditions
- [ ] Forecast - Grid of forecast cards
- [ ] ForecastCard - Individual day forecast
- [ ] Loading spinner (during API calls)
- [ ] Error message display

## Common Issues

**API key not working:**
- Wait 10-15 minutes after creating account
- Check `.env.local` has correct variable name: `VITE_OPENWEATHER_API_KEY`
- Restart dev server after creating `.env.local`

**CORS errors:**
- API calls should go from server, not client
- Or use OpenWeatherMap's free tier (allows client-side calls)

**Blank screen:**
- Check browser console for errors
- Verify all dependencies installed
- Make sure React components are properly exported

**Icons not showing:**
- Ensure emoji rendering is supported
- Check icon mapping in code matches spec

## Stuck?

- Check `../solution/` for reference
- Verify your API key is active
- Review React/Vite documentation
- Test API directly: https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_KEY&units=imperial
- Ask for help in workshop Discord

## What You'll Learn

- React component architecture
- State management with hooks
- API integration and error handling
- Responsive design with Tailwind CSS
- Environment variables
- Loading states and UX patterns
- Working with external APIs

---

**Pro Tip:** Test with various cities worldwide to see different weather conditions and icons!

Good luck! 🌤️