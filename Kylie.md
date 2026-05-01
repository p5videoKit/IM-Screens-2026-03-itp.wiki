*For the final piece, this is an interactive art piece that combines moving lights with real-time sound in p5.js.
https://editor.p5js.org/kr3531/sketches/Sz72-Atfu

It starts with 1,500 particles grouped in the center to look like a glowing star cluster. Instead of moving randomly, these particles follow smooth, wave-like paths created by mathematical "noise," making them look like they are floating in water.

When particles get close to each other, they automatically connect with thin lines to form a digital web. This whole system reacts to the mouse: as we move, the sound changes its pitch and clarity. By linking movement and music, the project creates a simple but beautiful sensory experience where you can "touch" the digital flow.

1. The Sound Source (The Instrument)
The code uses a Sine Wave Oscillator. A sine wave is the purest and smoothest type of sound. It was chosen to match the "organic and fluid" visual style of your particles.

2. The Filter (The Texture)
Before hearing the sound, it passes through a Low-Pass Filter (LPF).

This filter acts like a "muffler." When the filter frequency is low, the sound is deep and muffled (like hearing music through a wall).

When the filter opens up, the sound becomes bright and sharp.

3. Real-time Mapping (The Interaction)
The sound changes based on how you move your mouse. Map the physical actions to sound parameters:

Vertical Position (Y-axis) → Pitch: Moving the mouse up makes the note higher; moving it down makes it deeper.

Movement Speed → Brightness & Volume: If moving the mouse quickly, the filter opens up and the volume increases. This creates a "shimmering" effect that makes the particles feel energetic.

https://ai.studio/apps/0b413c23-96ae-49c7-ab3e-a29452cc1753
-> I also made a prototype of using sound wave oscillator with google ai studio build!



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