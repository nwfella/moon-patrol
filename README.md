# 🌙 Moon Patrol

A faithful HTML5 Canvas clone of the classic 1982 Irem arcade game **Moon Patrol** — rebuilt from scratch as a single-file zero-dependency web game.

![Moon Patrol Screenshot](https://img.shields.io/badge/platform-Web-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## 🎮 Play Now

**[→ Play Moon Patrol ←](https://nwfella.github.io/moon-patrol/)**

## 🚀 Features

- **Procedural Lunar Terrain** — Rolling hills, deep craters, and rocky obstacles generated infinitely
- **Parallax Background** — 3-layer parallax with twinkling stars, dual mountain ranges, and a glowing moon
- **Rover Physics** — Suspension bounce, terrain-following tilt, wheel rotation animations, exhaust particles
- **Enemies** — UFOs that drop bombs, ground turrets that track and fire at the rover
- **Destructible Rocks** — Shoot rocks for bonus points
- **Scoring & Progression** — Increasing difficulty zones, speed ramp-up, high scores saved to localStorage
- **Explosion Particles** — Full particle system with fire, smoke, and debris
- **Synthesized Sound** — Web Audio API: jump, shoot, explosion, score chime, death sequence, and startup melody
- **Touch Controls** — On-screen buttons for mobile/tablet play
- **Responsive** — Scales to any screen size up to 900×600

## 🕹️ Controls

| Action | Keyboard | Mobile |
|--------|----------|--------|
| **Jump** | `↑` / `Space` | ▲ button |
| **Fire** | `Z` / `Shift` | ● button |
| **Start** | Any key | Tap screen |

## 📦 Gameplay

Drive your lunar rover across the moon's surface, jumping over craters and blasting UFOs. The terrain scrolls automatically — your mission is to survive as long as possible while racking up points.

**Scoring:**
- UFO destroyed: **100 pts**
- Turret destroyed: **50 pts**
- Rock destroyed: **10 pts**
- Survive longer = harder difficulty zones

## 🛠️ Technical

- **Zero dependencies** — Pure HTML5 Canvas + JavaScript
- **Single file** — Everything in `index.html`
- **Web Audio API** — Synthesized sound effects (no external audio files)
- **Procedural generation** — Terrain, obstacles, and enemies generated on the fly
- **LocalStorage** — High scores persist between sessions

## 🏗️ Local Development

```bash
# Serve locally with any HTTP server
python3 -m http.server 8080
# or
npx serve .
```

Then open `http://localhost:8080` in your browser.

## 📄 License

MIT © [nwfella](https://github.com/nwfella)

---

*Original Moon Patrol © 1982 IREM Corp. This is a fan-made tribute for educational and portfolio purposes.*
