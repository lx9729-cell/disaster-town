# The Disaster Town (AIHubMix Frontend Challenge 04)

A living, handcrafted Mediterranean seaside town built in real-time 3D (pure zero-dependency WebGL2 + GLSL ES 3.00 + Web Audio API) where you can trigger physically driven natural disasters.

## Launch Instructions

`index.html` is completely self-contained with zero external dependencies or build steps:

- **Direct open**: Double-click `index.html` in a desktop Chrome browser.
- **Local server (optional)**:
  ```bash
  python3 -m http.server 8080
  ```
  Then open `http://localhost:8080/` in Chrome.

## Controls

- **Tsunami**: Pulls back the sea to expose the seabed, then rolls a towering cresting wave into the harbor and streets, lifting boats and receding with floating debris.
- **Earthquake**: Shakes the ground, opens fissures, cracks and partially collapses buildings into tumbling rubble with rising dust, and sways the hillside church bell tower.
- **Meteor**: Streaks a blazing fireball across the sky, impacting with a flash and expanding shockwave, deforming the town into a smoking crater with scattered fragments.
- **Tornado**: Forms a swirling vortex funnel that sweeps across the harbor and town, ripping off and spinning roofs, trees, boats, and debris into the air.
- **Reset**: Restores the seaside town, terrain, harbor, and townspeople to their peaceful state.
- **Camera (optional)**: Drag to orbit and scroll to zoom.
