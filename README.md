<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Weather and News: Weather and news for any city, in React"></p>

The front end of a technical test from late 2021: a React page that shows the current weather and recent news for any city, and keeps a history of searched cities in SQL Server through a .NET API. The backend lives in [lab-techtest-weather-api](https://github.com/Fozzy3/lab-techtest-weather-api). Made by Carlos Mora.

> **Status:** finished in 2021. Kept as an archive; not maintained.

## What it does

- Shows eight preset cities (Bogotá, New York, London, Paris, Tokyo, Berlin, Singapore, Cairo) plus the last one searched.
- For each city, a "Weather and News" button opens a modal with the description, wind speed, temperature in °C and icon from OpenWeatherMap.
- The same modal lists news cards about the city from NewsAPI, each linking to the full article.
- Searching a city sends it, with the date, to the backend; "Ver historial" in the footer shows the saved searches in a table.
- Weather and news work without the backend; only the history needs it.

```mermaid
flowchart LR
  R[React app] -->|weather| W[OpenWeatherMap]
  R -->|news| N[NewsAPI]
  R -->|GET / POST /api/usuario| A[.NET Web API]
  A --> D[(SQL Server)]
```

## Stack

React 17 (Create React App) · React Bootstrap · Axios · Font Awesome · OpenWeatherMap · NewsAPI · SQL Server scripts

## Run it

Untested since 2021. From `Fronted/frontend/package.json`:

```bash
cd Fronted/frontend
npm install
npm start
```

Copy `.env.example` to `.env` and set `REACT_APP_OPENWEATHER_KEY` (OpenWeatherMap) and `REACT_APP_NEWSAPI_KEY` (NewsAPI). For the history, create the database with the scripts in `SQL/` and run the backend at `https://localhost:44378`.

## Structure

```
Fronted/frontend/
  public/             HTML shell and normalize.css
  src/App.js          page layout, preset cities, saves searches
  src/Components/     Search, Alert (weather modal), Card (news), Footer (history)
  src/assets/         fonts and icon
SQL/                  database, table and stored procedures for the backend
ApiClima              submodule link to the backend (no .gitmodules, so it does not clone)
```

## Credits

Carlos Mora.
