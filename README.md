# ⚡ Spellcaster AR

**Turn your hands into magic — live on your webcam, in the browser, no install.**

Open your palm and a rotating arcane shield snaps onto it. Pinch to charge a plasma orb — let go to detonate it, or *throw it with a flick* and watch it streak across the screen. Point a finger to fire a laser. Open both palms and lightning arcs between your hands. Clap for a screen-shaking thunderblast.

**▶ Try it right now:** https://pratikb1234.github.io/spellcaster-ar/ *(allow the camera when asked)*

Everything runs locally in your browser. Nothing is recorded, nothing is uploaded.

## The spells

| Gesture | Effect |
|---|---|
| ✋ Open palm | Rotating arcane shield (rune ring, ticks, hexagram, sparks) |
| 🤏 Pinch + hold | Charge a plasma orb — watch the meter fill to **CHARGED** |
| 🤏→✋ Release while still | Detonate in place (bigger charge = bigger boom) |
| 🤏→💨 Release while flicking | **Throw a fireball** — it flies with your hand's speed and direction |
| ✋ vs 🔥 | Shields **block** incoming fireballs — throw with one hand, block with the other (works with two people!) |
| 👉 Point (index only) | Continuous laser beam from your fingertip to the screen edge |
| ✋✋ Both palms open | Lightning arcs between your hands |
| 👏 Clap | Thunderblast — mega detonation + screen shake |
| ✊ Fist | Power aura with rising embers |
| Keys | `1/2/3` palettes (Arcane/Tech/Storm) · `H` wireframe · `F` fullscreen |

## Run it locally

Any static file server works (the camera API needs `localhost` or `https`, so double-clicking the file won't work):

```bash
git clone https://github.com/pratikb1234/spellcaster-ar.git
cd spellcaster-ar
python3 -m http.server 8000
# open http://localhost:8000
```

No build step. No dependencies to install. It even works **offline** — the hand-tracking AI model is bundled in `vendor/`.

Add `?demo` to the URL for a no-camera choreographed demo, or `?cpu` to force CPU hand-tracking if your GPU misbehaves.

## How it works

The whole app is **one file — [`index.html`](index.html)** (~900 lines). Read it top to bottom:

1. **Camera** — `getUserMedia` puts your webcam in a full-screen mirrored `<video>`.
2. **Hand tracking** — [MediaPipe HandLandmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) (bundled in `vendor/`, Apache-2.0) finds **21 3D landmarks per hand**, every frame, up to 2 hands.
3. **Gesture parsing** (`updateHands`) — pure geometry on those 21 points: a *pinch* is thumb-tip near index-tip; an *open palm* is ≥4 fingers whose tips are farther from the wrist than their middle joints; a *fist* is zero; a *finger gun* is index-only; a *clap* is two palms closing fast.
4. **Effects** — everything you see is drawn on a single transparent `<canvas>` over the video with additive (`lighter`) compositing: glow = radial gradients, lightning = jagged random paths in 3 stroke passes, shields = rotating rings/runes/polygons, physics = ~50 lines of particle updates.

No frameworks, no build tools, no WebGL — just the canvas 2D API, so every effect is hackable with high-school math.

## Make it yours 🧪

This repo is meant as a **base to build on**. Clone it, open the folder in an AI coding IDE — [Antigravity](https://antigravity.google/), Cursor, [Claude Code](https://claude.com/claude-code), whatever you use — and start asking for changes. Because it's one self-contained file, AI agents handle it really well.

Starter challenges, easiest first:

**Level 1 — tweak numbers**
- Make the shields twice as big, or blood-red
- Make fireballs faster / gravity-affected (arc like a real throw)
- Add a 4th color palette (find `THEMES`)

**Level 2 — new effects on existing gestures**
- Thumbs-up 👍 spawns confetti
- Fist that *punches forward fast* fires a shockwave
- Two finger-guns at once = crossfire lasers

**Level 3 — new mechanics**
- Fireballs bounce off screen edges instead of exploding
- A score counter: +10 every fireball you block with a shield
- Sound effects with the Web Audio API (charge hum, zap, boom)
- Health bars: two players, hits on your half of the screen cost HP

**Level 4 — go further**
- Face tracking too (MediaPipe FaceLandmarker) — laser eyes 👀
- Record a clip with `MediaRecorder` and a "share" button
- Multiplayer over WebRTC: cast spells at a friend's video feed

## Repo map

```
index.html                  ← the entire app (read this!)
vendor/mediapipe-tasks/     ← bundled hand-tracking AI (Google MediaPipe, Apache-2.0)
  vision_bundle.mjs         ← MediaPipe tasks-vision library
  hand_landmarker.task      ← the neural network (7.8 MB, float16)
  wasm/                     ← WebAssembly runtime (SIMD + fallback)
```

## License

MIT — do whatever you like, credit appreciated. Bundled MediaPipe files are © Google, [Apache-2.0](https://github.com/google-ai-edge/mediapipe/blob/master/LICENSE).

---

Built at **Bits & Studios** as a one-evening demo of what browser AI + canvas can do. Now go make something cooler than we did.
