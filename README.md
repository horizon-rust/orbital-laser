<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/branding/orbital-laser-logo-dark.svg">
    <img alt="Orbital Laser" width="640" src="docs/branding/orbital-laser-logo-light.svg">
  </picture>
</p>

# Orbital Laser

**Call down six distinct orbital strikes — from a plasma beam to a kilometre-long crashing mothership — with custom WGSL shaders, synthesized audio, and real crater carving.**
A WebAssembly mod for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.4.1 in Rust).

<p align="center">
  <a href="https://github.com/horizon-rust/orbital-laser/releases/latest"><b>Download</b></a>
  &nbsp;·&nbsp;
  <a href="#installing"><b>Installing</b></a>
  &nbsp;·&nbsp;
  <a href="#usage-controls--commands"><b>Usage</b></a>
  &nbsp;·&nbsp;
  <a href="#building-from-source"><b>Building from source</b></a>
</p>

<p align="center">
  <a href="https://github.com/horizon-rust/orbital-laser/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/horizon-rust/orbital-laser"></a>
  <a href="https://github.com/Stink-O/horizon/tree/mod-api-input-ui-render-world"><img alt="Horizon mod API: input, ui, render, world" src="https://img.shields.io/badge/Horizon%20mod-input%20%C2%B7%20ui%20%C2%B7%20render%20%C2%B7%20world-62b47a"></a>
  <img alt="Tested on Linux" src="https://img.shields.io/badge/tested%20on-Linux-informational">
  <img alt="Rust WebAssembly" src="https://img.shields.io/badge/Rust-WebAssembly-b7410e?logo=rust&logoColor=white">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p align="center">
  <img alt="The Mothership: a vast dark metal ship lit with green seams over the land, its green beam striking the ground" width="720" src="docs/11-mothership.jpg">
</p>

> [!WARNING]
> **Strikes are destructive and permanent.** Plasma, Godly, and Black Hole carve ~60-block craters and shafts to bedrock; Meteor Storm devastates ~125 blocks with rubble out to 250; Mothership cuts a 100-block molten trench; Downfall buries a kilometre-long wreck and crushes terrain under its hull before its black hole engine ruptures. **Back up your world** or toggle terrain damage off in the wheel (or `/orbital terrain off`) before firing.

