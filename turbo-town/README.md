# 🏙️ Turbo Town

Game 2 in the muse-playground garage — a free-roam, kid-safe driving town for
ages ~6–9. Where *Blocky Turbo Racers* (in the repo root) is about racing,
**Turbo Town is about helping and building**: drive anywhere, do jobs for the
townspeople, earn coins, and spend them building an ice-cream shop, a fountain,
a ferris wheel and more — right into the town.

One self-contained `index.html`. No installs, ads, chat or accounts; works offline.

## ▶️ Play

Double-click `index.html`, or:

```bash
python3 -m http.server 8000   # then open http://localhost:8000/turbo-town/
```

(from the repo root). On GitHub Pages it lives at `<pages-url>/turbo-town/`.

## 🎮 What's inside

- **Free-roam town** (2400×1800): roads are fast, grass is slow, the beach is slowest, the sea is… wet. NPC cars toot around the blocks and politely wait for you.
- **Jobs board** (3 offers, refreshable): 🍕 Pizza Delivery · 📦 Package Post · 🚕 Taxi · 🦆 Duck Rescue (ducklings follow your car in a line!) · 🍦 Ice Cream Rush (unlocks when you build the shop).
- **A big red arrow** always points to the next place, with the distance — no map skills needed. There's a minimap anyway.
- **Build the town:** 8 plots — 🌷 Garden 100 · ⛲ Fountain 150 · 🌳 Treehouse 200 · 🍦 Ice Cream Shop 250 · 🐾 Pet Playground 300 · 🌈 Rainbow Bridge 400 · 🏊 Pool 500 · 🎡 Ferris Wheel 600.
- **10 badges**, a Happy Meter that only ever *adds* bonus coins (jobs can't be failed), turbo pads ⚡, respawning road coins, EN / Ελληνικά toggle, soft sounds with mute.
- **Your car:** 8 paints and 8 drivers to pick from.
- Progress saves on-device only (`localStorage`, key `turboTownV1` — independent from Game 1's save).

## 🎛️ Controls

| Action | Keys | Touch |
|---|---|---|
| Gas / brake / reverse | ↑ ↓ or W S | ⬆ ⬇ |
| Steer | ← → or A D | ◀ ▶ |
| Horn | H | 🔊 |
| Zoom | + / − | — |

## 👨‍👩‍👧‍👦 For parents

No external links, chat, ads, tracking or purchases. Jobs never fail — a slow
delivery just earns a smaller bonus, and the customer still says thank you.
Reset progress by clearing the browser's site storage.

See `GAME_DESIGN.md` for the full design.
