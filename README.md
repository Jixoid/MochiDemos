# Mochi Demos

Official showcase demos built with the **Mochi Engine** (Vulkan 1.3 PBR renderer, Baryon physics, CPAL 3D audio, and native compiled **QW** scripting).

Other languages: [tr](README.tr.md)

---

## Demos

### 1. `corridor_loop/` — **Corridor Loop**

![Corridor Loop](images/CorridorLoop.png)
*Corridor Loop — Clustered Forward PBR lighting, TAA, and atmospheric anomaly-loop gameplay.*

An atmospheric first-person psychological anomaly-loop demo set in a dimly lit multi-room house.
- **Engine Features:** Clustered Forward PBR lighting, Cascaded Shadow Maps, dynamic flickering lights, TAA anti-aliasing, spatial ambient/SFX audio, and stateful 16-anomaly loop logic written in QW.
- **Controls:**
  - `WASD` — Move (`Shift` to sprint)
  - `Mouse` — Look (`Tab` / `Esc` to toggle cursor lock)
  - `F` — Toggle flashlight
  - `R` — Reset position
- **Goal:** Explore the house and spot anomalies. Proceed through the far door if everything is normal; turn back to the entrance if you spot an anomaly. Reach Floor 8 to escape.
- **Assets:** 100% CC0 1.0 Public Domain ([corridor_loop/CREDITS.md](corridor_loop/CREDITS.md)).

---

### 2. `overdrive_arena/` — **Overdrive Arena**

![Overdrive Arena](images/OverdriveArena.png)
*Overdrive Arena — 20×20 morphing neon grid, GPU skeletal animation, CCD ballistics, and 2D HUD overlay.*

A fast-paced movement FPS & endless wave arena on a **20×20 morphing neon grid** (400 kinematic pillars).
- **Engine Features:** Kinematic capsule collide-and-slide controller (`sweep_capsule`), CCD high-velocity ballistic projectiles (`use_ccd`), GPU skeletal skinning & animation playback, 2D HUD overlay pass (crosshair, vitals, stamina, style meter, wave banner), hitstop & time scaling, and 3D positional audio.
- **Controls:**
  - `WASD` — Move & Air Strafe
  - `Space` — Jump / Wall Jump (up to 3×) / Slam Storage Jump
  - `Shift` — Dash (with i-frames)
  - `Ctrl` / `C` — Slide (ground) / Ground Slam (air)
  - `1` / `2` / `3` / `Q` / `Scroll` — Switch weapons (Revolver / Shotgun / Full-Auto SMG)
  - `LMB` — Primary Fire | `RMB` — Alt Fire (Ricochet Coin / Core Eject / Overheat Burst)
  - `F` — Parry enemy orbs / Projectile Boost shotgun pellets
- **Assets:** 100% CC0 1.0 Public Domain & original procedural assets ([overdrive_arena/CREDITS.md](overdrive_arena/CREDITS.md)).

---

## Getting Started

From your **Mochi** engine repository:

```bash
# Run Corridor Loop
cargo run -p mochi_cli -- debug path/to/MochiDemos/corridor_loop

# Run Overdrive Arena
cargo run -p mochi_cli -- debug path/to/MochiDemos/overdrive_arena
```

Or pack and run as a standalone `.mpak` archive:

```bash
cargo run -p mochi_cli -- pack path/to/MochiDemos/overdrive_arena -o overdrive_arena.mpak
cargo run -p mochi_cli -- run overdrive_arena.mpak
```

---

## License

All third-party 3D models, textures, and audio assets are licensed under **CC0 1.0 Universal (Public Domain)** — see each demo's `CREDITS.md` for full attribution.

Copyright (c) 2025-2026 Kadir Aydın.

---

## QAOS

Built with ❤️ by the open-source community.
