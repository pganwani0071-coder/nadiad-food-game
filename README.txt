# Nadiad Food Explorer — Android prototype

## Run
1. Upload all files to a static HTTPS host (GitHub Pages, Netlify, Cloudflare Pages).
2. Open the HTTPS site in Chrome on Android.
3. Chrome menu → **Install app** or **Add to Home screen**.

## Controls
- Touch arrows or keyboard arrows/WASD to move the third-person character.
- Switch between walking and scooter speed.
- Select a shop in Food Discoveries, then Visit selected shop.
- Eat & collect rewards to unlock coins and discovery progress.
- Use Locate me to show your own position (grant location permission).

## Map and data
- City map tiles: OpenStreetMap.
- Food stop locations: address-based Nominatim lookup at runtime. Pins appear only when a search result is found. Nominatim is a community service; use responsibly.
- Business addresses and food descriptions are based on public listings and should be confirmed with each shop before a public release. This prototype does not claim a shop has approved inclusion.
- This is a hybrid prototype: the map uses real Nadiad geography; the third-person 3D street scene is a starter environment, not a photorealistic 3D reconstruction of all Nadiad streets. The destination map pin is the real-world navigation reference.
- Requires internet for external map tiles and Three.js/Leaflet CDN libraries.

## Free-launch note
No paid APIs or keys are used. Hosting can be free on GitHub Pages. OpenStreetMap data is free to use under its attribution requirements. Respect the public geocoding service usage policy; for a larger audience, switch to a suitable hosted geocoding provider or self-host geocoding.

## Next development stage
Use verified coordinates / field photos and permission from participating shops; build road-following scooter navigation, real 3D Nadiad buildings, audio, more detailed character animation, and shop-owner tools.
