# Nadiad Open World — Nadiad City Explorer

## What is included
- Cinematic third-person-style city view centered on Nadiad, Gujarat, with a close tilted follow camera and lower-screen player framing.
- GTA-inspired HUD styling, touch controls, city exploration missions and a scooter travel mode.
- OpenFreeMap Liberty style with 3D building extrusions where the style's building source data is available.
- Third-person follow camera with a textured, animated 3D human character loaded as a GLB model (with a procedural 3D fallback if the model host is unavailable).
- A procedural 3D scooter with wheels, bodywork, seat, mirrors and headlamp.
- Low-poly 3D pedestrians and moving cars/scooters in the character scene for ambient city life.
- Keyboard (WASD / arrow keys) and touch movement controls.
- Walking and faster scooter travel modes.
- Food destination search and road route geometry through the public OSRM demo service.
- 15 Nadiad discovery destinations: food stops, Santram Mandir, railway station, markets, College Road and Piplag Chokdi (exact pins should be checked).
- Discovery rewards, coins, levels and explorer mission progress.
- Automatic local save of coins, discoveries, player position and travel distance.
- Simulated ambient road traffic and a moving pedestrian marker on an OSRM road route.
- Optional night visual mode, reward sound effects, pause and fullscreen controls.
- Installable PWA manifest, custom icon and service-worker cache.
- GPS locate button (requires HTTPS and user permission).
- Responsive mobile HUD and updated service-worker cache.

## Publish
This project is a static web app. Publish the repository root through GitHub Pages, then open the HTTPS URL in Chrome on Android. Use Chrome's menu → Install app / Add to Home screen.

## Controls
- ▲ / W / Up: move forward. ▼ / S / Down: reverse.
- ◀ / A / Left and ▶ / D / Right: rotate.
- Scooter button switches to faster travel.
- Food stops → Go creates a road route; press ▲ to travel along the route to the destination.
- My location uses the device's GPS permission.
- 3D view toggles the map pitch.
- Pause stops player movement; fullscreen expands the game view.
- Night mode darkens the city view; Missions shows your saved progress.
- Sound toggles short reward chimes. Progress is stored locally in the browser.

## External data and attribution
- Map display: OpenFreeMap / OpenStreetMap contributors. Keep visible map attribution.
- Human model: Cesium Man sample asset from KhronosGroup/glTF-Sample-Assets, licensed CC BY 4.0; attribution is required. The sample includes Cesium branding; see its model README and license before redistributing or using commercially. Model: https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/CesiumMan
- 3D rendering: Three.js (MIT License).
- Address lookup: Nominatim public search service. Searches are made only when a destination is selected; it is a community service and is not guaranteed to be available for high-volume production.
- Road routing: OSRM public demo server. It is a best-effort prototype endpoint, not a guaranteed production SLA.
- Food businesses are candidate destinations from public listings. Confirm names, exact locations, operating status and permission with each business before a public commercial launch.

## Important scope and limitations
This is a GTA-inspired, browser-based open-world city explorer, not a photorealistic GTA-scale game. The main view uses real map geometry and a separate rendered player scene; the character is not yet physically integrated into the map's 3D buildings. The map uses real Nadiad geography and 3D building shapes where map data exists. The player now uses a rigged, textured sample 3D human with its available animation; the scooter is a procedural 3D vehicle. Scooter mode is still faster route movement, not a full vehicle physics simulation. Route movement follows returned road geometry, but free-roam movement is not yet constrained to roads. Ambient traffic and a walking marker are simple simulated route animations, not real traffic or intelligent pedestrian AI. There is no full vehicle physics, collision system, interiors, multiplayer, or complete 3D landmark reconstruction. External model and map services require internet access.

## Next production milestones
1. Replace the sample character with a locally hosted, commercially cleared Indian city-explorer avatar and add richer walk/idle/ride animations.
2. Add scooter acceleration, braking, steering, road collision and a seated rider animation.
3. Add verified Nadiad POIs and locally photographed landmarks with permission.
4. Add independent pedestrians, traffic AI, ambient sound and optimized 3D assets.
5. Test on low-end Android devices and add offline model/map fallbacks.

No paid API key is required for this prototype. Public community services can change availability and impose usage limits.
