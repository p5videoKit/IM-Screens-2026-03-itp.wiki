[althea](https://github.com/mx2163-crypto/ims-2026-Althea)

Final Project
https://editor.p5js.org/AltheaXiu/sketches/sREaI9DlU

Documentation
MoMo is an interactive digital artwork combining hand-drawn character design with real-time computer vision. The character was hand-illustrated as a spirit, then brought to life as a particle system that responds to the viewer's physical presence.
When a viewer holds up their hand in front of the camera, thousands of glowing particles assemble into MoMo's form. When the hand disappears, MoMo dissolves back into drifting stardust — creating a universe-like atmosphere where the spirit only exists when called.

Technical Implementation
Tools used: p5.js (editor.p5js.org), MediaPipe Hands (Google), Claude (Anthropic) for coding assistance.
The program works in three steps. First, I drew the genie。 it reads every pixel of the MoMo PNG and turns each visible pixel into a particle that remembers its position on MoMo's body. Second, MediaPipe Hands runs on a hidden camera feed and detects whether a hand is present. Third, when a hand is detected, each particle is pulled toward its target position to form MoMo. When the hand leaves, particles drift away randomly across the screen.

*Claude was used as a coding collaborator to help generate the particle system, implement the hand-detection logic, and debug technical issues