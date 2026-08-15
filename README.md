# AEROVA Weather

A premium weather application built with React, Vite, TypeScript, and Tailwind CSS. 
Features an immersive dynamic weather environment, animated character, interactive map, radar overlay, and comprehensive weather data using Open-Meteo API.

## Features
- **Dynamic Weather Scene Engine**: Renders a beautiful visual background with particles (rain/snow), celestial bodies (sun/moon), and an animated character that reacts to weather.
- **Global Search**: Find any location in the world with instant Geocoding API resolution.
- **Live Local Time**: Accurately displays the timezone and real-time clock for the selected location.
- **Forecasts**: 24-hour and 7-day visual forecasts.
- **Details**: Humidity, visibility, pressure, wind, and cloud cover.
- **Map & Radar**: Interactive MapLibre GL map.
- **Astronomy**: Sunrise, sunset, and solar path visualization.

## Technologies
- React 18
- Vite
- TypeScript
- Tailwind CSS
- Framer Motion
- Zustand (State Management)
- MapLibre GL
- date-fns
- Open-Meteo API (Free for non-commercial use, no API key required)

## Installation

Since this project was generated as a full Vite application, you must run it with a Node.js environment.

1. Install Node.js (v18+ recommended)
2. Open terminal in this folder: `aerova-weather`
3. Run `npm install`
4. Create `.env` based on `.env.example`
5. Run `npm run dev`

Navigate to `http://localhost:5173` to view the premium weather experience.

## Building for Production

Run `npm run build` to generate static production assets in the `dist/` directory.

