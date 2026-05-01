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

# Week6

## Prompt(Claude)

Can you explain the overall logic of the entire project?

What I want to achieve is that people can scan a QR code to apply different filters to their faces, which will then appear inside a vending machine on a screen. The mechanism is very similar to the example I gave you. The scanned faces should stay on the screen until the number of people reaches the limit and they get replaced. Originally, it can display four people; if a fifth person doesn't appear, those four will stay there, but once a fifth person appears, they will replace the first person's face. I have an image in hand now; please teach me how to write the code.

The current code doesn't ask for camera access, and the content on the screen is all black. Secondly, I don't need that rotating progress bar, and I don't need them to open their mouths to take a photo; instead, I want them to manually press a button on the webpage.

I am opening this HTML file directly now, but it still doesn't request camera access. Did you include the function to call the camera?

Is the current HTML for the mobile side? Because I’m thinking of using the large screen to display the vending machine, while the mobile side is purely for scanning faces and uploading.

I want to see the mobile side first. How can I test it on a phone?

I tried it once in Chrome, but after the access prompt popped up once, it never appeared again, and it didn't successfully access my camera.

Is there any other way? For example, copying this project to my local GitHub, then pushing to origin, and accessing it via a link on my GitHub Pages?

I accessed it using a mobile device and found that the camera content only lasted for a second before disappearing, followed by the Facemesh content which also lasted for a second and disappeared, eventually going to a black screen.

When I test it on the computer, it keeps flickering, but on the mobile side, it remains unchanged as before.

I’m sure I have modified and pushed it, but there’s still no change on mobile, and the same original problem occurs when opening it with Live Server on the computer. I suspect it's an issue with camera rendering or frame rate.

Live Server is working better now, but when I open it on my phone, it still flashes the camera for one second, then the mesh for one second, and then goes black. Does this have to do with the rendering configuration in the mobile browser? Please study the method used in -Users-jerry-Documents-GitHub-moSalon-src-facemesh.

It still works for computer testing but not for mobile.

Still the same old problem. The Facemesh method involves scanning a code to enter an introductory page for the project and then clicking a link inside to jump to another page for the face scan. Is the code you are analyzing for the final page after the jump?

I realized the problem. The HTML I access via Live Server is completely different from the link on GitHub Pages: https://jerryisjenny.github.io/vending/. In other words, after I push to origin, the content redirected by this link hasn't changed yet.
Okay, but I don't know why it’s now asking for microphone access, and my phone speaker is playing the sound it receives. I think this access can be kept because I want to add a new feature where the uploaded mesh also plays the sound recorded at the time of capture. If that’s not possible, then remove the microphone access. Another issue is that even when I exit the browser, it still plays sound externally, and I don’t know why.

Currently, it shows four static circles with Facemesh screenshots inside. My idea is to have the Facemesh displayed on top, accompanied by the recorded audio. That is, during those three seconds when the user chooses "take," the backend prompts them to make a sound and records it. The large screen then displays their Facemesh from those three seconds. This is the Realtime Database config I created in Firebase.
const firebaseConfig = {
apiKey: "AIzaSyDI6K5JejPFGTOWiQwujaUsqyCt8ofLhn0",
authDomain: "vendingmachine-bc1d3.firebaseapp.com",
databaseURL: "https://vendingmachine-bc1d3-default-rtdb.firebaseio.com/",
projectId: "vendingmachine-bc1d3",
storageBucket: "vendingmachine-bc1d3.firebasestorage.app",
messagingSenderId: "87289135886",
appId: "1:87289135886:web:3691786de504bdab494d5f"
};

Where do I change the Storage rules? And how do I access the large screen side from a web page?

Okay, but when I enter the large screen side, it doesn't play sound. Also, how can I adjust the shape, size, and position of the mesh? I want to make it square.

It’s still not playing any sound. Either it wasn't recorded, it wasn't uploaded to the backend, or the function can't be called.

It was successful the first time I loaded the large screen, but it failed again after refreshing. It says "unlocked: false" at the bottom.

I accessed the large screen via https://jerryisjenny.github.io/vending/?screen=1, but I found that the dimensions I changed in create-ui.js have no effect.

Still no change. Is this URL correct: https://jerryisjenny.github.io/vending/?screen=1?

Alright, another issue is that the original camera feed on the mobile side appears occasionally, but I only need the Facemesh content.

I just copied the entire folder to the repository I use for submitting assignments. The file path is user/github/ims-2026-jerry/FinalVending. 

Do I need to change any code for this? Why do I get a 404 Not Found when I enter https://jerryisjenny.github.io/ims-2026-jerry/FinalVending, even though I have pushed and confirmed the update is complete?

It works now, but why did it go back to the version that goes black and has no audio recording?

Everything is updated, but why is it still v61 on my phone?

I cleared the history and it’s still the same. Can you help me check the code in user/github/ims-2026-jerry/FinalVending/vending to see if I copied it correctly?

Can you explain to me what "vxx" actually means? Because I always thought that as long as I pushed, the content of the Page link would update automatically.

Do you remember my code mentioned displaying a QR code on the main screen? I have generated it now; should I just put it in the folder, or do I need to change anything else?

Why is the QR code not showing up?