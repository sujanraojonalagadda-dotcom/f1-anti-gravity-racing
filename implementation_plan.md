# Advanced Features Implementation Plan

## Goal Description
Enhance "F1 Racing" with deep simulation mechanics (Car Condition, Weather Physics), competition (AI, Leaderboards), and safety optimizations.

## 1. Car Condition System
- **State**: Add `health`, `tireWear`, `fuel` to `GameStore`.
- **Logic**: Decrease `tireWear` based on speed/turning. Decrease `health` on collision.
- **Visuals**: Particle emitters (Smoke) attached to Car when health < 50%.
- **HUD**: Add health bars.

## 2. Weather Physics
- **Friction Multipliers**:
    - Clear: 1.0
    - Rain: 0.6 (Slippery)
    - Storm: 0.4 (Very Slippery) + Wind Drag
- **Implementation**: Update `useRaycastVehicle` wheel friction parameters dynamically based on `weather` state.

## 3. Lap Timing
- **Checkpoints**: Add invisible triggers on the track.
- **Logic**: Validation order: Sector 1 -> Sector 2 -> Finish Line.
- **Backend**: Send `lap_time` to server. Server stores in memory (or DB).

## 4. AI Rivals
- **BotController**: A simplified car controller that follows a set of waypoints (the track curve).
- **Behavior**: Raycasts forward to avoid obstacles. Slows down for corners (using curve curvature).

## 5. Optimization & Safety
- **LOD**: Reduce particle count on mobile.
- **Warmup**: Pre-compile shaders to avoid stutter.
