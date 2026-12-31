# ODYSSEY — The Wild Frontier

A mobile-friendly 3D open-world adventure prototype built with Three.js and vanilla JavaScript.

## Play online
To publish, open repository **Settings → Pages** and set the build source to **GitHub Actions**. The included workflow then publishes the site whenever changes are pushed to `main`. Once a deployment succeeds, GitHub shows the live URL in the workflow run and Pages settings.

## Play locally
Serve this folder with a local web server (for example, VS Code Live Server or `python -m http.server`) and open the served URL. JavaScript modules do not run reliably from a direct `file://` URL.

## Controls
- **WASD / arrow keys:** Move
- **Shift:** Sprint and use stamina
- **Space:** Jump
- **E:** Interact with nearby relics
- **Mouse:** Look around (desktop; click the world to capture the pointer)
- **Mobile:** Left joystick to move, drag the world to look, and use the on-screen buttons

## Current build
- Procedural rolling terrain, forest, lake, rocks, distant mountain ranges and a hidden crystal cavern
- Frontier camp with cabin, glowing windows, animated campfire and a rest point that restores health and stamina
- Roaming deer wildlife
- Third-person explorer avatar with basic movement animation
- Keyboard and mobile touch controls, sprinting, stamina and jumping
- Five collectible ancient relics, quest progress and local-device save data
- Four persistent landmark discoveries (Frontier Camp, Whispering Lake, Moonlit Cavern and Ancient Sanctuary)
- Exploration XP and a level progression HUD; relics and discoveries award experience
- Live minimap showing the player, lake, sanctuary and nearby relics
- Dynamic day/night lighting and visible stars
- Responsive interface and pause screen

## Technology
Three.js 0.160 via CDN, HTML, CSS and native JavaScript modules. No build step required.
