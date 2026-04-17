Hello world

- [ims-Arial-repo](https://github.com/RuijiaHu/ims-2026-Arial)

# **Week 1**


# **Week 4** - Final Project Proposal — Constellation of Selves

## What I'm building

A multi-user interactive installation built on p5.js.

A large shared canvas displays a living constellation of soft-body stars — one per participant. Each star is independently physics-driven: it wanders on its own using Perlin noise, wobbles and deforms as it moves, and shifts color based on its acceleration.

The twist is the entry point. Anyone in front of the screen can scan a QR code by their phone, and **customize their own star** before it ever appears on the main canvas:

- pick a base color (or a gradient between two colors)
- set the size
- type a name that floats inside the star, rendered in a display font
- ...

Once they hit **Done**, their star syncs to the shared sketch in real time and joins the constellation.

---

## Sources

- Base sketch: [p5.js Soft Body example](https://p5js.org/examples/math-and-physics-soft-body/) — original by Ira Greenberg, revised by Darren Kessner, licensed CC BY-NC-SA 4.0
- Auto-wander extension: built on top of the base sketch this week (Perlin noise target point + mouse takeover logic)
- Real-time sync: lightweight WebSocket server, or any other recommended method, not really sure how
- Mobile UI: plain HTML/CSS form served from the same host, no framework needed

---

## Progress / Plans / Problems

### Progress

- Got the base soft-body star running and understood the physics (springing, damping, organicConstant)
- Added a Perlin noise auto-wander system so the star moves on its own without mouse input
- Added mouse-takeover logic: real mouse movement overrides auto-wander, then resumes after 3 seconds of idle
- Annotated the original source code with questions and observations as part of the learning process

### Plans

| Week | Goal |
|------|------|
| Week 1 | Spawn multiple stars on the canvas; each star holds its own independent physics state and noise offset; change the ml5 setting into showing the human body rig??(don't know if its called like that, but it shows the lines) |
| Week 2 | Build the mobile customization page (color picker, size slider, name input + font choice); wire up Firebase so star data syncs to the main sketch in real time |
| Week 3 | Polish the constellation visuals; handle edge cases (too many stars, overlap); test the full QR code flow end-to-end with real users |

### Problems

- **Multi-star architecture**: the current code uses global variables for a single star — need to refactor into a `Star` class so each instance carries its own state
- **Real-time sync**: comparing different methods and choose which to achieve
- **Name inside a curved shape**: clipping text inside a wobbly `curveVertex` shape will need some canvas masking work
- **Mobile layout**: the customization UI needs to feel natural on a small screen