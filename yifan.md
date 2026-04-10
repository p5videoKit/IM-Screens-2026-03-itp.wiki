# My repo
[repo link](https://github.com/ccyffan/ims-2026-yifan)


# week 2 hw

https://editor.p5js.org/yc4351/sketches/UAXmdBMhd

I reused my old webcam sketch, "1" or "0", loops through the buffer on a grid. For each grid cell, it reads the pixel color, averages RGB to get brightness, and picks a character from "10100" based on that brightness. 
ALso the mouse X position controls grid spacing: move right for smaller, move left for bigger characters.

The original sketch used a fixed 640x480 canvas, I replaced createCanvas(640, 480) with createCanvas(windowWidth, windowHeight), and added a fullscreen button and F key toggle.

# Week 3 hw
https://editor.p5js.org/yc4351/sketches/rlHCxZzhz
1. Grid spacing oscillates with sin(millis() / 2000), so the image slowly pulses between small grid and bigger on its own (~12s cycle).
2. Color drift: Switched to HSB color mode and added a time-based hue offset (millis() / 50 % 360). The whole palette gradually cycles through the spectrum (~18s per loop).