# STARSLING — One-Button Orbital Physics

> **Minimalist Hack Submission** | **Track:** One Button Wonder *(also meets The 100KB Club & Offline Survivor)*  
> **Total Size:** `36,942 bytes` (`36.08 KB`) • **Files:** `1` (`index.html`) • **External Dependencies:** `0` • **Offline Ready:** `100%`

**Play Live:** `https://<your-github-username>.github.io/<your-repo-name>/`

---

## Overview

**STARSLING** is a minimalist deep-space orbital slingshot game built in a single, zero-dependency HTML5 file. Hold one button to lock a gravitational tether onto nearby pulsars, build angular momentum, and release to fling tangentially across the cosmos.

## Controls

Entirely playable with **one button**:
- **Hold** `Spacebar`, `Left Click`, or `Touch` — Tether onto the nearest gravity anchor in range (supports input buffering if held early).
- **Release** — Snap the tether and slingshot along the dashed tangent aim vector.

## Gameplay Mechanics

| Anchor / Element | Behavior |
| :--- | :--- |
| **Cyan Pulsar** | Steady circular orbit with balanced release speed. |
| **Amber Booster** | Faster spin, hyper-velocity slingshot boost, micro-hitstop, and double anchor points. |
| **Crimson Unstable** | Overloads and detonates if held too long (~1.75s) — release quickly! |
| **Stardust Shards** | Floating golden collectibles placed along rewarding slingshot arcs (`+25 × Combo`). |
| **Energy Rails** | Soft left/right walls that reflect your probe for bank-shots instead of instant death. |
| **Daily Seed Mode** | Deterministic daily course generated via Mulberry32 PRNG from `YYYYMMDD`. |

## Technical Highlights

- **Single-File Footprint (`36.08 KB`):** HTML, CSS, Canvas 2D renderer, orbital physics, particle engine, and procedural audio all live in `index.html`.
- **Natural Spin Preservation:** Uses the 2D cross product of radius and velocity (`rx * vy - ry * vx`) so the probe always enters orbit smoothly without reversing direction.
- **Procedural Web Audio:** Zero `.mp3` or `.wav` files — all tether hums, pentatonic combo chimes, Stardust arpeggios, wall bounces, and crash effects are synthesized in real time via `AudioContext`.
- **100% Offline:** Zero CDNs, zero external fonts, zero images, zero network requests.

## Run Locally & Verify File Size

No build step or server required:

```bash
# Clone the repo
git clone [https://github.com/](https://github.com/)<your-github-username>/<your-repo-name>.git
cd <your-repo-name>

# Verify single-file size (under 100 KB)
wc -c index.html
