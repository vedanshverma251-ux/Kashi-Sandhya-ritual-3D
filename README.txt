KASHI — RIVER OF LIGHT (startup compatibility fix)

ANDROID
1. Extract this ZIP.
2. Open KASHI/index.html in Chrome.
3. Keep internet enabled while the Three.js engine loads from jsDelivr.
4. If the engine cannot load, check internet and reload.

This version uses a classic Three.js script instead of JavaScript modules. That
avoids a common Android file:// module/CORS issue that can leave the screen stuck
at "Preparing the ghats". The optional remote GLB request was removed so it cannot
hold up startup. The procedural city is contained in index.html.

CONTROLS
- Mobile: on-screen joystick to move; drag the scene to rotate camera.
- Desktop: WASD / arrow keys to move; drag to look; Space to jump; E to interact.

Honest limitation: the Three.js engine still requires internet because it is loaded
from a CDN. This is a browser prototype, not an AAA production game.
