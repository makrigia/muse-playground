# Turbo Town — Game Design (Game 2 in muse-playground)

**For:** the same two drivers, ages 7 and 8 · **Different from Game 1 on purpose:**
Blocky Turbo Racers is *racing* (lanes, finish lines). Turbo Town is *living in a town*
(free-roam driving, helping jobs, building your own town — the Roblox tycoon loop).

## The fantasy
You have your own little town and your own car. Drive anywhere — roads are fast,
grass is bumpy-slow, the beach is slowest. People in town need help: pizzas to deliver,
passengers to carry, lost ducklings to bring home. Every job pays coins, and coins
literally **build the town**: an ice-cream shop, a fountain, a ferris wheel appear
where empty plots were, because *you* built them.

## Core loops
1. **Help loop (minutes):** pick a job from the Job Board → follow the big arrow →
   pick up → deliver before the Happy Meter runs out → coins + stars + confetti.
2. **Build loop (days):** save coins → build on a 🔨 plot → the town visibly grows →
   new builds unlock new jobs (Ice Cream Shop unlocks ice-cream deliveries,
   Pet Playground makes duck rescues pay double).
3. **Explore loop:** coins respawn along the roads, turbo pads ⚡ launch you,
   NPC cars toot around the blocks, ducklings follow you in a line once found.

## Jobs
| Job | From → To | Twist |
|---|---|---|
| 🍕 Pizza Delivery | Pizza Place → a house | Keep it warm: gentle Happy Meter |
| 📦 Package Post | Post Office → a house | Sometimes a *big* package (slower car, bigger pay) |
| 🚕 Taxi | pick up a passenger → their landmark | Passenger cheers emojis on arrival |
| 🦆 Duck Rescue | find 3 lost ducklings → Pet Park pond | Ducklings follow your car in a line! |
| 🍦 Ice Cream Rush | Ice Cream Shop → a house | Only after you build the Ice Cream Shop |

## Buildable town (8 plots)
🌷 Flower Garden 100 · ⛲ Fountain 150 · 🌳 Treehouse 200 · 🍦 Ice Cream Shop 250 ·
🐾 Pet Playground 300 · 🌈 Rainbow Bridge 400 · 🏊 Swimming Pool 500 · 🎡 Ferris Wheel 600
Total to build everything: 2,600 coins — a real long-term goal, always visible.

## Badges (10)
First Job 🎉 · Busy Bee (10 jobs) 🐝 · Pizza Pro (5 pizzas) 🍕 · Taxi Star (5 rides) 🚕 ·
Duck Hero (3 rescues) 🦆 · Builder (3 builds) 🔨 · Town Founder (all 8 builds) 🏙️ ·
Coin Banker (2,000 total) 💰 · Explorer (visit all 6 landmarks) 🗺️ · Gentle Driver
(finish a job with zero bumps) 🕊️

## Age-appropriateness
- No failing: a job whose Happy Meter empties just pays a bit less and the customer
  still says thank you. No timers that punish, no crashes that end anything —
  bumping a building is a soft *boing* and a wobble.
- No chat, ads, strangers, external links or purchases. Fully offline, one file.
- Big arrow always points to the next place, so no reading or map skills are needed.
  Full EN / ΕΛ toggle anyway. Minimap for the grown-up brains who want one.
- Progress saves on-device only (localStorage).

## Controls
| Action | Keys | Touch |
|---|---|---|
| Gas / brake / reverse | ↑ ↓ or W S | ⬆ ⬇ pedals |
| Steer | ← → or A D | ◀ ▶ |
| Horn | H | 🔊 |
| Camera zoom | + / − | — |

## Tech
One self-contained `turbo-town/index.html`: Canvas 2D free-roam engine (world
2400×1800, camera follow), simple car physics, waypoint NPC traffic, job system,
tycoon building, WebAudio chimes. Zero dependencies, zero network.
