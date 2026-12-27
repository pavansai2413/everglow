# Christmas: The Village That Lost Its Stars

A mobile-first 3D adventure for the browser. Everglow's Christmas star has gone dark, and you carry the Memory Lantern to restore five memories: Kindness, Generosity, Hope, Friendship and Joy.

## Objectives and theme
Celebrate Christmas through exploration and small acts of care rather than combat.

## Gameplay
- Meet the Elder, Mira and the Toymaker.
- Light the lantern (limited, recharging energy) to reveal footprints and hidden objects.
- Solve the bell-order puzzle, recover the memories and relight the great tree.

| Action | Touch | Keyboard |
|---|---|---|
| Move | joystick | WASD / Arrow keys |
| Look / Zoom | drag screen | drag mouse / Q, R / Scroll |
| Sprint / jump | 👟 / ⤴️ | Shift / Space |
| Interact / lantern | ✋ / 🏮 | E / F |
| Satchel, journal, map, settings | left buttons | I, J, M, Esc |
| Hotbar shortcuts | hotbar | 1–8 |

## Explore
A snowbound British-style winter town with a midnight train arrival cinematic, 30 hidden star shards, golden objective beacons, a frozen pond with ice-glide physics, Everglow Park, Whisper Forest, animated wildlife, and a live minimap + full map.

The town features brick terraces, a working Clock Tower synced to local time, red telephone boxes, pillar postboxes, a double-decker bus, festive garlands, aurora borealis skies, and solid real-world collision physics across fences, buildings, stalls, and trees.

## Story and mini-games
You arrive with your late father’s brass Memory Lantern and learn that the village clockmaker, Jasper, is your grandfather. Earn coins in Snowball Fight, Chimney Drop, Gift Catch, and Bakery Memory, then buy upgrades (Swift Boots and Golden Lantern). Restoring the great tree triggers a village-wide celebration with rising sky lanterns, fireworks, cheering townspeople, and a panoramic flyaround.

## Tech stack
HTML, CSS, JavaScript, Three.js r128 (cdnjs), Web Audio (SFX + toggleable holiday music), Firebase Auth & Firestore. No build step.

## Architecture
`index.html` holds styles, HUD markup and game code: scene building, data-driven quest list (`Q`), interaction, input, minimap and render loop.

```
index.html  README.md  LICENSE  screenshots/
```

## Accounts and saves
Firebase Authentication handles passwords. Each player's progress is stored in `users/{uid}`, with milestone snapshots in `users/{uid}/history`, and cached on the device. Without a Firebase config the game saves on the device only.

1. Create a Firebase project and add a web app.
2. Enable Authentication → Email/Password, and create a Firestore database.
3. Paste `firestore.rules` into Firestore → Rules and publish.
4. Put the web app config in `config.js`.
5. Add your `github.io` domain under Authentication → Settings → Authorized domains.

## Run and deploy
Run `python -m http.server`, then open http://localhost:8000.
Deploy: repository Settings → Pages → Deploy from branch → `main`, root.

## Screenshots
![Village](screenshots/village.png)
![Lantern](screenshots/lantern.png)

## Credits
All models are built from Three.js primitives; sounds are synthesised. [Three.js](https://threejs.org) is MIT licensed. HUD layout is inspired by fantasy RPG interfaces; no game assets are copied. Developed with AI assistance (Claude).
