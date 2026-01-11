# Situation Monitor

A real-time intelligence and situational awareness dashboard for monitoring global events, geopolitical situations, markets, and news feeds.

## Overview

Situation Monitor aggregates data from multiple sources to provide a comprehensive view of global events in one centralized dashboard. Built as a lightweight web application using vanilla JavaScript and D3.js for visualizations.

## Features

### 🗺️ Global Activity Map
Interactive world map displaying:
- **Geopolitical Hotspots** - Color-coded by threat level (High/Elevated/Low)
  - Major cities: Washington DC, Moscow, Beijing, Kyiv, Tehran, Tel Aviv, etc.
- **Conflict Zones** - Ukraine, Gaza, Taiwan Strait, Yemen, Sudan, Myanmar
- **Strategic Assets**:
  - Nuclear facilities (Natanz, Yongbyon, Dimona, Bushehr, Zaporizhzhia)
  - Major military bases (Ramstein, Diego Garcia, Okinawa, Guam)
  - Shipping chokepoints (Suez, Panama, Hormuz, Malacca, Bab el-Mandeb)
  - Undersea cable landing points
- **Live Data**:
  - Weather alerts (US - NWS API)
  - Earthquakes M4.5+ (USGS)
  - Local time and weather at hotspots
  - Aircraft tracking (OpenSky Network)

### 📰 News & Intelligence Feeds
Aggregated RSS feeds from:
- **World/Geopolitical**: BBC, NPR, Guardian, New York Times
- **Technology/AI**: Hacker News, Ars Technica, MIT Tech Review, ArXiv
- **Financial**: CNBC, MarketWatch, Yahoo Finance, Financial Times
- **Government/Policy**: White House, Federal Reserve, SEC, DoD
- **Intel Sources**: CSIS, Brookings, CFR, Bellingcat, Defense One

### 📊 Markets & Financial Data
- Real-time market indices
- Sector heatmap
- Commodities & VIX tracking
- Polymarket prediction markets
- Whale wallet transactions (crypto)
- Fed balance sheet ("Money Printer")

### 🎯 Situation Panels
Focused tracking for:
- Iran Crisis (protests, nuclear program, IRGC)
- Venezuela Situation (political crisis, Maduro regime)
- Greenland Dispute (US-Denmark tensions)

### 🧠 Intelligence Analysis
- **Correlation Engine** - Detects patterns across data sources
- **Narrative Tracker** - Monitors emerging narratives (fringe → mainstream)
- **Main Character** - Identifies trending topics and entities
- AI Arms Race tracking
- Government contracts monitoring
- Layoffs tracker

### 🎛️ Custom Monitors
Users can create custom keyword monitors with optional map locations to track specific topics.

## Technology Stack

- **Frontend**: Vanilla JavaScript (ES6 modules), HTML5, CSS3
- **Visualization**: D3.js v7, TopoJSON
- **APIs**:
  - GDELT (news)
  - USGS (earthquakes)
  - OpenSky Network (aircraft)
  - Open-Meteo (weather)
  - NWS (US weather alerts)
  - Various RSS feeds
- **Storage**: LocalStorage for user preferences

## File Structure

```
situation-monitor/
├── index.html              # Main HTML file with map visualization
├── styles.css              # All styling
├── js/
│   ├── main.js            # Application entry point
│   ├── constants.js       # Configuration and data sources
│   ├── data.js            # API fetching logic
│   ├── renderers.js       # Panel rendering functions
│   ├── intelligence.js    # Analysis and correlation engine
│   ├── monitors.js        # Custom monitor management
│   ├── panels.js          # Panel visibility and settings
│   ├── onboarding.js      # First-visit onboarding
│   ├── map.js             # Map rendering
│   └── utils.js           # Utility functions
├── workers/               # Web workers for background tasks
└── test-*.html/mjs        # Test files
```

## Features

### Panel Management
- Toggle panels on/off via settings
- Drag-and-drop panel reordering
- Reset to default layout
- Preset profiles (Geopolitics, Finance, Tech, Intel)

### Onboarding
First-time visitors see preset profile options:
- 🌍 Geopolitics Focus
- 💰 Finance Focus
- 🤖 Tech Focus
- 🎯 Intel Focus
- 🎛️ Full Dashboard

### Mobile Support
- Responsive design
- Mobile menu
- Touch-friendly controls
- Map zoom controls (mobile only)

## Usage

1. Open `index.html` in a modern web browser
2. Select a preset profile (first visit) or use existing settings
3. Click "Refresh" to load latest data
4. Click "Panels" to toggle/reorder panels
5. Click "+ Monitor" to add custom keyword monitors

### Auto-Refresh
Dashboard auto-refreshes every hour. Manual refresh available anytime.

### Data Loading
Staged loading for better performance:
1. **Stage 1**: Critical data (news + markets) - loads first
2. **Stage 2**: Secondary data (commodities, government feeds)
3. **Stage 3**: Extras (whale watch, contracts, layoffs)

## Browser Requirements

- Modern browser with ES6 module support
- JavaScript enabled
- LocalStorage enabled
- Internet connection for API access

## Privacy & Data

- All data processing happens client-side
- No server-side tracking
- User preferences stored in LocalStorage only
- External API calls made directly from browser

## Attribution

Data sources:
- News: Various RSS feeds, GDELT Project
- Maps: World Atlas TopoJSON
- Weather: Open-Meteo, NOAA/NWS
- Earthquakes: USGS
- Markets: Public APIs
- Intelligence: Public think tank feeds

## License

[Specify your license here]

## Contributing

[Add contribution guidelines if applicable]
