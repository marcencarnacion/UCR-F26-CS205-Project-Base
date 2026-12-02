# Health Tracking App

Health Tracking App is a mood tracker extended into a health and wellness dashboard for UCR CS205. Built with AI coding agents, it lets you record mood, sleep, water, and exercise, then review your activity and trends in one place.

**Live demo:** https://your-demo-url-here.example

## Features

- **Dark mode:** Choose a dark appearance or follow your system preference.
- **Custom themes and color schemes:** Select light, dark, or system mode; choose a preset palette or set a custom accent color.
- **Sleep tracker:** Record bedtime, wake time, and sleep quality; review sleep history and charts.
- **Water tracker with goals:** Log water in ounces or milliliters, set a daily goal, and track progress.
- **Exercise tracker with weekly goals:** Log workouts, duration, and optional distance and calories; track progress toward a weekly minutes goal.
- **Mood calendar:** Browse mood entries by date.
- **Statistics dashboard with date filters:** Review health summaries and trends for preset or custom date ranges.
- **Demo data generator:** Add correlated sample entries across trackers for exploring charts and insights.
- **Journal notes and tags:** Add an optional note and tags to each mood entry.
- **Insights tab:** Explore sleep, exercise, and water correlations with mood using Pearson r, scatter plots, and mood averages by tag.
- **Today progress and streaks:** See daily mood, sleep, water, and exercise progress alongside current and longest streaks on the dashboard.

## Getting Started

### Prerequisites

- Node.js 18 or higher
- npm

### Install and run

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (by default, `http://localhost:5173`).

### Build

```bash
npm run build
```

The production build is written to `dist/`.

## Tech stack

| Area | Technology |
|---|---|
| UI | React 18 |
| Build and development server | Vite 5 |
| Styling | Tailwind CSS 3 |
| Charts | Recharts |
| Persistence | Browser `localStorage`; optional JSON file access in supported browsers |

## Project structure

```text
src/
├── App.jsx
├── main.jsx
├── index.css
├── components/
│   ├── DailyGraph.jsx
│   ├── DashboardTab.jsx
│   ├── DemoBadge.jsx
│   ├── ExerciseGraph.jsx
│   ├── FileManager.jsx
│   ├── HistoryView.jsx
│   ├── SleepGraph.jsx
│   ├── StatisticsChart.jsx
│   ├── ThemeSettings.jsx
│   └── WeeklyGraph.jsx
├── context/
│   ├── HealthDataContext.jsx
│   └── ThemeContext.jsx
├── modules/
│   ├── ExerciseTracker.jsx
│   ├── InsightsDashboard.jsx
│   ├── MoodCalendar.jsx
│   ├── MoodTracker.jsx
│   ├── SleepTracker.jsx
│   ├── StatisticsDashboard.jsx
│   └── WaterTracker.jsx
└── utils/
    ├── correlations.js
    ├── demoDataGenerator.js
    ├── exerciseUtils.js
    ├── fileOperations.js
    ├── helpers.js
    ├── moodCalendar.js
    ├── moodHelpers.js
    ├── sleepHelpers.js
    ├── statistics.js
    ├── storage.js
    ├── streaks.js
    └── waterUtils.js
```

## Data format

Exported health data uses this JSON structure. Entries are illustrative; mood dates use the app's displayed date format, while tracker dates use `YYYY-MM-DD`.

```json
{
  "moodEntries": [
    {
      "id": 1705320000000,
      "mood": 4,
      "timestamp": "2024-01-15T12:00:00.000Z",
      "date": "1/15/2024",
      "time": "12:00 PM",
      "note": "A calm and productive day.",
      "tags": ["Work", "Relaxed"]
    }
  ],
  "sleepEntries": [
    {
      "id": 1705320000001,
      "date": "2024-01-15",
      "bedtime": "22:30",
      "wakeTime": "06:30",
      "durationHours": 8,
      "quality": 4
    }
  ],
  "waterEntries": [
    {
      "id": 1705320000002,
      "date": "2024-01-15",
      "time": "08:00",
      "amount": 250,
      "unit": "ml",
      "amountMl": 250
    }
  ],
  "waterGoal": {
    "amount": 2000,
    "unit": "ml"
  },
  "exerciseEntries": [
    {
      "id": 1705320000003,
      "date": "2024-01-15",
      "type": "Walking",
      "durationMinutes": 30,
      "distance": 2,
      "distanceUnit": "km",
      "calories": 120,
      "notes": ""
    }
  ],
  "exerciseGoalMinutes": 150,
  "exportedAt": "2024-01-15T12:05:00.000Z"
}
```

## Security and data handling

Health data stays in the browser's `localStorage` unless you choose to import or save a JSON file. Imports are validated before use. The project contains no API keys or secrets, and React escapes rendered text by default.
