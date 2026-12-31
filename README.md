# ODYSSEY — The Wild Frontier

A mobile-friendly 3D open-world adventure prototype built with Three.js and vanilla JavaScript.

## Play locally
Serve this folder with a local web server (for example, VS Code Live Server or `python -m http.server`) and open the served URL. JavaScript modules do not run reliably from a direct `file://` URL.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then Save.
4. Open the published URL shown by GitHub Pages after deployment finishes.

## Controls
- **WASD / arrow keys:** Move
- **Shift:** Sprint and use stamina
- **Space:** Jump
- **E:** Interact with nearby relics
- **Mouse:** Look around (desktop; click the world to capture the pointer)
- **Mobile:** Left joystick to move, drag the world to look, and use the on-screen buttons.

## Current prototype
- Procedurally shaped terrain, forest, lake, rocks and an ancient sanctuary
- Third-person-follow camera with keyboard and mobile touch controls
- Sprinting, stamina, jumping and exploration HUD
- Five collectible ancient relics and quest progress
- Responsive interface and pause screen

## Technology
Three.js 0.160 via CDN, HTML, CSS and native JavaScript modules. No build step required.
