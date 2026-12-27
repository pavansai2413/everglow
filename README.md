# ✨ EVERGLOW
### The Village That Lost Its Stars

**A Christmas 3D Adventure Game | Explore • Discover • Restore**

Everglow is a mobile-friendly, browser-based 3D Christmas adventure set in a magical snow-covered village. When the village's Christmas star loses its light, players embark on a journey with a mysterious Memory Lantern to uncover forgotten memories and restore the spirit of Christmas.

Through exploration, puzzles, mini-games and meaningful interactions, players rediscover five essential memories: **Kindness, Generosity, Hope, Friendship and Joy.**

🌐 **Live Game:** https://pavansai2413.github.io/everglow/

🎮 **Platform:** Web Browser | Desktop & Mobile

---

## 🎄 Game Overview

Everglow combines third-person 3D exploration, environmental storytelling and interactive gameplay in a festive winter world.

Players arrive in a mysterious village carrying their father's brass Memory Lantern. As they explore, they encounter villagers, discover hidden objects, solve puzzles and gradually uncover the story behind Everglow's lost Christmas star.

The ultimate objective is to recover all five memories and bring the village's giant Christmas tree back to life.

## ✨ Key Features

### 🌌 Immersive 3D World
- Explore a detailed, snow-covered winter village.
- Experience a cinematic midnight train arrival.
- Discover festive streets, brick cottages and Christmas decorations.
- Explore Everglow Park and Whisper Forest.
- Visit the frozen pond with ice-glide movement.
- Experience dynamic skies, aurora effects and animated wildlife.

### 🏮 Memory Lantern
- Use a special lantern to reveal hidden clues.
- Discover footprints and concealed objects.
- Manage limited lantern energy with automatic recharging.
- Recover five memories to restore the village.

### 🧩 Exploration & Quests
- Interact with villagers and discover their stories.
- Meet the Elder, Mira, the Toymaker and Jasper.
- Solve the bell-order puzzle.
- Discover 30 hidden star shards.
- Follow objective markers and quest guidance.

### 🎯 Mini-Games & Progression
Earn coins through interactive mini-games:

- Snowball Fight
- Chimney Drop
- Gift Catch
- Bakery Memory

Use your rewards to unlock upgrades such as Swift Boots and the Golden Lantern.

### 🎆 Christmas Finale
Restore the great Christmas tree and experience a village-wide celebration featuring fireworks, rising sky lanterns, cheering villagers and a cinematic panoramic flyaround.

### 📱 Desktop & Mobile Support
- Desktop keyboard and mouse controls.
- Mobile virtual joystick and touch controls.
- Touch-based camera movement.
- Mobile-friendly HUD and landscape gameplay.

---

## 🎮 Controls

| Action | Desktop | Mobile |
|---|---|---|
| Movement | WASD / Arrow Keys | Virtual Joystick |
| Camera | Mouse Drag | Screen Drag |
| Zoom | Mouse Scroll / Q / R | Touch Camera |
| Sprint | Shift | Sprint Button |
| Jump | Space | Jump Button |
| Interact | E | Interaction Button |
| Memory Lantern | F | Lantern Button |
| Satchel | I | HUD Button |
| Quest Journal | J | HUD Button |
| Map | M | HUD Button |
| Settings | Esc | HUD Button |
| Hotbar | 1–8 | Touch Hotbar |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Game structure |
| CSS3 | Interface and responsive styling |
| JavaScript | Gameplay and interactions |
| Three.js (r128) | 3D rendering and environment |
| HTML Canvas | Procedural textures and maps |
| Firebase Authentication | User registration and login |
| Cloud Firestore | Player progress and saved data |
| Web Audio API | Game sound effects and audio |

**Architecture:** Standalone browser application. No React, Node.js build pipeline or bundler is required.

---

## 🏗️ Project Structure

```text
everglow/
│
├── index.html          # Main game, interface and gameplay logic
├── config.js           # Firebase configuration
├── firestore.rules     # Firestore security rules
├── README.md           # Project documentation
├── LICENSE             # License information
│
└── screenshots/
    ├── village.png     # Village gameplay screenshot
    └── lantern.png     # Memory Lantern gameplay screenshot
```

---

## 🔥 Authentication & Save System

Everglow integrates Firebase to support player accounts and persistent game progress.

- Email/password authentication.
- Individual player progress.
- Firestore-based cloud saving.
- Milestone history snapshots.
- Local device caching.

If Firebase is not configured, the game supports device-only saving.

### Firebase Setup

1. Create a project in the Firebase Console.
2. Register a Firebase Web App.
3. Enable Email/Password authentication.
4. Create a Cloud Firestore database.
5. Configure the security rules using `firestore.rules`.
6. Add your Firebase web configuration to `config.js`.
7. Add your deployed domain to Firebase Authentication's authorized domains.

---

## 🚀 Run Locally

### Prerequisites
- A modern web browser.
- Python installed (for the local HTTP server).

### Installation

Clone the repository:

```bash
git clone https://github.com/pavansai2413/everglow.git
```

Navigate to the project:

```bash
cd everglow
```

Start a local server:

```bash
python -m http.server 8000
```

Open the game:

```text
http://localhost:8000
```

Configure Firebase before testing cloud authentication and cloud saves.

---

## 🌐 Deployment

Everglow is deployed using **GitHub Pages**.

Live URL:

https://pavansai2413.github.io/everglow/

Deployment configuration:

- Hosting: GitHub Pages
- Source: Deploy from a branch
- Branch: `main`
- Directory: `/ (root)`

---

## 📸 Gameplay Screenshots

### 🏘️ Everglow Village

![Everglow Village](https://raw.githubusercontent.com/pavansai2413/everglow/main/screenshots/village.png?v=2)

### 🏮 Memory Lantern

![Memory Lantern](https://raw.githubusercontent.com/pavansai2413/everglow/main/screenshots/lantern.png?v=2)

---

## 🎨 Design & Development

The game combines a festive fantasy setting with exploration-driven gameplay and a custom RPG-inspired interface.

The 3D environment and procedural textures are constructed using Three.js primitives and JavaScript Canvas. The project brings together interactive storytelling, exploration mechanics, progression systems and cloud-backed player accounts.

---

## 📜 Credits & Acknowledgements

- **Three.js** — 3D rendering library.
- **Firebase** — Authentication and cloud database services.
- **GitHub Pages** — Web hosting and deployment.
- Game development involved AI-assisted development.

The HUD takes inspiration from fantasy RPG interface conventions. No third-party game models are claimed as original assets.

---

## 📄 License

This project includes the license provided in the repository. Please refer to the [LICENSE](LICENSE) file for its terms.

---

**Welcome to Everglow. Restore the memories. Bring back the light.** ✨