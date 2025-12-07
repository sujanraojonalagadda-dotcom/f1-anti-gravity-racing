# F1 Racing - Anti-Gravity Edition (v3 Complete)

The ultimate WebGL racing experience is now fully implemented with multiplayer persistence.

## Feature Overview

### 1. Multiplayer & Persistence (v3)
- **Leaderboards**: Lap times are now sent to the server and broadcasted to all players.
- **Global Weather**: Weather state (Rain/Storm) is synchronized across all clients by the server.
- **Live Sync**: See other players move in real-time.

### 2. Car Condition System
- **Damage**: Driving into walls or crashing reduces `Health`. Below 50%, smoke appears. below 30%, engine sound changes.
- **Tire Wear & Fuel**: Aggressive turning wears tires. Accelerating burns fuel. 
- **HUD**: Added bars for Health, Tires, and Fuel.

### 3. Pit Stop
- **Mechanic**: Drive into the yellow "Pit Box" near the start line to repair health and refuel.

### 4. AI Rivals
- **Bot**: A simple AI rival (Orange Car) now races on the track.

### 5. Lap Timing
- **Sectors**: Invisible triggers track your progress.
- **Validation**: You must pass Sector 1 -> Sector 2 -> Finish Line to complete a lap.

## How to Run

### Step 1: Start the Server
The background server handles state and leaderboards.
```bash
cd server
npm install
npm start
```

### Step 2: Start the Client
The frontend is built with React and Three.js.
```bash
cd client
npm install
npm run dev
```

Open the URL provided (usually `http://localhost:5173`).
To test multiplayer, open the URL in **two different browser windows**.

## Files
- `server/index.js`: Authoritative server for weather and leaderboards.
- `client/src/Leaderboard.tsx`: Top 5 lap times display.
- `client/src/LapSystem.tsx`: Checkpoint logic.
