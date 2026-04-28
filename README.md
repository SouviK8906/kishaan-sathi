# KisanSaathi — AI Farming Assistant

This project is a web platform for Indian farmers with features like weather updates, mandi prices, shipment tracking, warehouse quality checks, and an AI crop doctor.

Weather provider setup
 - The app uses Open-Meteo by default (no API key required).
 - To use OpenWeatherMap (more detailed data), add an API key to your environment:

Create a `.env` file in the project root with:

```
VITE_OPENWEATHERMAP_KEY=your_openweathermap_api_key_here
```

Then restart the dev server. In the Weather card you can toggle between Open-Meteo and OpenWeatherMap and select a location.

Run locally

```
npm install
npm run dev
```

Demo credentials and quick-start instructions are in `src/pages/DemoCredentials.tsx`.

For production, keep API keys secret and use environment variables on your deployment platform.
