---
title: 6 key macropad with oled & knob
author: Sebastian Foroughi
description: A multiuse 6 key macropad with an oled display and knob to use controls.
created_at: 2026-12-24
---

# December 24: Brainstorming

Spent an hour or so thinking about what exactly I wanted in this macropad. After going back and forth about layouts, I decided on 6 keys in the 3x2 orientation. I also wanted to end up adding an oled display and a knob to control things on that display (potentially like music controls, different keybinds for the keys, etc.) 

**Total time spent: 1 hour**

# December 25: Modeling/designing

After watching some tutorials, I spent almost half an hour trying to figure out how to get marbastlib into my KiCad, then started working on the schematics of the PCB on KiCad. I decided to go with soldered keys for less complexity. I also only started with making the keys and saved doing the more complex stuff (screens and controls) for later, as I'm still getting a hang of KiCad. Though, I finished the keys part of the PCB. I ended up with a decent few errors with my PCB at the end and spent about an hour fixing them.

<img width="1266" height="713" alt="image" src="https://github.com/user-attachments/assets/6c2b37af-f95b-451a-89b7-1d71f28288e3" />
<img width="1794" height="907" alt="image" src="https://github.com/user-attachments/assets/a85f3208-e5a4-4bce-a61d-c58065333901" />

**Total time spent: 3 hours**

# December 26: Adding display and knob, wiring, & finishing up the board

I started with finding all of the components in KiCad and connecting them in the Schematic Editor. Then, I assigned all of the footprints and exported all the two new parts to the PCB Editor. After realizing that I would have to make my board longer than I anticipated because of how much space the microcontroller took up along with the unnecessarily massive borders of the screen I originally was going to use, I replaced the screen with a longer one, so all of the extra space I had to use because of the microcontroller wouldn't be totally wasted. Because of all of the new parts and the fact that I was trying not to make a massive PCB, the wiring was pretty complicated since most connections were across each other (and on my first try I accidentally put the USB facing the oled instead of out to the right), but I got it done eventually as best as I could and ended up with no errors. Finally, I exported the PCB file in STEP so I can export the shape into Onshape for when I start working on the case, and as a ZIP file for manufacturing.

<img width="1676" height="723" alt="image" src="https://github.com/user-attachments/assets/7c152494-bb92-43e2-9286-672ffe2b85fe" />
<img width="1887" height="765" alt="image" src="https://github.com/user-attachments/assets/491fc7f7-6f53-4fe3-a553-68427901a0cb" />
<img width="647" height="328" alt="image" src="https://github.com/user-attachments/assets/42b361cf-7a13-4d80-bf6d-6ac55855cb7e" />

**Total time spent: 1.5 hours**

# December 27: Assembling all of the components in Onshape for case modeling

Adjusting from Inventor (what I mainly use for modeling) to Onshape was a slight learning curve, but not nearly as much as I expected, and I feel like I can say that I'm decently confident in my use of it at this point. I imported the PCB STEP file into Onshape, then put it in an assembly and fixed its position so it wouldn't move around. Afterwards, I found the STEP files for the switches, keycaps, display, knob, and USB all from GrabCAD and put the whole thing together in the assembly. The only thing I had to make myself (partially) here was the plate for the switches, but that was just as simple as finding a plate generator online, uploading the .dtx file into Onshape and extruding it 1.5 mm, and putting it underneath the switches. I will for sure put a piece of foam or some other material underneath the screen so that it doesn't snap off during usage & or storage later on.

<img width="1896" height="842" alt="image" src="https://github.com/user-attachments/assets/1cd37c59-69ba-4453-83a7-81575a47ce4c" />
<img width="1747" height="935" alt="image" src="https://github.com/user-attachments/assets/c8825c3a-e8b0-4e98-b914-d8e810b0a9f2" />

**Total time spent: 1.5 hours**

# December 28: Modeling the case

The main reason this ended up taking me so long was because I wanted to add a bunch of details to the case (chamfering, screw holes, component cutouts, etc..) But, I think it ended up pretty nice. I am not 100% sure that this will fit perfectly on the first go, as the case relative to the PCB in Onshape is slightly finicky and the PCB isn't completely exact to how it will be when I eventually get the board manufactured and assemble it, so I imagine there will be some slight editing I have to do to the case afterwards, but hopefully not a whole lot. I also left a bit of space underneath the screen for potentially some double sided tape I figure I'll put there to keep the screen in place when I assemble it. After finishing, I put together a list of all the parts I would need to buy.

<img width="1863" height="1020" alt="image" src="https://github.com/user-attachments/assets/6a2a0044-8bad-4b74-b32d-95b6106adece" />
<img width="1864" height="898" alt="image" src="https://github.com/user-attachments/assets/250f8433-f6d7-49fb-b29f-e10773d3afa4" />
<img width="1185" height="868" alt="image" src="https://github.com/user-attachments/assets/c5a5ac04-f6fd-4201-9010-fb15ecf07120" />

**Total time spent: 2.5 hours**

# December 29 - January 1: On vacation without access to a computer

# January 2:
