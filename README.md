🌦️ Power BI Weather Dashboard

A dynamic and interactive Weather Dashboard built using Power BI, powered by real-time data fetched from a web API.
This dashboard provides clear and visual insights into current weather conditions, forecasts, and atmospheric details for multiple cities.


<img width="1311" height="730" alt="image" src="https://github.com/user-attachments/assets/2e29bbd1-2a1e-4e9c-a2f3-0342e92deac4" />




🧭 Overview:

This Power BI Weather Dashboard transforms raw weather data from a live web API into beautiful, data-driven visualizations.
It enables users to quickly understand temperature trends, humidity, pressure, and other weather metrics — all from one interactive view.

🌤️ Features:

Current Weather Overview

Displays real-time temperature, weather condition (e.g., partly cloudy), and city name.

7-Day Forecast

Line chart showing temperature trends for the upcoming week.

Key Weather Metrics

Humidity

Wind Speed

Visibility

Pressure

UV Index

Precipitation

Sunrise & Sunset Timings

Visual cards with icons and time indicators.

Chance of Rain

Bar chart showing the probability of rain for each upcoming day.

Multi-City Comparison

Ability to view weather details for multiple cities such as Agra, Dharmavaram, and Hyderabad.

(Air Quality Index was initially planned but later removed due to API data issues.)

🧩 Tools & Technologies:

Power BI Desktop / Power BI Service

Web API (for live weather data extraction)

DAX (for calculated measures and data modeling)

Power Query Editor (for API data transformation)

🔗 Data Source:

The dashboard retrieves data from a Weather API through Power BI’s Web connector.

Example API endpoint (for reference):

https://api.weatherapi.com/v1/forecast.json?key=YOUR_API_KEY&q=Dharmavaram&days=7


Data fields include:

Current temperature (temp_c)

Humidity (humidity)

Pressure (pressure_mb)

UV index (uv)

Sunrise/Sunset (astro.sunrise, astro.sunset)

Precipitation (precip_mm)

Forecast temperatures (forecastday[].day.avgtemp_c)

Rain chance (forecastday[].day.daily_chance_of_rain)

📊 Visual Components:

Visualization	Description
Cards	Show current temperature, humidity, wind speed, etc.
Line Chart	Displays 7-day temperature forecast.
Bar Chart	Illustrates the chance of rain by day.
Icons & Cards	Represent sunrise and sunset visually.
Multi-City Selector	Allows comparison between multiple cities.

🚀 How It Works:

Connect Power BI to the weather API using Get Data → Web.

Transform and clean the JSON response in Power Query Editor.

Model the data into structured tables (Current, Forecast, Astro, etc.).

Create DAX measures for custom metrics (like chance of rain %).

Design the dashboard visuals using Power BI’s interface.

🧠 Insights:

Clear visualization of short-term and weekly weather trends.

Easy-to-read interface suitable for daily planning or reporting.

Demonstrates integration of external APIs with Power BI analytics.

🔮 Future Enhancements:

Reintroduce Air Quality Index (AQI) once stable data is available.

Add user location detection for auto-loading city weather.

Schedule data refresh via Power BI Service for live updates.


📜 License

This project is licensed under the MIT License — you’re free to use, modify, and share it with attribution.
