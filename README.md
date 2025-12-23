# Unlock Events Globe

A minimal WebGL app that visualizes random geographic locations on a 3D globe.
Events arrive over WebSocket, drop a temporary map pin, get reverse-geocoded to a country using the Google Map API, and a live **Top 3 Countries** panel updates with a rolling 60-second tally.

## How it works

- **Client (`index.html`)**:  
  - Built with Three.js
  - Incoming events drop pins that fade after ~3 seconds.  
  - A “Top 3 Countries” panel updates every 15 seconds.  

- **Geocoding**:  
  - Uses the Google Maps Geocoding API (client-side) to map latitude/longitude to country.  

- **Server (`server.js`)**:  
  - A web socket server emits random latitude and longitude data (~5 per second) to `ws://localhost:1402`.  

## Quick start

```bash
# 1) Install dependencies 
npm install

# 2) Run the WebSocket server (port 1402)
node server.js

# 3) Serve the client
python -m http.server 8000
# then open http://localhost:8000/index.html
