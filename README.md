# 🎮 Muse Playground — Kid-Safe Browser Games

Two free, kid-safe browser games for ages ~6–9. No installs, no ads, no chat,
no accounts — each game is a single self-contained `index.html` that works offline.

| Game | What it is | Play |
|---|---|---|
| 🏎️ **Blocky Turbo Racers** | Lane racing: solo + 2-player versus, 4 worlds, garage, badges, daily missions | open `index.html` (this folder) |
| 🏙️ **Turbo Town** | Free-roam driving town: helping jobs, duck rescues, build-your-own-town tycoon | open [`turbo-town/index.html`](turbo-town/) |

---

# 🏎️ Blocky Turbo Racers

A free, kid-safe browser racing game for ages ~6–9, inspired by Roblox-style
customisation and classic car games. Built as a single self-contained
`index.html` — no installs, no ads, no chat, no accounts, works offline.

## ▶️ How to play

**Easiest:** double-click `index.html` (or drag it into a browser).

**Or serve it:**
```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

**Or GitHub Pages:** Settings → Pages → deploy from `main` / root, then open the Pages URL on any tablet, laptop or TV browser.

## 🎮 The game

- **Solo race** (3 lanes) and **2-player versus** on one keyboard — Player 1 arrows, Player 2 WASD.
- **4 worlds** unlocked with stars: Sunny Megara Beach 🏖️ → Rainbow Hills 🌈 → Candy Town 🍭 → Starlight City Night 🌃
- **Collect** coins, stars and gems; dodge cones and puddles; grab magnet 🧲, shield 🛡️ and turbo 🚀 power-ups.
- **Garage:** 5 cars, 9 paints (incl. rainbow & gold), 10 drivers, pets and sparkle trails — all bought with coins earned by playing.
- **Rewards:** 12 trophy badges, 3 fresh missions every day, and a Bonus Wheel spin after every race (always a prize).
- **Touch controls** and swipe steering on tablets/phones.
- **English / Ελληνικά** toggle (top right), soft sound effects with a mute button.
- Progress (coins, garage, stars, badges) saves automatically on the device via `localStorage`.

Bumping things never ends the game — worst case is a quick, friendly pit stop.
Every finish is celebrated. See `GAME_DESIGN.md` for the full design.

## 👨‍👩‍👧‍👦 For parents

- No external links, chat, ads, tracking or purchases of any kind inside the game.
- No data leaves the device; the save file lives only in the browser's local storage.
- To reset progress: clear the site's browser storage, or run `localStorage.removeItem("blockyTurboRacersV1")` in the browser console.

## 🛠️ Tech

Vanilla HTML/CSS/JS, Canvas 2D, WebAudio chimes. One file, ~1,500 lines, zero dependencies.
