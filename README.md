# 🚂 Train Location Tracker

A real-time train tracking application that displays the live location of a moving train and provides details about the next railway junction.

## Features

- 📍 **Real-time Train Location**: Live GPS tracking of train movement on an interactive map
- 🗺️ **Interactive Map**: Visual representation using Leaflet maps with OpenStreetMap
- 🚉 **Railway Junction Information**: Shows all junctions along the route and highlights the next upcoming junction
- ⏱️ **ETA Calculation**: Estimates time of arrival to the next junction
- 🔄 **WebSocket Updates**: Real-time updates via WebSocket connection
- 📊 **Distance Tracking**: Shows distance to the next junction

## Technology Stack

### Backend
- Node.js
- Express.js
- WebSocket (ws)
- CORS

### Frontend
- React
- Leaflet & React-Leaflet (for maps)
- WebSocket API

## Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Setup Steps

1. **Clone or navigate to the project directory**
   ```bash
   cd train-tracker
   ```

2. **Install backend dependencies**
   ```bash
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd client
   npm install
   cd ..
   ```

## Running the Application

### Development Mode

1. **Start the backend server** (from root directory)
   ```bash
   npm start
   ```
   Or with auto-reload:
   ```bash
   npm run dev
   ```
   The server will run on `http://localhost:5000`

2. **Start the frontend** (in a new terminal)
   ```bash
   npm run client
   ```
   The React app will open at `http://localhost:3000`

### Production Mode

1. **Build the React app**
   ```bash
   npm run build
   ```

2. **Start the server** (serves both API and built React app)
   ```bash
   npm start
   ```

## Project Structure

```
train-tracker/
├── server/
│   ├── index.js          # Express server and WebSocket setup
│   └── trainTracker.js   # Train location simulation logic
├── client/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── App.js        # Main React component
│   │   ├── App.css       # Styling
│   │   ├── index.js      # React entry point
│   │   └── index.css
│   └── package.json
├── package.json
└── README.md
```

## How It Works

1. **Train Simulation**: The backend simulates train movement along a predefined route between railway junctions
2. **Real-time Updates**: Every 2 seconds, the server broadcasts the current train location and next junction information via WebSocket
3. **Map Visualization**: The frontend displays:
   - Blue markers for all railway junctions
   - Red marker for the current train location
   - Green marker for the next upcoming junction
   - Blue line showing the route
4. **Junction Detection**: The system calculates the nearest upcoming junction based on the train's current position

## Customization

### Adding More Junctions

Edit `server/trainTracker.js` and add to the `JUNCTIONS` array:

```javascript
const JUNCTIONS = [
  // ... existing junctions
  { id: 7, name: 'Your Junction', lat: 28.7041, lng: 77.1025, distance: 1500 }
];
```

### Adjusting Train Speed

Modify the `speed` property in `server/trainTracker.js`:

```javascript
this.speed = 0.001; // Increase for faster movement
```

### Changing Update Frequency

Modify the interval in `server/index.js`:

```javascript
setInterval(() => {
  // ... update code
}, 2000); // Change 2000 to desired milliseconds
```

## API Endpoints

- `GET /api/train/location` - Get current train location
- `GET /api/train/next-junction` - Get next railway junction details
- `GET /api/junctions` - Get all railway junctions
- `WebSocket ws://localhost:5000` - Real-time updates

## Future Enhancements

- Integration with real GPS/railway APIs
- Multiple train tracking
- Historical route data
- Speed and acceleration metrics
- Station arrival/departure times
- Route planning features

## License

MIT

## Contributing

Feel free to submit issues and enhancement requests!

