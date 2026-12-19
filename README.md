# AR Gun Game

A browser-based AR shooter. Allow camera access, see your hands holding a pistol over the live camera view, aim, and shoot the hovering drones.

## Play
Host it on GitHub Pages (Settings > Pages > Deploy from branch > main) and open the link on your phone. Camera access needs HTTPS, which Pages provides.

## Controls
- Aim: drag, tilt your phone, or use arrow keys / WASD
- Fire: hold the FIRE button, press Space, or tap the screen
- Reload: R or the Reload button

## Gunshot sound
By default the game synthesizes a gunshot. To use a real recording, put a file named `gunshot.mp3` next to `index.html`. Only use audio you have a licence for, and keep any attribution the licence requires.

## Privacy
- The live camera is shown in a video element only. It is never drawn to a canvas, recorded, saved or uploaded.
- The game uses no cookies, localStorage, IndexedDB or analytics, loads no third-party code, and makes no network requests except an optional same-folder `gunshot.mp3`.
- A strict Content-Security-Policy in `index.html` blocks any other network connection.
- The camera is switched off when the game ends, when you tap "Camera on", when you switch tabs or apps, and when you close the page.
- Note: GitHub Pages serves every repo of an account from the same address (`username.github.io`), and browsers grant camera permission per address. Only host pages you trust there, or use a custom domain for this game.
