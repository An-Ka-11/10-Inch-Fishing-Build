---
title: "Fishing 10 Build"
author: "Anthony-Kang"
description: "10 inch FPV drone built with customized parts to withstand a fishing environment."
created: "2026-10-17"
---

# October 17: Started assembling prebuilt parts and mapping out layout.

Spent the day assembling the drone frame with the extended feet and motors to keep the drone components away from abrasive sand. Took a bit as the 3D prints and screws were long and hard to align. I then mapped out the rough orientation for the drone and put in the esc, and tinned and soldered the motor wires to the esc. Noticed it took a long time to melt the main battery pads with the Pinecil V2 at max power 65w. Also added the 1000uf 50v capacitor. Routed the motor wires around to the opposite pads to leave room for error so i can strip and solder the wires again.

![Frame](10-17-photos/IMG_2311.jpg)
![Frame](10-17-photos/IMG_2312.jpg)
![Frame](10-17-photos/IMG_2313.jpg)

**Total time spent: 1.82 hours**


# November 7-8: Finished assembling and soldering electronics; also starting to CAD custom parts.

Used the weekend to finish the drone's electrical wiring.

![Wiring](11-7-8-photos/IMG_2479.png)
![Full Wiring](11-7-8-photos/IMG_2431.png)
![Full Wiring](11-7-8-photos/IMG_2483.png)
![Full Wiring](11-7-8-photos/IMG_2488.png)
After cleaning boards with 99.99% technical grade alcohol, figuring out how and where to mount components. 

![After](11-7-8-photos/IMG_2474.png)
![Before](11-7-8-photos/IMG_2454.png)
![After](11-7-8-photos/IMG_2458.png)
![Before](11-7-8-photos/IMG_2443.png)
![After](11-7-8-photos/IMG_2447.png)

Taking inspiration from previous builds, I decided to put the ELRS receiver under the VTX and wire the immortal t antenna out so it can vertically mount to one of the outer standoffs. Also started thinking about how to mount the GPS so that it could stay far away from the VTX antenna. I used [vakolupaev's design]([url](https://www.printables.com/model/1227870-arm-protector-geprc-mark4-10-inch)) for the tpu arm protectors but just simply flipped it in the slicer and removed the top arm cover to make printing it easier. I also initially used [flooger88's leg design]([url](https://www.printables.com/model/1295126-mark4-10-legs)) for the drone legs, but after a crash on the drone's maiden flight with all 4 legs snapping off, I decided to CAD new ones myself with horizontal support.

Here are the measurements for the GPS, ELRS Receiver, and Top Plate:

![mm](11-7-8-photos/IMG_2491.png)
![mm](11-7-8-photos/IMG_2492.png)
![mm](11-7-8-photos/IMG_2493.png)
![mm](11-7-8-photos/IMG_2494.png)
![mm](11-7-8-photos/IMG_2495.png)

Apologies for the corrupted files, this was the best I could do with the deadlines so near. i will upload all of the CAD files soon.

**Total time spent: 4.92 hours**


# November 9: CADed the Antenna Holder and ELRS Holder

Measured the distances for the rear standoffs of the Mark 4 10 inch frame and I wanted to reuse a 15cm rhcp Foxeer Lollipop V4 SMA 90 degrees antenna laying around, so I designed the antenna mount off of that. It needed to be screwed in by hand so I created a space in between with a little claw shape to hold the 90 degree antenna in place.

![Antenna_Holder](cad-photos/244623.png)

For the ELRS receiver holder I wanted to make a stackable design where the antenna would mount towards the middle of the pod to increase clearance between the propellers and the antenna, so I made a little slot for the data and power wires to go under the receiver and up, and a hole for the antenna to protrude out of the side to the mount. I only finished the bottom and the wire holders today. 

![Receiver_Bottom](cad-photos/IMG_2683.png)

**Total time spent: 1.62 hours**


# FORMAT: Date: Short Description

descriptions with images

![soldering](images/soldering.jpg)

**Total time spent: _ hours**
