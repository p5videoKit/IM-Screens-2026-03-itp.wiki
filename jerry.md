- [class repo](https://github.com/jerryisjenny/ims-2026-jerry)

# Week4 Final proposal

Inspired by the surreal imagery of a vending machine selling human heads/expressions, I want to create a p5.js interactive experience designed for a screen placed next to a physical or virtual vending machine. The concept explores the "commodification of identity." Users will scan a QR code to access a mobile interface where they can capture their faces. Using p5.js, their faces will be processed with various filters and then "stocked" into the digital vending machine on the main screen. It creates a loop where people’s expressions become the products themselves.

## Plan

Week 1: Learn about the mechanic of p5.videokit demo and learn how to let users upload their faces and how can it store the data. Build the basic p5.js sketch for the "Vending Machine" grid layout(consider using ai to generate an image of vending machine as its background).

Week 2: Develop specific p5.js filters (glitch effects, pixelation, or displacement maps) to give the "heads" a digital/processed look.

Week 3: Refine the UI/UX for the whole screen and mobile scanning side.(maybe allow engagers adding "sold out" animations or any price tags to the faces, but based on time).

## Problems

Latency: Real-time synchronization between the mobile upload and the screen display needs to be low-latency.

Image Processing: Ensuring the face detection (possibly using ml5.js) or cropping works consistently across different user environments.

Layout Scaling: Managing how the vending machine "refills" or "replaces" old faces once the slots are full.

## References

Visual reference

<img width="625" height="617" alt="305c37b7c2a972503f5d8989531de631" src="https://github.com/user-attachments/assets/9f7602e6-ebff-4f2b-b5b9-7d40b33ce90d" />

Tech reference 

[p5.videoKit](https://github.com/molab-itp/p5videoKit)

# Week5
Create the phone site, use claude to help me to understand the code, rn just make the detected face pixelize.

Plan: Create the display site, test the firebase, update the filter(if i have time)