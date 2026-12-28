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


# November 20: CADed the Antenna Holder and ELRS Holder

Measured the distances for the rear standoffs of the Mark 4 10 inch frame and I wanted to reuse a 15cm rhcp Foxeer Lollipop V4 SMA 90 degrees antenna laying around, so I designed the antenna mount off of that. It needed to be screwed in by hand so I created a space in between with a little claw shape to hold the 90 degree antenna in place.

![Antenna_Holder](cad-photos/224623.png)

For the ELRS receiver holder I wanted to make a stackable design where the antenna would mount towards the middle of the pod to increase clearance between the propellers and the antenna, so I made a little slot for the data and power wires to go under the receiver and up, and a hole for the antenna to protrude out of the side to the mount. I only finished the bottom and the wire holders today. 

![Receiver_Bottom](cad-photos/IMG_2683.png)

**Total time spent: 1.62 hours**


# November 21: Finished CADing ELRS receiver holder

Finished measuring and CADing the receiver box and the cover for it, measuring its dimensions in mm. I made it so that it fit perfectly, with literally no room to spare. The antenna is well covered and not strained. Also, the entire receiver box is kind of bulky as it is around 10mm in height, but the VTX I am using is not a thick one with a heatsink; it is a DarwinFPV 1.2w 5.8ghz vtx. I am slightly worried about the sharp curve in the receiver wires affecting any power input, but it should be fine because I filleted the edges to let the wires flow upward. It is also fairly easy to take the box back apart as it is stacked on the 4 screws. 

![Receiver_main](cad-photos/224709.png)
![Receiver_top](cad-photos/224700.png)

**Total time spent: 1.04 hours**


# November 22: Started CADing the top GPS front mount and the capacitor holder.

Measured the total length plus other dimensions for the top plate, as I wanted to make a full top layer of thin tpu to help the battery stay in place as well as protect the carbon fiber from anything. The GPS I also wanted to slant it and keep it clean so I made an undercut to the mount and integrated the cutouts in the carbon fiber to route the wires into the drone cleanly without sticking out of the front. This took a lot of time and effort as the design was fairly complicated.

![Top_Plate](cad-photos/IMG_2685.png)
![Top_Plate](cad-photos/IMG_2686.png)
![Top_Plate](cad-photos/IMG_2687.png)

Next was the capacitor holder, as I wanted to secure the capacitor so it would not move around in flight and potentially short out any electronics. This was fairly simple to CAD with the standoff and capacitor dimensions but I has to cut the tpu holder in half as the capacitor did not fit in the holder as it was too thick. 

![Capacitor](cad-photos/224641.png)

**Total time spent: 4.58 hours**


# November 23: CADed the side cover plates, bottom facing camera mount, motor wire covers and the battery holder.

I wanted to have the camera facing down so that I could see the bait drop into the ocean below and potentially line up my drops with something in the water, so I CADed that, aligning with the capacitor mount holes in the sides of the bottom carbon fiber cutout.

![Camera_mount](cad-photos/IMG_2688.png)

Next was the battery holder, which I lined up to the standoff holes. I wanted to add a toughened holder for the battery to ensure safety and reliability, designing it to fit a 21700 6s 1p pack in a 2x3 config. 

![BatteryHolder](cad-photos/IMG_2689.png)

Then was a harder CAD: The motor wire covers. these had to be thin as they were long and cover the motors, as well as keep the drone sleek and streamlined. I decided to dimension the covers based off of the arm thickness and width and sized it up a bit to compensate for the motor wires. I added mounting holes for the side arm tensioning for those screws to hold the covers in place, and some e-tape or velcro for the other ends. 

![WireCovers](cad-photos/IMG_2690.png)

Last but not least, the side cover plates. I wanted to protect the central stack and vtx in the drone with something that covered the sides by mounting to the standoffs, and have holes and cutouts for the motor wires and usb cable. You need to stretch it a bit to fit, but the tensioned design helps the covers not flap around. Also designed a sliding insert to cover the usb hole when not in use.

![SideCovers](cad-photos/IMG_2692.png)
![Pin](cad-photos/IMG_2691.png)

**Total time spent: 2.05 hours**


# November 25: CADed legs and motor screw spacers

I wanted to make my own legs that were a bit thicker to withstand some stronger impacts and have mounting points for side cross bracing to prevent them from splaying out, so I CADed them and mad ethe mounting points. All I have to do is CAD the cross braces. Also the motor screws were a bit too long so I had to make some spacers for that.

![Legs](cad-photos/IMG_2694.png)
![Spacer](cad-photos/IMG_2693.png)

I also want to make the drone survive a brief splash in the surf if possible, so I am thinking to make the cross braces thicker to be able to slide a pool noodle over them to increase buoyancy and hopefully decrease the chance of losing the drone.

**Total time spent: 2.64 hours**


# December 4: CADed the front and side braces for the legs

The side and front braces look very heavy, but they are hollow and have thin walls. I had to measure the pool noodle to be able to make the brace thick enough to have it friction-fitted to not slip and flutter around. The braces will be mounted using M3x8mm socket head screws to the legs, which will have M3 brass heat inserts in them. The bracing really helped keep the legs stable and the pool noodle looks like it will help me make softer landings. Also, the pool noodles are touching the ground with the legs, so the drone's footprint is more like a U-shape than 4 pins. The front brace was too large to print on my 20x20cm 3d printer so I had to cut it in half and make pins to superglue it together. I will post the final build soon along with the first passive release mechanism design.

![Front](cad-photos/224745.png)
![Side](cad-photos/224759.png)
![Pin](cad-photos/224752.png)

**Total time spent: 2.02 hours**


# December 6: CADed the passive release mechanism

Finally made the mechanism by mounting the holding plate to the bottom carbon fiber motor plate where there are holes to reach the inner stack screws, and made the mechanism a bit extended down from the frame to ensure that the payload would not hit the propellers when sliding out. The bottom holder is like an angled prong, almost like a forklift, but with the prongs angled inwards to hold the weight centered. The angle that it is angled upwards is 15 degrees, with the gap between the two prongs being 10mm.

**I will upload my drone's betaflight config soon after testing**

![Payload](cad-photos/163946.png)
![Payload](cad-photos/163957.png)
![Payload](cad-photos/164010.png)

**Total time spent: 1.82 hrs**


# December 13: Tried some test flights as well as assembling and attaching the payload mechanism

Got Betaflight running and the drone all set up in it's basic PIDs and filters, and just sent it up and it hovers beautifully! Though it is far from finished I think that this is a perfect milestone of the first successful flight! After getting it off of the ground I tried some throttle blips and moving around and it performs pretty well, maybe even a 5:1 thrust to weight ratio. It was a little bit unstable in large swoops but it may have been from the front brace only being there and not the sides, so it swinging around messing with the flight controller. After attaching the side braces it seems much sturdier now. The drone looks sooooo good!

![drone](donedrone/IMG_2705.png)
![drone](donedrone/IMG_2706.png)
[Watch clip](../donedrone/IMG_2664.MOV)

**Total time spent: 3.73 hrs**
