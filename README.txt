# Nadiad Open World — City Explorer (prototype)

## What is included
- Full-screen MapLibre city map centered on Nadiad, Gujarat.
- OpenFreeMap Liberty style with 3D building extrusions where the style's building source data is available.
- Third-person-style on-screen player and a follow camera.
- Keyboard (WASD / arrow keys) and touch movement controls.
- Walking and faster scooter travel modes.
- Food destination search and road route geometry through the public OSRM demo service.
- Discovery rewards and a simple level counter.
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

## External data and attribution
- Map display: OpenFreeMap / OpenStreetMap contributors. Keep visible map attribution.
- Address lookup: Nominatim public search service. Searches are made only when a destination is selected; it is a community service and is not guaranteed to be available for high-volume production.
- Road routing: OSRM public demo server. It is a best-effort prototype endpoint, not a guaranteed production SLA.
- Food businesses are candidate destinations from public listings. Confirm names, exact locations, operating status and permission with each business before a public commercial launch.

## Important scope and limitations
This is an open-world-style city exploration prototype, not a photorealistic GTA-scale game. The map uses real Nadiad geography and 3D building shapes where map data exists. The player is currently a lightweight animated on-screen character, not a realistic rigged 3D human. The scooter is a visual mode with faster movement, not a physical vehicle simulation. Route movement follows returned road geometry, but free-roam movement is not yet constrained to roads. There are no simulated traffic systems, pedestrians, collisions, interiors, or full 3D landmark reconstructions yet.

## Next production milestones
1. Replace the illustrated player with a properly licensed animated human GLB model.
2. Add a rigged scooter model, acceleration/braking/steering and road collision.
3. Add verified Nadiad POIs and locally photographed landmarks with permission.
4. Add pedestrian/traffic ambience and optimized 3D assets.
5. Test on low-end Android devices and add offline fallbacks.

No paid API key is required for this prototype. Public community services can change availability and impose usage limits.
