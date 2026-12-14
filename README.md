# 10-Inch-Fishing-Build
Creating a 10 inch FPV drone from scratch and modding it with necessary tpu models and waterproofing to be able to withstand the heavy sea spray and sand of the surf.

I decided to do this project as I love to fish but have recently moved to surf fishing. It is incredibly frustrating to not be able to cast where you want to because it is too far away, and prebuilt fishing drones are thousands, if not tens of thousands, of dollars. I wanted to create a fishing drone with similar capabilities:
-Over 20 min flight time
-High bait payload capacity
-High wind resistance
-MOST IMPORTANTLY: CHEAPER than buying one myself.

The total cost of the drone itself was ~$300, but the cost to get batteries and battery making equipment was ~$150. Still cheaper than buying a prebuilt. By custom spot welding my own 21700 packs, I saved a lot of money by one pack costing about $24 in raw cells and ~$30 per fully built pack. 

Payload Mechanisms:
I wanted to make 2 mechanisms:
1. A passive mechanism where the user back on shore pulls the fishing line off an angled ramp under the drone, so when the drone is tilted forward and flying the line doesn't come off. When the drone is stationary, however, the line should slide right off.
2. A servo-controlled mechanism that either tilted the previous mechanism upwards more to ensure it did not fall off prematurely and tilted it way down so the used did not have to tug it off, or literally a pin mechanism that released the bait straight off.

# BOM:
The BOM is listed in the repo as BOM.csv

UPDATE 12/13/26:
The drone looks pretty much finished with its passive release mechanism, and all I need to do now is spot weld the 21700 packs and tune the alt and pos hold.

Drone Wiring:
1. VTX - Super simple, just the 5v and gnd to a 5v and gnd pad on the fc and the vtd going to vtx on fc and cam going to camin on fc.
2. Camera - 5v to 5v gnd to gnd and vid to vidout on fc.
3. GPS - 5v to 5v gnd to gnd tx to r5 rx to t5 SCL to t3 SDA to r3.
4. Receiver(ELRS) - 5v to 5v gnd to gnd tx to rx rx to tx.
5. Motors - Any order on the pads is ok, I did shortest to the closest and longest to the farthest.
![Wiring](11-7-8-photos/IMG_2483.png)
![Wiring](11-7-8-photos/IMG_2487.png)


# 3D Models:
The CAD models were quite extensive- a lot of custom designing as most designs off of the internet are for racing FPV drones.
Here is the payload mechanism:

<img width="346" height="192" alt="164010" src="https://github.com/user-attachments/assets/4cdacae7-a208-4555-b8b3-8187b4ef30e4" />
<img width="303" height="400" alt="163957" src="https://github.com/user-attachments/assets/730505d1-2877-4636-8fde-f4b8412d2c1b" />
<img width="360" height="287" alt="163946" src="https://github.com/user-attachments/assets/42df91d6-53f8-4d51-a03d-fc7429863d0f" />