> [!IMPORTANT]
> **Requires the Orbital Laser Horizon build.** This mod uses four experimental mod capabilities (`input`, `ui`, `render`, `world`) implemented in the [Stink-O/horizon (`mod-api-input-ui-render-world`)](https://github.com/Stink-O/horizon/tree/mod-api-input-ui-render-world) fork (pre-built Linux x86-64 binaries on its [releases](https://github.com/Stink-O/horizon/releases)). Stock Horizon cannot load the WebAssembly mod until those capabilities land upstream. Developed and tested on Linux; Windows and macOS are untested.

| The laser wheel | Plasma | What Godly leaves behind |
|---|---|---|
| ![The laser wheel: Plasma and Godly segments round a terrain-damage switch](docs/05-wheel.jpg) | ![A plasma beam with forked lightning, a shockwave ring and a molten crater](docs/02-impact.jpg) | ![A quartz and gold crater with a golden sigil, quartz pillars and floating islands of rock](docs/07-godly-aftermath.jpg) |

| Meteor Storm | The extinction impact | What it leaves |
|---|---|---|
| ![Meteors streaking down through the sky and landing across the land in flashes of light](docs/08-meteor-storm.jpg) | ![The big impact: a fireball tearing open with burning ejecta thrown out every way](docs/09-meteor-impact.jpg) | ![A huge glowing crater rimmed with fire in charred land](docs/10-meteor-crater.jpg) |

| Mothership | Its underside | Downfall |
|---|---|---|
| ![A vast dark metal ship lit with green seams hanging over the land, its green beam striking the ground](docs/11-mothership.jpg) | ![Looking up at the ship's underside: plated decks, green-lit seams, window lights and the beam's emitter](docs/12-mothership-underside.jpg) | ![The Downfall: the burning ship ploughing into a mountain, earth flung up along its sides, smoke trailing behind](docs/15-downfall-crash.jpg) |

## Features

- **Six orbital strikes**, selectable from a two-page in-game wheel:
  - **Plasma** — converging red designator, forked-lightning beam, rising 3D fireball and mushroom cloud, obsidian/black-glass/magma crater, fires, and scattered rubble.
  - **Godly** — golden ground sigil, parting clouds, calm light pillar with halo rings and wings, quartz/calcite/gold crater, six quartz pillars, blooming flowers, floating rock islands, and nearby player healing.
  - **Black Hole** — ray-marched gravitational lensing (Einstein ring) and spinning accretion disk, polar jets to bedrock, 160 torn blocks orbiting and stretching into the horizon, sculk/black-concrete spiral arms, and a suspended rock ring on evaporation.
  - **Meteor Storm** — 72 incoming meteors carving craters across 120 blocks, followed by a hill-sized extinction impact, ~125-block rimmed crater, lava melt sheet, charred land out to 135 blocks, and ejecta out to 250.
  - **Mothership** — a kilometre-long dark-metal ship dropping out of hyperspace up to 1000 blocks away (aimable over Horizon's LOD terrain), drilling to bedrock and sweeping a 100-block molten trench. Configurable approach direction, arrival style, and hull colour.
  - **Downfall** — the Mothership intercepted by a meteor while charging; roof turrets fire back before the crippled ship crashes downrange, ploughs and buries itself half its height, and its black hole engine ruptures to swallow the wreck.
- **Depth-aware 3D post-processing**: effects are traced against the depth buffer and world-space geometry so beams, ships, and fireballs sit behind hills in true perspective.
- **Real camera shake & custom synthesized audio**: distance-delayed shockwave jolts and procedurally synthesized sound effects with zero chat spam.
- **Quality-of-life controls**: creative flight speed multiplier (`1x`–`1000x`), terrain-damage toggle, HUD/message switches, and `/orbital skip SECONDS` for previewing moments.

For version-by-version history, see [`docs/releases/`](docs/releases/).

## Installing

### 1. Get the Orbital Laser build of Horizon

Download `horizon-orbital-linux-x86_64.tar.gz` from [Stink-O/horizon releases](https://github.com/Stink-O/horizon/releases) and unpack it to `~/horizon-orbital` (or build that fork from source on other platforms).

Prepare resources once from your own copy of Minecraft: Java Edition 26.4.1 (or point `HORIZON_RESOURCES` at an existing Horizon checkout's `.local/horizon-client/26.4.1`):

```sh
cd ~/horizon-orbital
./horizon-prepare --prepare --server-jar PATH/TO/server.jar
./horizon-prepare sounds
```

### 2. Install the mod

- **From Releases (recommended):** download the latest release archive from [horizon-rust/orbital-laser releases](https://github.com/horizon-rust/orbital-laser/releases/latest), unzip it, and with the game closed run:

  ```sh
  python3 install.py
  ```

  This installs the mod into `$HORIZON_HOME/horizon-mods/orbital` (default `~/.local/share/horizon/horizon-mods/orbital`) and enables `mod.orbital:true` in `horizon-mods.txt`.
- **Manual `.hmod` / Horizon Launcher:** once the required `input`, `ui`, `render`, and `world` capabilities are available in upstream Horizon, `.hmod` packages can be installed via the **Horizon Launcher** ([playhorizon.dev/mods](https://playhorizon.dev/mods)) or placed directly into your instance's `horizon-mods/` folder with `mod.orbital:true` in `horizon-mods.txt`.

### 3. Launch and play

```sh
./play.sh                 # Creative test world (OrbitalTest)
./play.sh MyWorld         # Existing world (back it up first)
```

In-game, run `/orbital give` to receive the **Orbital Laser Designator** and **Orbital Remote**.

> [!TIP]
> Using a coding agent? See [AGENTS.md](AGENTS.md) for concise setup and verification instructions.

## Usage, Controls & Commands

1. Run **`/orbital give`** to get the **Orbital Laser Designator** and **Orbital Remote**.
2. **Select a laser**: right-click the **Orbital Remote** or press **R** (rebindable under **Options > Controls > Key Binds > Orbital Laser**) to open the laser wheel. Turn pages with the arrows, tabs, or right-click; toggle terrain damage in the centre; adjust creative flight speed via the **FLY SPEED** bar/input.
3. **Fire**: aim the **Orbital Laser Designator** (up to 200 blocks, or 1000 blocks for Mothership/Downfall with **LOD Distance** enabled) and **hold right-click** for under a second.

One strike runs at a time (~26 s for Plasma/Godly/Black Hole, ~38 s for Meteor Storm, ~34 s for Mothership, ~64 s for Downfall).

### Commands

| Command | Description |
|---|---|
| `/orbital give` | Give the Orbital Laser Designator and Orbital Remote |
| `/orbital wheel` | Open the laser wheel |
| `/orbital plasma\|godly\|blackhole\|meteor\|mothership\|downfall` | Load a specific laser |
| `/orbital approach ahead\|behind\|left\|right\|overhead` | Set ship approach direction (Mothership / Downfall) |
| `/orbital arrival snap\|unfold\|warp` | Set ship arrival style (Mothership / Downfall) |
| `/orbital colour\|color green\|red\|amber\|blue\|violet\|white` | Set ship lighting colour |
| `/orbital terrain on\|off` | Toggle real terrain destruction |
| `/orbital messages on\|off` | Toggle strike hotbar messages (also wheel **MESSAGES** switch) |
| `/orbital hud on\|off` | Toggle top-right status panel (also wheel **PANEL** switch) |
| `/orbital flyspeed N\|reset` | Set creative flight speed multiplier (`0`–`1000x`) or reset |
| `/orbital skip SECONDS` | Start the next strike at `SECONDS` (requires terrain damage off) |

### Troubleshooting

- **Items do nothing / no `/orbital` command**: you are running stock Horizon instead of `./play.sh` (check **Options > Mods** for status).
- **`play.sh` cannot find Horizon or resources**: set `HORIZON_ORBITAL` and `HORIZON_RESOURCES`.
- **`NO TARGET IN RANGE`**: target is sky, unloaded chunks, or past 200 blocks (1000 for Mothership/Downfall with **LOD Distance** on).
- **`STRIKE IN PROGRESS`**: wait for the active strike to finish.

## Building from source

Install `cargo-horizon-mod` from the Orbital Laser Horizon fork and add the WebAssembly target:

```sh
cargo install --git https://github.com/Stink-O/horizon --branch mod-api-input-ui-render-world cargo-horizon-mod
rustup target add wasm32-unknown-unknown
```

Build, validate shaders, and preview strikes offscreen:

```sh
python3 tools/build_mod.py                    # Build mod.wasm + assets into dist/orbital
python3 tools/build_mod.py --install ~/.local/share/horizon
tools/check-shader.sh                         # Validate both WGSL post passes
python3 tools/preview.py downfall 14 30 45    # Offscreen GPU contact sheet (dist/preview/downfall.jpg)
python3 tools/synth_sounds.py                 # Regenerate synthesized sounds
python3 tools/make_item_textures.py           # Regenerate item & wheel textures
```

### Architecture & layout

- `mod/` — Rust (`wasm32-unknown-unknown`) mod crate (`src/lib.rs`, `src/lasers.rs`, `src/strike.rs`, `src/wheel.rs`), WGSL post passes (`shaders/strike.wgsl`, `shaders/downfall.wgsl`), and `horizon-mod.toml` (API `0.2`, capabilities `registries`, `game-read`, `hud`, `storage`, `input`, `ui`, `render`, `world`).
- `orbital-laser-mod/` & `orbital-sounds/` — item declarations, models, textures, and synthesized audio.
- `orbital-laser-shader/`, `strike.py`, `themes.py` — legacy 0.1 setup (`install.py --legacy`).

See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidelines and open areas.

## License & Links

Licensed under the [MIT License](LICENSE); third-party notices are in [NOTICE](NOTICE). Built on [Horizon](https://github.com/horizon-rust/horizon) (MIT). Not affiliated with Mojang Studios or Microsoft; contains no Minecraft code, textures, or sounds.

- [Horizon Website](https://playhorizon.dev)
- [Horizon Mods Registry](https://playhorizon.dev/mods)
- [Horizon on GitHub](https://github.com/horizon-rust/horizon)
- [Orbital Laser Releases](https://github.com/horizon-rust/orbital-laser/releases)
