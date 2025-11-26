# Weather Dashboard - Specification

## Overview

A responsive web application that displays current weather and a 5-day forecast for any city using the OpenWeatherMap API.

**Purpose:** Learn frontend development, API integration, and UI/UX design through building a practical web app.

---

## What Users Can Do

1. Search for weather by city name
2. See current temperature, conditions, and details
3. View a 5-day weather forecast
4. See weather represented with icons and colors
5. Use the app on any device (mobile, tablet, desktop)
6. Get clear feedback when things go wrong

---

## User Interface

### Layout Mockup
```
┌─────────────────────────────────────┐
│  🌤️  Weather Dashboard             │
│                                      │
│  [Search city...]     [Search →]    │
│                                      │
│  ┌──────────────────────────────┐  │
│  │  San Francisco, US     🌤️    │  │
│  │                               │  │
│  │  72°F                         │  │
│  │  Clear sky                    │  │
│  │                               │  │
│  │  Humidity: 65% | Wind: 10mph │  │
│  └──────────────────────────────┘  │
│                                      │
│  5-Day Forecast                      │
│  ┌──┐ ┌──┐ ┌──┐ ┌──┐ ┌──┐          │
│  │☀️│ │🌤️│ │⛅│ │🌧️│ │⛈️│          │
│  │75│ │70│ │68│ │65│ │63│          │
│  └──┘ └──┘ └──┘ └──┘ └──┘          │
└─────────────────────────────────────┘
```

---

## Features

### Feature 1: City Search

**Input:**
- Text field accepting city name
- "Search" button or Enter key to submit

**Behavior:**
- Show loading indicator while fetching
- Call OpenWeatherMap API with city name
- Display results when data arrives
- Show error if city not found

**Examples:**
- Search "Tokyo" → Shows Tokyo weather
- Search "InvalidCity123" → Shows error message
- Empty search → Prompt "Please enter a city"

---

### Feature 2: Current Weather Display

**Shows:**
- City name and country code (e.g., "San Francisco, US")
- Current temperature in Fahrenheit
- Weather condition description (e.g., "Clear sky")
- Weather icon (emoji matching condition)
- Humidity percentage
- Wind speed in mph

**Visual Design:**
- Large, centered card
- Temperature prominently displayed (big text)
- Icon on the right side
- Clean, minimal styling
- White background with shadow

---

### Feature 3: 5-Day Forecast

**Shows:**
- 5 cards in a row (grid on mobile)
- Day of week for each forecast
- Weather icon for each day
- Temperature for each day

**Layout:**
- Desktop: 5 columns side-by-side
- Tablet: 2-3 columns, wrapping
- Mobile: Stacked vertically

---

### Feature 4: Weather Icons

Map API weather codes to emojis:
- Clear sky: ☀️ (day) or 🌙 (night)
- Few clouds: 🌤️ (day) or ☁️ (night)
- Clouds: ☁️
- Rain: 🌧️
- Thunderstorm: ⛈️
- Snow: ❄️
- Mist/Fog: 🌫️

---

### Feature 5: Error Handling

**City Not Found:**
```
❌ City not found. Please check spelling and try again.
```

**Network Error:**
```
❌ Unable to fetch weather. Please check your connection.
```

**No Input:**
```
Please enter a city name.
```

**Visual:**
- Error messages in red
- Displayed below search box
- Previous data remains visible (if any)
- Can search again immediately

---

### Feature 6: Loading States

**While Fetching:**
- Show loading spinner or text
- Disable search button
- Keep previous results visible

**After Loading:**
- Hide spinner
- Enable search button
- Show new results

---

## Responsive Design

### Mobile (< 640px)
- Search input and button stack vertically
- Current weather card: smaller padding
- Forecast cards: 1 per row (stacked)

### Tablet (640-1024px)
- Search horizontal
- Current weather: standard padding
- Forecast: 2-3 cards per row

### Desktop (> 1024px)
- Search centered, max 600px wide
- Current weather centered, max 600px wide
- Forecast: all 5 cards in one row
- Max content width: 1200px

---

## API Integration

### OpenWeatherMap API

**Current Weather Endpoint:**
```
GET https://api.openweathermap.org/data/2.5/weather
  ?q={city_name}
  &appid={API_KEY}
  &units=imperial
```

**Response contains:**
- `name`: City name
- `sys.country`: Country code
- `main.temp`: Temperature
- `main.humidity`: Humidity %
- `weather[0].description`: Condition
- `weather[0].icon`: Icon code
- `wind.speed`: Wind speed

**Forecast Endpoint:**
```
GET https://api.openweathermap.org/data/2.5/forecast
  ?q={city_name}
  &appid={API_KEY}
  &units=imperial
```

Returns forecast data every 3 hours - filter to get one per day.

---

## Success Criteria

**Test 1: Search city**
- Enter "London" and search
- Current weather displays for London
- Forecast shows 5 days

**Test 2: Invalid city**
- Enter "InvalidCityXYZ"
- Error message displays
- Previous results remain (if any)

**Test 3: Empty search**
- Click search without entering city
- Validation message appears

**Test 4: Responsive**
- Resize browser to mobile width
- Layout adapts to single column
- All content remains accessible

**Test 5: Weather icons**
- Search various cities at different times
- Icons match weather conditions
- Emojis display correctly

**Test 6: Multiple searches**
- Search "Paris"
- Then search "Tokyo"
- Results update correctly each time

---

## Technical Requirements

**Framework:** React 18+ with Vite
**Styling:** Tailwind CSS
**Language:** JavaScript or TypeScript
**API:** OpenWeatherMap (free tier)

**State Management:**
- Search input value
- Weather data (current + forecast)
- Loading state
- Error state

**Environment Variable:**
```
VITE_OPENWEATHER_API_KEY=your_key_here
```

---

## What Makes This a Good Third Project

- **Visual and engaging:** See real data come alive
- **Real API integration:** Learn external service calls
- **Responsive design:** Mobile-first thinking
- **State management:** Handle loading, errors, data
- **User experience:** Feedback, validation, polish
- **Real-world utility:** Actually useful app!

---

## Tips for AI Agent

**Good message to Windsurf:**
```
Implement this Weather Dashboard specification.

Create a React app with Vite that:
- Has a search bar for city names
- Displays current weather from OpenWeatherMap API
- Shows 5-day forecast
- Uses Tailwind CSS for styling
- Is responsive (mobile, tablet, desktop)
- Handles errors gracefully

Use the VITE_OPENWEATHER_API_KEY environment variable for the API key.
Follow the UI mockup in the specification.
```

**Build incrementally:**
1. Set up React + Vite + Tailwind
2. Create search bar component
3. Add current weather display (hardcoded data first)
4. Connect to real API
5. Add forecast section
6. Add error handling and loading states
7. Make it responsive

**Remember:** Test on different screen sizes and with various cities!

---

**The goal:** Learn to build beautiful, functional UIs while collaborating with AI to handle the implementation details.