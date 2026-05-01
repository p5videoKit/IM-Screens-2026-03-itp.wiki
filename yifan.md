# My repo
[repo link](https://github.com/ccyffan/ims-2026-yifan)

# week 7 final 
It detects faces from the camera feed and draws them as kid-style doodles on graph paper.
The starting point was that I wanted to use code to imitate kid drawings, that has wobbly lines, exaggerated faces, random crayon hair, a sun in the corner. Kid drawings are not precise on purpose, so there is no algorithm to copy directly. A lot of the work was figuring out how to make the output look hand-drawn instead of computer-generated.

### Moodboard
<img width="1437" height="741" alt="截屏2026-05-01 上午12 59 57" src="https://github.com/user-attachments/assets/2a603711-77cf-456d-9a83-92f837a3ad5f" />

### Final Version:

https://editor.p5js.org/yc4351/sketches/jawb8K6LA

* Built with p5.js + ml5's faceMesh, bodyPose, and handPose
* After faceMesh returns the keypoints, I don't connect them directly. Instead I measure proportions (face width-to-height ratio, eye openness, mouth width, nose length and width), exaggerate them, and map them into preset shape categories e.g. a rounder face gets a round head, a longer face gets a stretched head, wider-open eyes get bigger pupils
* All shapes are drawn through two helpers with random jitter, imperfectEllipse and wavyLine. Every vertex gets a small per-frame random() offset so lines don't look clean
* The crayon hair was the hardest I use canvas's ctx.clip() to turn the hair outline into a mask, then draw half-transparent 45° diagonal strokes and shorter strokes inside the mask to imitate the back-and-forth texture of a crayon
For multi-person detection I added a memory system using nearest-neighbor matching, so each person's hair color and shirt color are cached and don't flicker across frames
* Background suns, clouds, grass, and flowers are randomly generated in setup() and again whenever you click New Scene
* Uses Claude Opus 4.7 Adaptive

some funny screenshots:
<img width="548" height="438" alt="截屏2026-05-01 上午12 52 45" src="https://github.com/user-attachments/assets/2d74b040-006a-4c7c-a7fc-c91ed511c39f" />
<img width="600" height="300" alt="WechatIMG213573" src="https://github.com/user-attachments/assets/8241fd6b-4d4f-4ef9-ad3b-1b1db4816cef" />

<img width="600" height="350" alt="截屏2026-05-01 上午12 12 40" src="https://github.com/user-attachments/assets/1909e65e-f4a9-4aba-8a6c-f506dec6d80a" />


### Previous Version:
<img width="600" height="350" alt="截屏2026-04-30 下午11 38 51" src="https://github.com/user-attachments/assets/511a03ba-18f8-4acd-9b91-6f7905c7bebe" />
<img width="600" height="350" alt="doodle-face-sketch (1)" src="https://github.com/user-attachments/assets/940478f6-c9db-4ac1-a941-6bb28dba2a52" />
<img width="600" height="350" alt="截屏2026-04-30 下午11 06 43" src="https://github.com/user-attachments/assets/317a5f1b-defd-4e07-8137-d642717c5cf4" />

### Previous Version2:
https://editor.p5js.org/yc4351/sketches/aBSlIdZSQ

<img width="600" height="350" alt="截屏2026-04-30 下午11 05 21" src="https://github.com/user-attachments/assets/3f9f1ad3-52ec-4cd4-b95f-cb8bd41cf303" />
<img width="600" height="350" alt="截屏2026-04-30 下午10 53 25" src="https://github.com/user-attachments/assets/00b2f0a8-855a-4e09-933d-b9c5573057f2" />

### Previous Version3:
https://editor.p5js.org/yc4351/sketches/_-VHKtOaf
Even tried Picasso Style...
<img width="600" height="350" alt="截屏2026-05-01 上午12 48 58" src="https://github.com/user-attachments/assets/1afc7986-197d-40c0-bded-aa69273db41c" />

### Previous Version4:
https://editor.p5js.org/yc4351/sketches/JqadgCEfO
Color pencil version
<img width="600" height="350" alt="截屏2026-05-01 上午12 50 14" src="https://github.com/user-attachments/assets/4fa717d0-77c5-4876-9426-ecc4e1ffa300" />


Below are the main implementation points.

### 1. Exaggerate proportions instead of tracing keypoints

The simplest approach is to connect ml5's faceMesh keypoints with curves. The result is a line drawing of the actual face, not a doodle.
What I do instead is measure proportions, push exaggerated versions of those measurements, and use them to pick a stylized shape category. A rounder face gets a round head, a longer face gets a stretched head, and so on.

`const faceRatio = faceWidth / faceHeight;`

`const faceRatioEx = exaggerate(faceRatio, 0.78, 1.45);  // push away from average`

`if (faceRatioEx >= 0.86)      headShape = "round";`

`else if (faceRatioEx <= 0.70) headShape = "long";`

`else if (roundness > 1.14)    headShape = "soft";`

`else                          headShape = "oval";`


The same approach is used for eye openness, mouth width, nose length and width, and lip thickness. Each measurement is exaggerated and then mapped to a category. Different people end up looking different in the output because their measured ratios fall into different categories.

### 2. Eyes

The first version had three discrete eye states (line / normal / big). In that version, only fully-closed blinks were visible, because in the normal state the size multiplier was set to 1.0. I changed this to a continuous mapping from eyeOpenRatio to the size multiplier and pupil multiplier, with a stronger exaggeration factor so small changes show up.

`jsconst eyeOpenEx = exaggerate(f.eyeOpenRatio, 0.20, 2.4);  // 2.4× amplification`
`eyeSizeMul = mapClamped(eyeOpenEx, 0.10, 0.40, 0.55, 1.95);`
`pupilMul   = mapClamped(eyeOpenEx, 0.10, 0.40, 0.40, 1.85);`

I also had to reduce the temporal smoothing on eyeOpenRatio specifically. Most features lerp at 0.18 per frame, but eye openness lerps at 0.43 .

### 3. The wobbly-line

Every visible shape — head, ears, mouth, shirt, sun, clouds, grass, flowers — is drawn through one of two helpers. Both add per-frame random() jitter to every vertex.


`function imperfectEllipse(x, y, w, h, jitter) {`
  `beginShape();`
  `for (let a = 0; a < TWO_PI + 0.1; a += 0.13) {`
    `const rx = w/2 + random(-jitter, jitter);`
    `const ry = h/2 + random(-jitter, jitter);`
    `vertex(x + cos(a) * rx, y + sin(a) * ry);`
  `}`
  `endShape(CLOSE);`
`}`

`function wavyLine(x1, y1, x2, y2, steps, jitter) {`
  `beginShape();`
  `for (let i = 0; i <= steps; i++) {`
    `const t = i / steps;`
    `vertex(lerp(x1, x2, t) + random(-jitter, jitter),`
           `lerp(y1, y2, t) + random(-jitter, jitter));`
  `}`
  `endShape();`
`}`
These functions are simple, but using them across all shapes is what keeps the visual style consistent. Every shape has the same kind of imperfection.

### 4. Crayon hair
Kids don't fill hair as a flat color. They go over the area with a crayon back and forth. To imitate that, I don't use fill() on the hair shape. Instead, I use the hair outline as a clip mask and draw a set of half-transparent diagonal strokes inside it.
`ctx.save();`
`applyHairPathToCtx(ctx, verts);     // build hair outline as canvas path`
`ctx.clip();                          // use it as a mask`
`drawCrayonHatch(x, y, hw, hh, hc);   // diagonal strokes inside`
`ctx.restore();`
`drawCrayonHatch runs two passes:`

A long diagonal hatching at 45°, with strokes spaced about 5px apart. Each stroke has alpha between 0.32 and 0.68, line width between 1.0 and 2.2, and endpoints jittered ±2px.
About 30 shorter strokes in roughly the same direction (±20° spread), scattered across the bounding box. These add the shorter-stroke texture.

There is an important detail. For fill, clip, and stroke to align, all three operations need to use the exact same outline. If random() is called fresh in each pass, the jittered vertices come out different each time and the colored hatching does not line up with the outline. The fix is to compute the jittered vertex list once and reuse it for all three passes.

`const verts = buildHairVertices(type, x, y, hw, hh, jitter);  // jitter ONCE`

`applyHairPathToCtx(ctx, verts); ctx.fill();`
`ctx.save(); applyHairPathToCtx(ctx, verts); ctx.clip(); /* hatch */; ctx.restore();`
`applyHairPathToCtx(ctx, verts); ctx.stroke();`

This was the part I needed Claude for the most. ctx.clip() working correctly with p5's transform stack, the native canvas path commands, and the vertex-cache fix all came out of iterating with it. It would have taken me a long time to figure this out alone.

### 5. Multi-person tracking
faceMesh detects up to 6 faces, but the order is not stable across frames. Without tracking, the same person could be assigned different hair colors and shirt colors from frame to frame. To prevent this I do nearest-neighbor matching against the previous frame's stored memories.
`for (let i = 0; i < detections.length; i++) {`
  `// find closest unused old memory by face center distance`
  `let bestIndex = -1, bestDist = Infinity;`
  `for (let j = 0; j < personMemories.length; j++) {`
    `if (used.has(j)) continue;`
    `const d = dist(p.box.cx, p.box.cy, old.cx, old.cy);`
    `if (d < bestDist) { bestDist = d; bestIndex = j; }`
  `}`

`  if (bestIndex !== -1 && bestDist < max(130, p.box.w * 1.0)) {`
    `// matched — keep colors, smooth position and features`
    `next[i] = { ...inherited, hairColor: old.hairColor, bodyColor: old.bodyColor };`
  `} else {`
    `// new person — assign fresh random hair + outfit colors`
    `next[i] = { ..., hairColor: pickRandomHairColor(), bodyColor: pickRandomBodyColor() };`
  `}`
`}`
Each memory stores hairColor, bodyColor, and a smoothed feature vector. As long as a face stays in roughly the same place between frames, it keeps the same identity. If you walk out of the frame and come back, you get new colors.

### AI collaboration
I made the design decisions: which style to try, when to drop a direction, what looks like a kid drew it versus what looks like an adult imitating a kid. Claude wrote most of the canvas API code, including the parts in section 4 that I did not know how to write myself.
The end result is around 1500 lines of JavaScript for an output meant to look like a child's drawing. The amount of code surprised me, given how simple the output looks.

# week 2 hw

https://editor.p5js.org/yc4351/sketches/UAXmdBMhd

I reused my old webcam sketch, "1" or "0", loops through the buffer on a grid. For each grid cell, it reads the pixel color, averages RGB to get brightness, and picks a character from "10100" based on that brightness. 
ALso the mouse X position controls grid spacing: move right for smaller, move left for bigger characters.

The original sketch used a fixed 640x480 canvas, I replaced createCanvas(640, 480) with createCanvas(windowWidth, windowHeight), and added a fullscreen button and F key toggle.

# Week 3 hw
https://editor.p5js.org/yc4351/sketches/rlHCxZzhz
1. Grid spacing oscillates with sin(millis() / 2000), so the image slowly pulses between small grid and bigger on its own (~12s cycle).
2. Color drift: Switched to HSB color mode and added a time-based hue offset (millis() / 50 % 360). The whole palette gradually cycles through the spectrum (~18s per loop).

# week 4 hw - final proposal
I wanna do doodle face sketch live camera?like children's drawing, in a minimal but funny style. I'll try to use a user’s live camera input, into a sketch-style portrait. Code is essentially precise and orderly, but the charm of children's paintings lies precisely in their "imprecision". So I'm very curious if algorithms can learn to draw as "poorly" as children.

Below is my moodboard:
<img width="800" height="400" alt="moodboard" src="https://github.com/user-attachments/assets/83686c23-3cff-48fb-a084-1c751c4a6e6e" />


Core Features:

1. Real-time webcam capture and rendering. Face landmark detection to generate simplified facial line drawings
2. Optional upper-body detection to include shoulders and clothing outlines?
3. Sketch-style visual transformation (line drawing / pencil effect) - 
4. background sketchbook paper
5. Multiple visual styles (e.g., minimal line, pencil sketch, comic-style)
6. Screenshot export for sharing!



WARNING: My first version was super funny and I'll keep working on it..

https://editor.p5js.org/yc4351/sketches/NGX-4DHAo

<img width="408" height="511" alt="截屏2026-04-17 上午1 13 56" src="https://github.com/user-attachments/assets/255acc80-372c-47a5-b692-f5d92f8c1f25" />



