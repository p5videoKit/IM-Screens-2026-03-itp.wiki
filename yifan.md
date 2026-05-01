# My repo
[repo link](https://github.com/ccyffan/ims-2026-yifan)

# week 7 final 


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



