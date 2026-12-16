# 🚇 Tehran Metro Runner

An endless-runner game set on the real Tehran Metro: drive a train along actual metro lines, pass stations in their true order (تجریش → کهریزک and 6 more lines), collect tokens, jump barriers, duck under signs and leap broken tracks. Built as a single self-contained HTML file — no frameworks, no build step.

🗺️ **The same page is also the full Tehran Metro dashboard** (merged with the [Tehran-Metro-Stations](https://github.com/Abolfazl-Arzandi/Tehran-Metro-Stations) project): a live departure board, network stats, an interactive schematic map built from real station coordinates, a searchable station browser with facilities and CSV export, per-line poster cards that can launch the game on that exact line, and a nearest-station finder (geolocation + haversine). A vertical "journey rail" on the side takes you station-to-station through the page — game first, then data.

**🎮 Play online:** [abolfazl-arzandi.github.io/Tehran-Metro-Game](https://abolfazl-arzandi.github.io/Tehran-Metro-Game/)

---

## 🗺️ Dashboard Sections (same page, below the game)

The page is styled after real metro signage — departure boards, station signboards, line-color coding and a journey rail — instead of generic cards:

1. **ایستگاه بازی (Game Station)** — the runner itself, framed as a platform with a live-sign strip.
2. **آمار شبکه (Network at a Glance)** — animated counters: ۱۵۰ stations, ۷ lines, ۱۶۸ line-stations, ۱۸ transfer hubs, ۱۰۱ mapped stations.
3. **نقشه خطوط (Schematic Map)** — SVG map projected from real station coordinates (۱۰۱ stations); lines are the true sequences, transfer stations are larger rings, clicking a station shows facilities, address, neighbours and a Google Maps link. Legend chips isolate a single line.
4. **ایستگاه‌به‌ایستگاه (Station Browser)** — search by Persian/English name, filter by line and facilities (ATM, WC, coffee shop…), expandable detail rows, and CSV export of the filtered list.
5. **خطوط مترو (The Seven Lines)** — poster cards per line (termini, station count bar, station chips) with **«بازی در این خط»** buttons that start the runner on that exact line.
6. **نزدیک‌ترین ایستگاه (Nearest Station)** — browser geolocation + haversine over mapped stations (with a Valiasr-Square demo fallback), each result can jump straight into its line's game or onto the map.

Header extras: a scrolling dot-matrix departure ticker and a pseudo-live departures board (next-train countdowns per line), plus a segmented line strip whose segments are sized by each line's station count.

---

## How It Was Built

### Architecture

Everything lives in one `index.html`: inline CSS, canvas rendering, synthesized sound effects (WebAudio, no audio files), and the complete Tehran Metro dataset (7 lines / 150 stations with Persian names, English names and official line colors) embedded in the page.

### Real Metro Data

Station order per line is **rebuilt from the adjacency (`relations`) graph** in the source dataset (`Tehran-Metro-Stations` project): walk from a terminus following neighbouring stations. At a terminus the train turns around and runs the sequence backwards — the next-station announcement, passing signboards, station banners and the progress bar (current station → next station) all use the live sequence.

### Game Loop

```text
requestAnimationFrame(loop)
  └── update(dt)  — physics, spawning, collisions, stations
  └── draw()      — tunnel parallax, track, signs, obstacles, train, particles, HUD
```

Speed grows with every station passed (downhill difficulty curve); a crash briefly slows the train and grants 1.6 s of invincibility so one mistake never chains into an instant game over.

### Controls & Physics

- **Jump (`Space` / `↑` / `W` / tap-right):** variable-height jump — releasing early cuts the velocity for short hops; 100 ms input buffering + coyote time keep it forgiving.
- **Duck (`↓` / `S` / tap-left):** lowers the train to slide under overhead signs; pressing it mid-air slams the train down fast.
- **Pause (`P` / `Esc`), mute (`M`), start/restart (`Enter`)**, plus on-screen buttons on touch devices.

### Obstacles & Fairness

Three obstacle types, spawned by distance with a speed-scaled minimum gap so every obstacle is always reactable:

| Obstacle | How to clear it |
|---|---|
| 🚧 Barrier (striped construction board) | Jump over it — token arc rewards the jump line |
| ⬇️ Overhead sign | Duck under it — low token line rewards staying down |
| 🕳️ Broken track (gap) | Full jump across — only spawns at cruising speed, where the jump distance mathematically clears it |

Balance was verified with a headless bot simulation (5,400 frames): all obstacle types spawn, tokens are collectible on intended lines, stations advance, and the terminus turn-around triggers correctly.

### Rendering Layers

Back-to-front each frame: tunnel gradient and ceiling cables → parallax pillars and flickering wall lights → ballast, sleepers, rails and the yellow third-rail cover → passing station signboards → tokens and obstacles → the train (line-colored livery, lit windows with passengers, rotating wheel spokes, headlight beam, jump tilt, wheel sparks) → particles, floating score text, HUD (score, tokens, lives, km/h, station progress bar, arrival banner).

### Sound (synthesized, no files)

WebAudio oscillators/noise only: jump whoosh, token ding, the metro's two-tone station chime, terminus bell, and a lowpassed crash thud.

### State Machine

```text
menu ──(start)──▶ playing ◀──(resume)── paused
                    │   ▲                    ▲
                    └──(crash, lives left)───┘   (invincible blink + slow-down)
                    └──(crash, no lives)───▶ game over ──(restart)──▶ playing
```

Best score / stations and your last chosen line persist in `localStorage`.

---

## How to Run

No installation or server required — or just use the live link above.

1. Open `index.html` in any modern browser.
2. Pick one of the 7 metro lines and press **شروع حرکت**.
3. `Space`/`↑` to jump, `↓` to duck — survive as many stations as you can!

---

## 📄 License

MIT — see [LICENSE](LICENSE). Metro station data originates from the [Tehran-Metro-Stations](https://github.com/Abolfazl-Arzandi/Tehran-Metro-Stations) dataset in this account.
