Hello world

- [ims-Arial-repo](https://github.com/RuijiaHu/ims-2026-Arial)

# **Week 1**
[ims01-Arial](https://editor.p5js.org/rh3900/sketches/Qatyqx96k)

# **Week 2**
[ims02-Arial](https://editor.p5js.org/rh3900/sketches/ZxzGdEvlx)

# **Week 3**
[ims03-Arial](https://editor.p5js.org/rh3900/sketches/25k0XH6sn)
## What changed from last week

Last week's sketch had a single star controlled by global variables and a mouse/auto-wander toggle. This version refactors everything into a `Star` class and scales up to 500 independently moving stars, plus adds webcam-based person detection so stars avoid whoever is standing in front of the screen.

---

## Structural changes

### Refactoring into a class

The biggest change was turning all the global physics variables into a `Star` class. Previously `centerX`, `centerY`, `accelX`, `accelY`, `nodeX[]`, etc. all lived at the top level — fine for one star, impossible for many. Each `Star` instance now owns all of its own state:

- its own `noiseOffsetX` / `noiseOffsetY` (initialized with `random(10000)` so no two stars follow the same path)
- its own `noiseSpeed` (randomized per mini star so they don't clump)
- its own `springing` value (randomized between `0.0005` and `0.0015` for mini stars)
- its own fixed `starColor` assigned at birth from a random hue

The main star is `new Star(width/2, height/2, 45, false)`. Mini stars are `new Star(randomX, randomY, random(15,30), true)`. The `isMini` flag controls which behaviors apply.

### Timed spawning cycle

Mini stars don't all appear at once. One star is added every `INTERVAL = 40` seconds up to `MAX_STARS = 500`. The timing is driven by `millis()`:

```js
let needed = min(floor(elapsed / INTERVAL), MAX_STARS);
while (miniStars.length < needed) {
  miniStars.push(new Star(...));
}
```

Once all 500 stars have appeared and one more interval passes, everything resets: `miniStars = []` and `cycleStart = millis()`. The full cycle takes about 5.5 hours.

---

## New features

### Background shifts with time of day

```js
let bgB = map(hour(), 0, 23, 5, 20);
background(240, 30, bgB, 50);
```

The brightness of the background darkens at night and brightens midday. Subtle but changes the mood of the piece over a full day.

### Person detection and avoidance

Used `ml5.bodyPose` with MoveNet. Each frame, `updatePersonCircle()` filters keypoints above `0.3` confidence, averages them into a center point, and finds the radius as the distance to the furthest keypoint plus 40px of padding.

`getTargetAvoidingCircle()` checks if a star's next wander target falls inside that circle. If it does, it pushes the target outward to just past the circle edge along the same angle:

```js
let angle = atan2(t.y - circle.cy, t.x - circle.cx);
t.x = circle.cx + cos(angle) * (circle.r + push);
t.y = circle.cy + sin(angle) * (circle.r + push);
```

Stars still follow their own Perlin noise path — they just can't wander into the person's space.

---

## Difficulties

**Stars clumping at the same spot.** When I first tested multiple stars they all wandered toward the same area because noise with the same seed produces the same path. Fixed by initializing `noiseOffsetX` and `noiseOffsetY` with `random(10000)` in the constructor so every star starts at a different position in the noise field.

**Breathing all out of sync.** I first tried driving the breathing with `frameCount` per star, which meant every star was at a different phase. Switching to the real clock (`minute() + second() / 60.0`) made them all breathe together, which felt much more intentional.

**Testing pose avoidance without standing in front of the camera constantly.** Added a keyboard shortcut: pressing `S` instantly spawns all 500 stars and rewinds `cycleStart` so the timer behaves correctly. Made it much easier to check that the avoidance logic worked at scale.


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
| Week 1 | Spawn multiple stars on the canvas; each star holds its own independent physics state and noise offset; change the ml5 setting into showing the human body rig??(don't know if its called like that, but it shows the lines), and the interactable effects |
| Week 2 | Build the mobile customization page (color picker, size slider, name input + font choice); wire up Firebase so star data syncs to the main sketch in real time |
| Week 3 | Polish the constellation visuals; handle edge cases (too many stars, overlap); test the full QR code flow end-to-end with real users |

### Problems

- **Multi-star architecture**: the current code uses global variables for a single star — need to refactor into a `Star` class so each instance carries its own state
- **Real-time sync**: comparing different methods and choose which to achieve
- **Name inside a curved shape**: clipping text inside a wobbly `curveVertex` shape will need some canvas masking work
- **Mobile layout**: the customization UI needs to feel natural on a small screen


# Week 5 Progress

## [What I built](https://editor.p5js.org/rh3900/full/FX6jLbgeU)

Starting from last week's single soft-body star with Perlin noise auto-wander, I expanded the sketch into a full interactive installation that responds to a person's body and hands in real time.

---

## 1. Simultaneous both body and hand detection with ml5.js

I ran two ml5 models at the same time in the same sketch:

- **`ml5.bodyPose`** using the MoveNet backend, which detects 17 body keypoints (shoulders, elbows, wrists, hips, knees, etc.)
- **`ml5.handPose`** which detects 21 keypoints per hand, covering every finger joint down to the fingertip

Both models share the same hidden webcam feed (`video.size(640, 480)`, `video.hide()`). Each model gets its own callback and writes into its own array (`poses` and `hands`), so they run independently without blocking each other.

One technical challenge here was coordinate mapping. The video is `640×480` but the canvas fills the full window, so every keypoint has to be scaled with `scaleX = width / video.width` and `scaleY = height / video.height`. The horizontal axis also needs to be mirrored (`video.width - kp.x`) so the skeleton matches the person's actual left and right on screen. Hand keypoints don't have a confidence score the way body keypoints do, so they use all 21 points directly without filtering.

---

## 2. Interactions

### a.Stars orbit your body and you can play with them

Body and hand keypoints are merged every frame into a single `repulsePoints` array. Inside the `Star` class, after the spring physics runs, each star checks its distance to every repulse point. If it's within **120px**, a force is applied directly to its acceleration pointing away from that keypoint, the closer it is, the stronger the push:

```js
let force = map(d, 0, repulseRadius, maxForce, 0);
let a = atan2(this.centerY - kp.cy, this.centerX - kp.cx);
this.accelX += cos(a) * force;
this.accelY += sin(a) * force;
```

Because the force is added to acceleration (not position), and damping brings acceleration back toward zero each frame, the stars don't just snap away — they drift and flow around the body's outline. Moving your arm quickly creates a wake, and holding a hand still lets stars settle into orbit around it.

### b.Cupped hands pull all stars into a ball

Every frame, `updateBallConstraint()` checks whether two hands are detected and their wrists are between **80–350px** apart. If they are, it creates a `ballConstraint` — a circle centered between the two wrists with radius proportional to the distance between them (`r = d * 0.3`).

When `ballConstraint` is active, two things happen simultaneously:

1. Every star's wander target switches from the full canvas to a point inside the constraint circle (computed with Perlin noise mapped to `[0, constraint.r]`), so the spring physics pulls them inward
2. The body/hand repulsion is **disabled** entirely, so nothing is pushing them away

The result is that stars rush in from all directions and compress into a living, wobbling ball between the palms. Slowly bringing the hands closer shrinks the ball radius and squeezes the stars tighter. Opening the hands drops `ballConstraint` back to null and the repulsion force turns back on — the stars scatter outward again.

# Week 6 Progress

## [What I built](https://[ruijiahu.github.io/ims-2026-Arial/ims05-Arial/index.html](https://ruijiahu.github.io/ims-2026-Arial/ims05-Arial/index.html)

This week I connected the installation to the outside world. Anyone in the room can now scan a QR code, open a mobile page on their phone, customize their own star, and watch it appear live on the main canvas.

---

## 1. Mobile customization page

Built a standalone `mobile.html` that works as a one-page form on any phone browser. It has five controls:

- **Name** — free text input; the page automatically extracts initials (e.g. "Ruijia Hu" → "RH") and displays them as a preview. The submit button stays disabled until at least one initial is detected.
- **Color** — a full color picker paired with a hue gradient slider. The two stay in sync: dragging the slider updates the color picker, and picking a color from the wheel syncs the hue slider back by converting hex to HSL on the fly.
- **Size** — slider from 15 to 45px, capped at the same size as the main star so no user star can dominate the canvas.
- **Opacity** — slider from 20 to 100, controls how transparent the star appears on the main canvas.
- **Glow** — slider from 0 to 40, controls the number and spread of soft luminous layers drawn behind the star.

The page also has a live p5.js preview embedded at the top — a 200×200 canvas that shows the star already moving with the current settings before the user submits, including the glow layers and initials rendered in real time.

---

## 2. Firebase Realtime Database sync

Set up a Firebase Realtime Database. When a user hits **Send to the Sky**, the page pushes a record to the `stars` node containing: `initials`, `hue`, `size`, `opacity`, `glow`, and a `timestamp`.

On the main sketch side, `db.ref("stars").on("child_added")` fires every time a new record arrives. It immediately spawns a new `Star` instance at a random canvas position with the submitted parameters. The connection is live — there is no polling and no page refresh needed on either end.

---

## 3. Star class updated to support custom appearance

The `Star` constructor now accepts two extra optional parameters: `opacity` and `glow`. Both default to sensible values so the 80 background stars that spawn at startup are unaffected.

The `draw()` method was extended to handle glow rendering. When `glow > 0`, it draws a series of scaled-up copies of the star shape behind the main body, each with progressively lower alpha. The number of layers and the spread scale with the `glow` value. The main star body then draws on top with the user's chosen opacity.

Initials are drawn centered on the star in bold, sized relative to the star's current radius. Stars without initials (the 80 background stars) skip this step entirely.

---

## 4. QR code on main canvas

The QR code image (`QR.png`) is loaded in `preload()` and drawn every frame in the bottom-left corner of the canvas, inside a rounded white rectangle. It links to the deployed `mobile.html` on GitHub Pages so anyone on the same network — or any network — can scan and participate.

---

## 5. Spawn system simplified

Removed the timed spawn cycle from last week (one star every 40 seconds up to 500). The canvas now starts with **80 randomly generated background stars** that appear immediately on load, giving the installation visual density from the first second. New stars are added only when someone submits from their phone.

---

## Sources

- Base sketch: [p5.js Soft Body example](https://p5js.org/examples/math-and-physics-soft-body/) — Ira Greenberg / Darren Kessner, CC BY-NC-SA 4.0
- Firebase Realtime Database: [firebase.google.com](https://firebase.google.com/docs/database)
- ml5.js bodyPose / handPose: [ml5js.org](https://ml5js.org)
- Mobile UI, Firebase sync logic, Star class extensions, glow rendering: developed with Claude