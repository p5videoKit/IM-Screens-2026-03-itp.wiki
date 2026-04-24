Week 6 Plan
Next week, I will add color variations, demonstrate how the system reacts to different images, and incorporate hand-tracking if possible.

Week 5 
-> What I did for Week 5 is Pixel-to-Particle Mapping. 
This is the p5 project link: https://editor.p5js.org/kr3531/sketches/6u-8RD3L_

Sound Generation Logic
The audio in this project is not a pre-recorded file. Instead, it is Generative Audio created in real-time using the following principles:

1. The Source: Oscillator
The code uses p5.Oscillator('sine') to generate a pure electronic signal called a Sine Wave. This creates a smooth, consistent tone as the base of the sound.

2. Pitch Control: Frequency (X-axis)
The mouse’s horizontal position (X) is mapped to the oscillator's Frequency.

Moving to the right increases the frequency (higher pitch).

Moving to the left decreases it (lower pitch).
This creates a "Theremin-like" effect where the image's width becomes a musical scale.

3. Volume Control: Amplitude (Movement Speed)
The volume (Amplitude) is tied to the speed of the mouse.

When the mouse is still, the sound is silent.

When the mouse moves quickly, the volume increases.
This ensures the sound only triggers when the user is actively "interacting" with the particles.

4. Tone Color: Low-Pass Filter (Y-axis)
The mouse’s vertical position (Y) controls a Low-Pass Filter.