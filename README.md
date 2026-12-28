# ⚔️ Swords & Arrows 🏹
### 2–4 Player Couch Multiplayer Platform Battle

![Swords & Arrows Banner](https://img.shields.io/badge/Platform-Desktop%20%7C%20Web-gold?style=for-the-badge)
[![Play Online](https://img.shields.io/badge/Play%20Online-swords--and--arrows.tinyibex.com-orange?style=for-the-badge&logo=cloudflare)](https://swords-and-arrows.tinyibex.com)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue?style=for-the-badge&logo=typescript)
![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=for-the-badge&logo=vite)
![Electron](https://img.shields.io/badge/Electron-44.3-47848F?style=for-the-badge&logo=electron)
![Gamepad API](https://img.shields.io/badge/Input-Gamepad%20%2B%20Keyboard-green?style=for-the-badge)

**Swords & Arrows** is a fast-paced, high-stakes 2–4 player couch multiplayer platform battle game built with pure TypeScript, HTML5 Canvas 2D, and Electron. Inspired by classic arena combat games like *TowerFall*, *Smash Bros*, and *Duck Game*, it blends precision platforming, instant weapon toggling, skill-based arrow deflection, and an underdog comeback drafting system.

👉 **Play immediately in your browser at [swords-and-arrows.tinyibex.com](https://swords-and-arrows.tinyibex.com)**!

<p align="center">
  <img src="docs/screenshots/gameplay_battle.png" alt="Swords & Arrows 4-Player Combat" width="100%" />
</p>

---

## 📸 Screenshots

| ⚔️ Fast-Paced 4-Player Combat | 🃏 Underdog Power-Up Drafting |
| :---: | :---: |
| ![Fast-Paced Arena Combat](docs/screenshots/gameplay_battle.png) | ![Underdog Comeback Drafting](docs/screenshots/powerup_draft.png) |
| *Mid-air archery, arrow deflection parries, and sword slashes* | *Round losers draft legendary perk cards to mount comebacks* |

| 🏰 15 Unique Tactical Arenas | 👑 Main Menu & Couch Co-op Lobby |
| :---: | :---: |
| ![15 Tactical Arenas Selection](docs/screenshots/arena_selection.png) | ![Title Screen & Menu](docs/screenshots/title_screen.png) |
| *Battlefields with distinct hazards, conveyors, ice, and buoyancy* | *Full Gamepad API controller support & keyboard splits* |

---

## 🌟 Key Features

- **⚔️ Dual Combat System (Swords & Bows)**:
  - **Sword**: Fast melee combos, dash slashes, directional attacks, and timing-based parries that deflect incoming enemy arrows directly back at their shooter.
  - **Bow & Arrows**: Trajectory aiming, charged piercing shots, arrow clashing in mid-air, and physical arrow retrieval from walls and floors.
  - **Instant Weapon Swapping**: Switch between Sword and Bow in a split second at the press of a button.
- **🃏 Underdog Comeback Drafting**:
  - Matches are played to **First to 3 Wins** by default (1 to 10, set in the lobby).
  - At the end of every round, the round loser(s) draft 1 power-up from a choice of 3 cards drawn from a pool of **20 Legendary Upgrades** (10 Sword Perks + 10 Bow Perks). Power-ups stack across rounds to create dynamic comeback opportunities!
- **🏰 15 Unique Tactical Arenas + Random Rotation**:
  - *Royal Courtyard*, *Molten Caverns*, *Celestial Citadel*, *Sunken Ruins*, *Clockwork Spire*, *Neon Cyber-Dojo*, *Frostpeak Summit*, *Haunted Crypt*, *Sky Pirate Galleon*, *Toxic Catacombs*, *Desert Tomb*, *Crystalline Sanctuary*, *Verdant Canopy*, *Stormspire Apex*, and *Astral Void*.
  - Rich environmental mechanics: slippery ice platforms, conveyor belts, water drag and buoyancy, warp pipes, bounce-cap mushrooms, Tesla coils, and low-gravity cosmic rifts.
  - 100% verified platform reachability with precision jump physics across all arenas.
- **🎮 Seamless Couch Co-op & Gamepad Controls**:
  - Native HTML5 Gamepad API supporting up to 4 simultaneous gamepads.
  - Intelligent controller arbitration: Player 1 controls menus and automatically retains Player 1 in gameplay, while additional controllers seamlessly bind to Players 2, 3, and 4.
  - Support for 4-player local keyboard splits.
  - Adaptive AI Bot players (Easy, Medium, Hard) for solo or co-op play.
- **💻 Desktop Binaries & Web App**:
  - Runs natively in any modern web browser.
  - Pre-built binary packages for Windows (`.exe` installer & portable), macOS (`.dmg` & `.zip`), and Linux (`.AppImage` & `.deb`) are automatically built via GitHub Actions and published to [GitHub Releases](https://github.com/bferg314/swords-and-arrows/releases).

> **🍎 macOS Installation Note (Gatekeeper Quarantine)**:  
> Because Swords & Arrows is an independent open-source project without a paid Apple Developer certificate, macOS Gatekeeper quarantines internet downloads and may show *“Swords and Arrows is damaged and can't be opened.”*  
> **To launch on Mac (Apple Silicon or Intel)**:
> 1. Drag **`Swords and Arrows.app`** into your `/Applications` folder.
> 2. Open **Terminal** and run:
>    ```bash
>    xattr -cr /Applications/"Swords and Arrows.app"
>    ```
>    *(Or right-click the app in Finder ➔ select **Open** ➔ click **Open**, or go to **System Settings ➔ Privacy & Security** and click **Open Anyway**).*

---

## 🎮 Controls Guide

### Gamepad Controls (Xbox / PlayStation / Generic)
| Action | Button |
| :--- | :--- |
| **Move / Aim** | Left Stick / D-Pad |
| **Jump** | **A** / Cross (Hold for higher jump) |
| **Drop Through Platform** | **Down + Jump** |
| **Sword Attack / Release Arrow** | **X** / Square |
| **Parry / Aim Bow** | **B** / Circle |
| **Swap Weapon (Sword ⇄ Bow)** | **Y** / Triangle / Right Bumper |
| **Dash** | **LT** / **RT** / Left Bumper |
| **Pause Menu** | **Start** / Options |

### Keyboard Controls (Local Multiplayer Splits)
| Action | Player 1 | Player 2 | Player 3 | Player 4 |
| :--- | :--- | :--- | :--- | :--- |
| **Movement** | `W` `A` `S` `D` | `↑` `←` `↓` `→` | `I` `J` `K` `L` | Numpad `8` `4` `5` `6` |
| **Jump** | `W` / `Space` | `↑` | `I` | Numpad `8` |
| **Attack** | `F` | `,` | `U` | Numpad `1` |
| **Parry / Aim** | `G` | `.` | `P` | Numpad `2` |
| **Swap Weapon** | `R` | `/` | `Y` | Numpad `3` |
| **Dash** | `Left Shift` / `E` | `Right Shift` | `H` | Numpad `0` |

---

## 🃏 20 Legendary Power-Ups

| Weapon | Power-Up | Effect |
| :--- | :--- | :--- |
| **Sword** | **Vorpal Dash** | Dashes go further and slice the foes they pass through. |
| **Sword** | **Sword Beam** | Every sword slash also fires a flying energy wave. |
| **Sword** | **Aegis Mastery** | Parry window is 60% longer, and reflected arrows fly faster and explode. |
| **Sword** | **Cyclone Blade** | Sword slashes pull nearby foes toward you. |
| **Sword** | **Vampiric Edge** | Hitting a foe gives a burst of speed and a 50% chance to restore a lost heart. |
| **Sword** | **Titan Cleaver** | Longer reach, +1 damage and stronger knockback, and strikes go through parries. |
| **Sword** | **Blink Strike** | Striking teleports you behind the nearest opponent in range. |
| **Sword** | **Flame Brand** | Slashes on the ground leave a patch of fire that burns foes. |
| **Sword** | **Thunder Rapier** | A sword hit calls down a lightning bolt for 1 extra damage. |
| **Sword** | **Blade Flurry** | Attack cooldown is cut by about half. |
| **Bow** | **Triple Volley** | Fires 3 arrows at once in a spread. |
| **Bow** | **Seeker Arrows** | Arrows curve in mid-air toward the nearest opponent. |
| **Bow** | **Explosive Payload** | Arrows explode on impact with terrain or players. |
| **Bow** | **Railgun Piercer** | Fully charged arrows ignore gravity and pierce platforms and players. |
| **Bow** | **Ricochet Trickshot** | Arrows bounce up to 3 times off platforms and walls. |
| **Bow** | **Frostbite Quiver** | Arrows freeze the players they hit for just over a second. |
| **Bow** | **Grapple Arrow** | Pulls you to the spot where your arrow lands. |
| **Bow** | **Skyfall Barrage** | Shooting upward also rains 5 arrows from the sky. |
| **Bow** | **Infinite Quiver** | You never run out of arrows, and the bow charges faster. |
| **Bow** | **Split Shrapnel** | Arrows break into 3 shards when they hit a platform or a player. |

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (version 22.12+)
- [npm](https://www.npmjs.com/)

### Installation
```bash
# Clone the repository
git clone https://github.com/bferg314/swords-and-arrows.git

# Navigate to the project directory
cd swords-and-arrows

# Install dependencies
npm install
```

### Development
```bash
# Launch the local development server (Vite with Hot Module Replacement)
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

### Building & Deploying for Web
```bash
# Build optimized web assets
npm run build

# Preview production build locally
npm run preview

# Deploy to Cloudflare Workers (swords-and-arrows.tinyibex.com)
npm run deploy:worker
```

### Desktop App (Electron)
```bash
# Run desktop version locally in Electron
npm run electron:dev

# Package Windows binaries (.exe installer and portable)
npm run dist:win

# Package macOS binaries (.dmg and .zip)
npm run dist:mac

# Package the Linux .AppImage
npm run dist:linux
```

The `.deb` on the releases page is built by the release workflow.

---

## 🛠️ Tech Stack

- **Language**: TypeScript 5.7
- **Bundler & Server**: Vite 6.2
- **Graphics & Engine**: HTML5 Canvas 2D with fixed-timestep physics loop (deterministic 60 FPS)
- **Audio**: Web Audio API Procedural Synthesizer (zero external audio file dependencies)
- **Desktop Framework**: Electron 44 with electron-builder
- **Web Hosting**: Cloudflare Workers with Static Assets & Custom Domain
- **CI/CD**: GitHub Actions (Desktop binaries for Windows, macOS, Linux + automated Cloudflare Workers web deployment)

---

## 📄 License

MIT License — Feel free to use, modify, and distribute for personal and educational projects!
