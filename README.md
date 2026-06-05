# FarmPulse 🌱

A modern farm intelligence dashboard powered by WeatherAI APIs.

FarmPulse combines real-time weather intelligence with AI-powered tree analysis to help farmers, agronomists, and agricultural organizations make better decisions using weather forecasts and aerial farm imagery.

## Features

### 🌤 Weather Intelligence

* Current weather conditions
* Temperature, humidity, wind speed, and cloud cover
* AI-generated weather summaries
* 7-day forecast visualization
* Responsive dashboard interface

### 🌳 Tree Analysis

* Upload drone, satellite, or farm imagery
* AI-powered tree counting
* Tree density estimation
* Canopy coverage analysis
* Species identification suggestions
* Tree health assessment
* Automated observations and recommendations

## APIs Used

### Weather API

```http
GET /v1/weather
```

Example:

```http
GET /v1/weather?lat=-1.2921&lon=36.8219&days=7&ai=true
```

Used for:

* Current weather conditions
* Forecast data
* AI-generated weather insights

### Tree Analysis API

```http
POST /v1/trees/analyze
```

Used for:

* Tree counting
* Density calculations
* Canopy analysis
* Health assessment
* AI recommendations

## Tech Stack

* HTML5
* CSS3
* Vanilla JavaScript
* WeatherAI APIs
* Netlify

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/your-username/farmpulse.git
cd farmpulse
```

### Configure API Key

Open `index.html` and replace:

```javascript
const API_KEY = 'YOUR_WEATHERAI_API_KEY';
```

with your WeatherAI API key.

### Run Locally

Open `index.html` directly in your browser, or run a local server:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Deployment

This project is a static application and can be deployed easily on Netlify.

1. Push the repository to GitHub.
2. Create a new Netlify site.
3. Connect the GitHub repository.
4. Deploy using default settings.

No build process is required.

## Screenshots

### Weather Dashboard

Add screenshot:

```text
docs/weather-dashboard.png
```

### Tree Analysis Dashboard

Add screenshot:

```text
docs/tree-analysis.png
```

## Project Structure

```text
farmpulse/
├── index.html
├── README.md
├── LICENSE
└── docs/
    ├── weather-dashboard.png
    └── tree-analysis.png
```

## Future Enhancements

* SMS weather alerts
* Multi-farm management
* Historical weather analytics
* Crop-specific recommendations
* GIS mapping integration
* Yield prediction models

## Live Demo

Add your deployed Netlify URL here:

```text
https://your-site.netlify.app
```

## License

This project is licensed under the MIT License.

---

Built as a WeatherAI API integration demo focused on agricultural intelligence, weather forecasting, and AI-assisted farm analysis.
