# Blocky Turbo Racers — Game Design

**For:** two kids, ages 7 and 8 · **Inspired by:** Roblox (blocky, customise-everything, collect-and-unlock) and car games (steer, boost, finish first)
**Rule for every design choice:** no violence, no losing-everything, no chat, no ads, no purchases. Bumping a cone costs a heart and a wobble — never a "game over" screen that punishes. Every race pays out coins, even a slow one.

## The fantasy
You are a blocky driver with your own car, your own colours and your own pet co-pilot.
You race through bright worlds, grab coins and stars, dodge cones and puddles, and come
home to a garage that slowly fills up with cars, paints, trails and trophies.

## Modes
1. **Solo Race (1 player)** — 3 lanes, Arrow keys / A-D / touch buttons / swipe.
2. **Versus Race (2 players, same keyboard)** — screen splits in two. Player 1: Arrow keys. Player 2: A/D + W/S. First to the finish wins the cup, *both* players keep their coins. Built for siblings.
3. **Garage** — buy cars and sparkle trails with coins earned in races, pick a paint, a driver and a pet. Everything is earned by playing, nothing is random-paid.

## Worlds (unlock by earning stars)
| # | World | Unlock | Personality |
|---|-------|--------|-------------|
| 1 | Sunny Megara Beach | open | Palm trees, sea on the side, gentle traffic cones |
| 2 | Rainbow Hills | 3 stars | Rolling hills, rainbows, more gems |
| 3 | Candy Town | 8 stars | Lollipops and gumdrop houses, puddles of chocolate |
| 4 | Starlight City Night | 15 stars | Neon night, stars worth double, fastest |

Stars per race: finish = 1, finish + 20 coins = 2, finish + 20 coins + no bumps = 3.

## Reward loop (the "one more race" engine)
- **Coins** in every race → spend in the Garage.
- **Stars** per race → unlock worlds.
- **Trophy badges** (12) → First Drive, Coin Collector (100 total), Star Master (10 stars in one day is *not* required — cumulative), No-Bump Hero, World Explorer, Versus Champion, Millionaire of Megara (1,000 total coins), Early Bird, Night Owl, Full Garage, Pet Lover, Rainbow Driver.
- **Daily missions** (3, seeded by the date) → bonus coins, e.g. "Collect 30 coins today".
- **Bonus Wheel** after every finished race → spin for +5 to +50 bonus coins. Always a win.
- **Confetti + podium** at every finish, whatever the position.

## Power-ups (spawn on the road)
- 🧲 **Magnet** — coins fly to you for 6 seconds
- 🛡️ **Shield** — one free bump
- 🚀 **Turbo** — big speed burst, sparkles everywhere
- ❤️ **Heart** — get a heart back

## Age-appropriateness
- Big buttons, short words, icons first; full English / Greek toggle.
- No chat, no strangers, no external links inside the game, no ads, works fully offline.
- Difficulty ramps gently; hearts refill the fun instead of ending the game early — a race only ends at the finish line or when the player quits.
- Sound is soft WebAudio chimes (mutable, volume-safe), no sudden loud noises.
- Progress saves only on the device (localStorage): coins, garage, stars, badges, missions.

## Controls summary
| Action | Player 1 | Player 2 | Touch |
|---|---|---|---|
| Steer | ← → | A / D | ◀ ▶ buttons or swipe |
| Faster / slower | ↑ / ↓ | W / S | ▲ ▼ buttons |
| Boost (when charged) | Space / Shift | F | ⚡ button |
| Pause | P or Esc | P or Esc | ⏸ button |
| Horn (just for fun) | H | G | 🔊 button |

## Tech
One self-contained `index.html` — Canvas 2D engine, no libraries, no network calls.
Open it in any browser, or serve the folder (`python3 -m http.server`) / GitHub Pages.
