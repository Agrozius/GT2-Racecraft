# Gran Turismo 2: Racecraft v2.0 (DuckStation Edition)

Unofficial fan modification by **Adenissimo**.

## Download

- **[Download GT2-Racecraft-v2.0.zip](https://github.com/Agrozius/GT2-Racecraft/releases/latest)** *(~94 MB)* — **DuckStation Edition** (requires 8 MB RAM enabled in DuckStation). Includes the `.xdelta` patch, `.cue` file, `RCDS-20001.ini` DuckStation settings preset, and full install guide.
- Looking for original PlayStation 1 hardware / 2 MB RAM / XStation compatibility? **[Download GT2-Racecraft-v1.0.zip](https://github.com/Agrozius/GT2-Racecraft/raw/main/GT2-Racecraft-v1.0.zip)** *(63 MB)*.

No copyrighted game files are included — you patch your own legally owned copy of Gran Turismo 2.

---

## Requirements

1. **Base Disc:** Your own copy of **Gran Turismo 2 (USA) — Simulation Mode (Disc 2), v1.1**, as a single `.bin` file:
   - **Serial:** `SCUS-94488`
   - **CRC32:** `79233562`
   - **SHA-1:** `5bd38f406bc9374335ce9f0e13b546acd64164d3`
   - *Other versions (v1.0, v1.2, European/PAL, Japanese, or Arcade Disc) will NOT work.*
   - Verify your file's SHA-1 before patching:
     - **Mac:** `shasum -a 1 "your file.bin"`
     - **Windows:** `certutil -hashfile "your file.bin" SHA1`
   - If your copy is in `.chd` format, unpack it first with `chdman`:
     ```bash
     chdman extractcd -i game.chd -o game.cue
     ```
2. **Emulator:** **DuckStation** (or any PS1 emulator supporting **8 MB RAM**).
   > **Important:** Racecraft v2.0 uses 8 MB RAM for 12-car grids, full-detail rivals, extended draw distance, GT4 sound banks, and the 649-car garage. It will not boot with standard 2 MB RAM.

---

## How to Install

1. **Apply the xdelta patch** to a backup copy of your clean GT2 (USA) Simulation Mode v1.1 `.bin`:
   - **Windows:** Download [Delta Patcher](https://www.romhacking.net/utilities/704/) (free). Set *Original file* = your clean GT2 v1.1 `.bin`, *XDelta patch* = `GT2-Racecraft-v2.0.xdelta`, and click **Apply patch**.
   - **Mac:** Download [MultiPatch](https://projects.sappharad.com/multipatch/) (free). Choose `GT2-Racecraft-v2.0.xdelta`, choose your clean GT2 v1.1 `.bin`, pick where to save, and click **Apply Patch**.
   - **Command Line (`xdelta3`):**
     ```bash
     xdelta3 -d -s "Gran Turismo 2 (Simulation Mode) (v1.1).bin" "GT2-Racecraft-v2.0.xdelta" "GT2 Racecraft.bin"
     ```
2. **Confirm the patched file SHA-1:**
   ```
   1770526a60265042254f82e3c4c6308763997767
   ```
3. **Set up the files:**
   - Name the patched file exactly: **`GT2 Racecraft.bin`**
   - Place it in the same folder as the included **`GT2 Racecraft.cue`**
4. **Apply DuckStation settings (Recommended):**
   - Copy the included **`RCDS-20001.ini`** into DuckStation's `gamesettings` folder. It automatically enables **8 MB RAM**, **16:9 widescreen**, **CPU overclock** (for smooth 12-car 60fps), and **PGXP** for Racecraft only without touching any other game.
   - *(Alternatively, open DuckStation -> right-click GT2 Racecraft -> Properties -> Console Settings -> enable **8MB RAM**, and set Display Aspect Ratio to **16:9**.)*
5. Load **`GT2 Racecraft.cue`** in DuckStation.

### Saves & Future Updates
- Start a **new save** for v2.0 (v2.0 expands the garage to 649 cars and adds the full unlocked upgrade / Drag Kit catalogue).
- Always keep the filename **`GT2 Racecraft.bin`** (Game ID `RCDS-20001`) for future v2.x updates so DuckStation keeps using the same memory card and carries your saves forward automatically.

---

## What's Inside v2.0

### 12-Car Racing & DuckStation Upgrades
- **12-car grids** across races, qualifying, results, and championships (double GT2's original 6-car limit).
- **Native 16:9 widescreen**, full-detail rival models, extended ~450 m draw distance, and 8 MB polygon buffers.
- **649-car Bigger Garage** with expanded memory-card save support.
- Dedicated Game ID (**`RCDS-20001`**) so DuckStation keeps separate settings and memory cards from vanilla GT2.
- Title attract demos disabled so the title screen stays clean when idle.

### 5 New Real-World Circuits
- **Spa-Francorchamps**
- **Monza**
- **Brands Hatch**
- **Nürburgring GP**
- **Suzuka**

All 5 circuits feature GT2-matched lighting and shading, trackside scenery, tuned 12-car AI lines, and TV/replay cameras, built directly into GT League, Special Events, and Quick Race.

### 4 New Playable Cars
- **BMW M5 (E39)** — BMW dealer, night-only OEM warm-amber angel eyes, true-colour `///M5` badge, OEM outer-chamber brake lamps + 3rd high-mount window strip, quad exhausts.
- **Lamborghini Diablo SV** — dedicated Lamborghini dealership in West City, authentic V12 engine audio, custom rear grille and round tail lamps.
- **Nissan GT-R (R35)**
- **Porsche 911 Carrera (993)** — working deployable rear spoiler and custom showroom title art.

### Drag Racing (Replaces Machine Test)
- **8-car side-by-side drag strips** across **1/4 Mile**, **1 Mile**, and **2 Miles**.
- Rivals are automatically matched to your car's real power-to-weight ratio — from stock street cars to 2,600+ hp builds.
- Live top-left split-time tower, own-lane AI, tall high-power rival gearboxes, and post-finish drag-chute braking so even 400+ mph cars decelerate cleanly inside the run-off.

### Quick Race
- New **QUICK RACE** pin on the GT Mode map (next to License).
- Pick **My Car** or **Mystery Car**, then **Sensible** or **Surprise Me** for instant matched single races with power-scaled prizes.

### Tune Shop, Swap Shop & Drag Kits
- **TUNE SHOP** right on the GT Mode map — upgrade any car in one place without visiting individual dealers.
- **SWAP SHOP** inside the Tune Shop: engine swaps (`RB26`, `V8`, `V12`, and more) and drivetrain swaps (`RWD`, `4WD`, `FWD`).
- **DRAG KIT** (`1000 hp`, `1500 hp`, `2000 hp`, `Unlimited`) and **AERO KIT** (low-drag body with adjustable downforce) in *Tune Parts -> Turbo*.
- Unlocked upgrades on every car (NA Tune 1–3, Turbo 1–4, Intercooler 1–2).
- Dealer horsepower and torque figures match real garage output across all cars.
- Used-car lots refresh after every single race (instead of every 10 days).

### Audio & Soundtrack
- **GT4 Spec II engine and exhaust audio** across the entire car roster, plus per-car turbo whistle, supercharger whine, and blow-off valves.
- Improved tyre and braking squeal (including audible rival braking squeal).
- **Original GT2 soundtrack** preserved with a new **non-repeating race BGM shuffle** so all 6 race songs mix properly instead of repeating the same track over and over.

### Racing, Qualifying & AI
- **Human-like AI:** rivals give room, hold their lines, slipstream realistically, avoid rear-ending, make natural mistakes, and rescue themselves if pinned against a wall.
- **Fair racing:** no invisible rival speed boost, realistic slipstream, equal damage rules for player and rivals.
- **F1-style 3-lap Qualifying** with live timing tower and grid starts.
- Weight-based collisions and impact-scaled damage with on-screen health bar.
- **234 reworked events** (Mirror Cups, Head-to-Head Duels, Reverse layouts, shortened Endurance races, 4-car randomised prize pools, colour-coded event rows).

### In-Game Pop-Up Menu (Tap `SELECT` on any screen)
| Option | Values | Notes |
|---|---|---|
| **Rivals** | `2` – `12` | Default 12 (drag strips cap at 8 lanes) |
| **Qualifying** | `ON` / `OFF` | F1-style 3-lap qualifying before races |
| **Force Field** | `ON` / `OFF` | Hold `L2` in race |
| **Boost** | `ON` / `OFF` | Hold `R2` in race |
| **Damage** | `ON` / `OFF` | Impact-scaled mechanical damage |
| **Unlimited Money** | `ON` / `OFF` | Reversible; saves always keep your real balance |
| **All Licences** | `ON` / `OFF` | Unlocks events; saves keep your real licence results |
| **Course Map** | `ON` / `OFF` | Toggle race minimap |
| **Speedometer** | `ON` / `OFF` | Toggle rev dial, speed, gear & health bar |
| **Laps and Times** | `ON` / `OFF` | Toggle lap counter, position & split times |
| **Difficulty** | `EASY` / `MEDIUM` / `HARD` / `PRO` | Applies to both GT League & Quick Race |
| **Laps** | `EVENT` or `1`–`99` | Override lap count for standard races |

---

## Troubleshooting

- **"Checksum mismatch" / patch fails:** Your base file is not the exact USA Simulation Mode v1.1 disc (`SCUS-94488`, SHA-1 `5bd38f406bc9374335ce9f0e13b546acd64164d3`). Patch a fresh, unmodified copy.
- **Black screen or crash on boot:** Ensure **8 MB RAM** is enabled in DuckStation (copy `RCDS-20001.ini` to DuckStation's `gamesettings` folder, or turn on *Enable 8MB RAM* in Game Properties -> Console Settings).
- **Won't load from `.cue`:** Confirm the patched file SHA-1 is `1770526a60265042254f82e3c4c6308763997767` and that it is named `GT2 Racecraft.bin` next to `GT2 Racecraft.cue`.

---

## Credits

- **Adenissimo** (*Adenchik* in online games) — Racecraft design, tuning, cars, tracks, audio, and testing.
- **xdelta** (Joshua MacDonald), **Delta Patcher**, **MultiPatch** — patching tools.
- ### 3D Car Models
- **Lamborghini Diablo SV** — adapted for GT2 from ["Lamborghini Diablo [GT2/PSX Style]"](https://sketchfab.com/3d-models/lamborghini-diablo-gt2psx-style-3dddcbac0eda4e2c824a53f24245cbcf) by [Samuel M. Liberato](https://sketchfab.com/SMLiberato), licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
- **Porsche 911 Carrera (993)** — adapted for GT2 from ["Porsche 911 Carrera (993) [GT2/PSX Style]"](https://sketchfab.com/3d-models/porsche-911-carrera-993-gt2psx-style-c44881b9cc6f4e3886b0b1e56c57870f) by [Samuel M. Liberato](https://sketchfab.com/SMLiberato), licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).
- **BMW M5 (E39)** — adapted for GT2 from ["BMW M5 (E39) [GT2/PSX Style]"](https://sketchfab.com/3d-models/bmw-m5-e39-gt2psx-style-59ea3ead89784ec3baa3437ce0093308) by [Samuel M. Liberato](https://sketchfab.com/SMLiberato), licensed under [CC-BY-NC-ND-4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
- **Nissan GT-R (R35)** — adapted for GT2 from ["Nissan GT-R (PS1 Low-Poly)"](https://sketchfab.com/3d-models/nissan-gt-r-ps1-low-poly-d1f8a458410c410284be5f152a76eba0) by [Evgeniy](https://sketchfab.com/evgeniyy), licensed under [CC-BY-NC-4.0](https://creativecommons.org/licenses/by-nc/4.0/).

## Disclaimer

This is an unofficial, free fan modification. It is not affiliated with or endorsed by Sony Interactive Entertainment or Polyphony Digital. No game data is included: you need your own legally owned copy of Gran Turismo 2. Please do not ask for or share copyrighted game files.
