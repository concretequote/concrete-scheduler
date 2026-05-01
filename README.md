# Concrete Scheduler

A weather-based scheduling tool for concrete contractors. Pulls live 14-day forecasts and recommends safe Day 1 (dig + compact) and concrete pour days based on contractor-specific rules.

## Live App

Once GitHub Pages is enabled, the app lives at:
`https://YOUR-USERNAME.github.io/REPO-NAME/`

## Scheduling Rules

**Day 1 (Dig + Gravel Compaction)**
- No rain that day
- No rain the day after (so compacted gravel doesn't pool water)
- Minimum overnight temperature above 5°C

**Pour Day**
- At least 2 days after Day 1
- No rain that day or the day after
- Temperature between 5°C and 32°C for proper curing

## Stack

- Single HTML file, no build step, no dependencies
- Weather data from [Open-Meteo](https://open-meteo.com/) (free, no API key needed)
- Geocoding from Open-Meteo's free geocoding API
- Saved jobs persist in browser localStorage

## How to Update

Edit `index.html` directly in GitHub. Changes go live within 1-2 minutes of committing.
