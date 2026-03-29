# Weather Forecast Web Application

A responsive weather forecasting application developed using vanilla JavaScript, HTML, and CSS.
The application retrieves real-time weather data and presents current conditions along with hourly and weekly forecasts through a clean and structured user interface.

---

## Overview

This project demonstrates the use of external APIs, DOM manipulation, and responsive UI design to build a fully functional client-side weather application. It is designed to work across both desktop and mobile devices without relying on any frontend frameworks.

---

## Key Features

* Automatic location detection using IP-based geolocation
* City-based weather search functionality
* Hourly (24-hour) and 7-day forecast views
* Temperature unit conversion (Celsius and Fahrenheit)
* Display of key weather metrics:

  * Temperature
  * Weather condition
  * Precipitation probability
  * Wind speed
  * Humidity
  * Visibility
  * UV Index
  * Sunrise and sunset times
* Dynamic background updates based on current weather conditions
* Autocomplete suggestions for city search
* Fully responsive layout with mobile navigation support

---

## Technologies Used

* HTML5
* CSS3 (Flexbox, responsive design, custom UI styling)
* JavaScript (ES6, Fetch API, DOM manipulation)
* Font Awesome (icons)
* Google Fonts
* Visual Crossing Weather API

---

## API Integration

Weather data is retrieved from the Visual Crossing Weather API:

https://www.visualcrossing.com/

The application sends requests using the Fetch API and updates the interface dynamically based on the response.

---

## Project Structure

```
index.html   - Contains structure, styling, and script integration
```

All functionality is implemented within a single file for simplicity and ease of deployment.

---

## Usage

1. Open the application in a browser
2. Allow automatic location detection or search for a city manually
3. Switch between hourly and weekly forecasts
4. Toggle between Celsius and Fahrenheit as needed

---

## Configuration

The application uses an API key for fetching weather data. For production or public deployment, replace the existing key with your own:

```
key=YOUR_API_KEY
```

---

## Limitations

* Location detection is based on IP and may not always be precise
* Autocomplete uses a static list of cities rather than a live API
* No backend integration (fully client-side application)

---

## Future Improvements

* Integration with GPS-based geolocation
* Use of a real-time autocomplete API
* Addition of weather trend visualizations (charts)
* Error handling improvements and loading states
* Optional backend for enhanced data control

---

## Author

Rifaqat Islam
