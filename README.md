# Neon Grid Runner 🎮

A cyberpunk-themed browser game built entirely with vanilla HTML5, CSS3, and JavaScript (ES6+). No external libraries or frameworks!

![Neon Grid Runner](https://img.shields.io/badge/Game-Neon%20Grid%20Runner-cyan?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 🎯 Play Now

Simply open `index.html` in any modern browser (Chrome/Firefox recommended).

## 🕹️ Controls

### Keyboard
- **Arrow Keys / WASD** - Move player
- **P** - Pause game
- **C** - Toggle color-blind mode
- **M** - Toggle audio mute

### Touch (Mobile)
- Virtual joystick appears on touch devices

## ✨ Features

### Visual Effects
- 🌆 Cyberpunk neon aesthetic with glowing colors
- 📺 CRT scanline and vignette effects
- ✨ Dynamic particle explosions and trails
- 🌌 Animated parallax background
- 📳 Screen shake on damage

### Gameplay
- 🎮 Smooth grid-based movement (20×15 grid)
- 🤖 A* pathfinding enemy AI
- 💎 Collectible data cores for points
- ⚡ Power-ups:
  - **Shield** (Cyan) - Temporary invincibility
  - **Speed** (Yellow) - Movement boost
  - **Ghost** (Magenta) - Phase through enemies
- ❤️ Health system with visual HUD
- 📈 Progressive difficulty

### Technical
- 🎯 60 FPS game loop with delta time
- 🎵 Web Audio API procedural sounds
- 💾 localStorage high score persistence
- 📱 Responsive design with touch support
- ♿ Accessibility features (reduced motion, screen reader support)

## 🏗️ Architecture

The game is built as a single-file application with:

- **Entity-Component System** - Base Entity class with Player, Enemy, Collectible, PowerUp subclasses
- **A* Pathfinding** - Custom implementation with binary heap priority queue
- **Object-Pooled Particles** - Efficient particle system with 500 pooled particles
- **State Machine** - Clean game state management (MENU, PLAYING, PAUSED, GAME_OVER)
- **Procedural Audio** - All sounds generated via Web Audio API oscillators

## 📁 Project Structure

```
neon-grid-runner/
├── index.html    # Complete game (HTML + CSS + JS)
└── README.md     # This file
```

## 🎨 Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Cyan | `#00ffff` | Player, Shield |
| Magenta | `#ff00ff` | Enemies, Ghost |
| Yellow | `#ffff00` | Collectibles, Speed |
| Green | `#00ff00` | Health, Score |
| Red | `#ff0044` | Damage, Danger |

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Edge (latest)
- ✅ Safari (latest)

## 📜 License

MIT License - Feel free to use, modify, and distribute!

## 🙏 Credits

Built with ❤️ using pure vanilla web technologies.

---

*Survive the neon grid. Collect data cores. Avoid the hunters.*
