---
title: "M.A.R.K(Miniature Autonomous Rescue K-9)"
github: "https://github.com/Griddion/M.A.R.K"
description: "A small custom built quadruped robot designed for search and rescue but with a regular consumer budget in mind, aimed at somewhat replicating real-world industrial search and rescue robots\nIt will be designed in CAD - Onshape, 3D printed and will have a custom PCB for the electronics"
created_at: "2026-12-03"
total_time: "75h"
---

# December 3, 2026: Designed the first version of the leg
<!-- fabricate:entry 4535 -->

This is where I got started with the project in early november
I used onshape to design the first version of the leg based on research and some ideas I looked at and think woud work wekk

It took me a while to land on the design but when I did, I got started by designing the servo motor using reference online which wasn't very straightforward but I got there in the end
![](https://fabricate.hackclub-assets.com/f4cb64e5bc6d147185acbae7d9936f40985a03425844ec534c11e4880b7daa67/image-png/servo.png)

The servo is a 25kg servo which is what I'm going to be using to build the quadruped

**Total time spent: 1h 30m**

# December 3, 2026 (entry 2): Continued leg design v1
<!-- fabricate:entry 4564 -->

After designing the servo, I started designing the actual leg parts of the quadruped - the femur (thigh) and the tibia (lower leg)
I designed model servo horns - standard metal one and a rounded metal one - as those are what I'm going to be using
I also designed a model 623zz bearing which was really easy to do since it's just cylinders

Designing the leg parts was a bit hard to do and took me the longest as choosing the lengths was a crucial decision to make as it was affected by the torque of the servo I'm choosing - 25kg
I ended up designing it to be 12.5cm for both the femur and tibia

![](https://fabricate.hackclub-assets.com/388a93b636d1f1a42b9d1ff3b010fca62ee09a05c5a99b6070a277aaf08ec80b/image-png/accessories.png)


The blue piece is a servo horn attachment I desinged which just extends the length from 24mm to 32mm to increase the length of the parallelogram's short side
The parallelogram in question is the mechanism behind the design as a parallelogram will be formed from  the linkages
This would be seen better when the leg is assembled which is the next stage

![](https://fabricate.hackclub-assets.com/a33e2d9a58dd5ab872a306e1dc0fcd2fb2d0a3d4623570619195038d31941a32/image-png/thigh.png)
![](https://fabricate.hackclub-assets.com/187229738d3c0cab26cd7f8767e93ff75e85d37e3e1134b2878890f62d05f9b4/image-png/calf.png)

The grey piece is the push rod which makes up the other long side of the parallelogram

**Total time spent: 10h**

# December 4, 2026: Leg v1 assembled and updated
<!-- fabricate:entry 4680 -->

After designing the leg parts, I created an assembly of the leg in onshape
After a bit more research, I decided to change the length of the femur from 12.5cm to 10cm because it means that the torque output is a bit higher and the robot would be able to hold a bit more weight
Although this means that the quadruped would be a bit ligheter and have a higher power to size ratio, its going to end up being quite small which I don't mind too much

The tibia's length remained the same at 12.5cm

![](https://fabricate.hackclub-assets.com/3993039655d1a129524c48e4936d953e548cc431d12e76276de64bfe3fbd0d75/image-png/isometric%20view.png)
![](https://fabricate.hackclub-assets.com/d95305f05d5f17a84a119802c8fc69ded5473041b67ba5da3c826b5231757c70/image-png/right%20view.png)

Link to completed leg design v1:
https://cad.onshape.com/documents/7825eb21a8a0a5fd88e10e57/w/fb48005fedc6c256cbf3021e/e/49717b99723b5f9d5739f44f

**Total time spent: 7h**

# December 5, 2026: Leg design v2
<!-- fabricate:entry 4760 -->

After finishing the first leg design version, I did more research on different ways to make the parallelogram linkage look better because I didn't like the way the first design looked, because the servo portrudes outwards, making it look bulky and just not aesthetic at all
So, I started designing a new version of the leg that is more mechanically stable than the old design as I found from research and also looks much more aesthetically pleasing compared to mthe old design

To make my life easier and so I can visually see and understand the mechanism properly, I created a cardboard prototype of how I think the new leg design would look like
This only took a few minutes to make and it means I have a physical reference for when I design it in CAD

![](https://fabricate.hackclub-assets.com/efe7dee25c12d6bc5de9e6c7cad91f29f900a8b72d5f1bac1ffa4c3c351f1458/image-jpeg/cardboard%20prototype.jpg)

Then I started designing the main driver piece that will create the linkage in CAD and this took much much longer than originaly anticpated, at least when compared to the cardboard prototype
It was also a very complicated piece to design but when I finished, it looked better than I thought it would
I also mirrored it so I don't have to redesign it again when I assemble the other side of the leg
![](https://fabricate.hackclub-assets.com/829b4ee45b49a423e781271652e7fb9ed8bca71f32e2f8e537074361076bc625/image-png/linkage%20mechanism.png)
The small grey piece is a 16mm M3 threaded rod and the long grey piece is an 85mm M3 push rod
They will be used as part of the linkage mechanism and they screw into the M3 rod end bearing which is the small black piece next to the the driver piece

**Total time spent: 7h**

# December 5, 2026 (entry 2): Continued designing v2 of the leg
<!-- fabricate:entry 4761 -->

After the painstakingly long process of designing the linkage driver piece, I continued desiging the second version of the leg 
This was where I designed the femur, tibia and the foot
This new design was also much more complex to design as I designed the tibia to be much more organic like, as in not just a simple sketch and extrude, there were a few curves which required a couple of plane sketches that required careful thought to carry out and make it look good
It also took even longer than I thought because of the tibia design I chose to use
Compared to design v1, I designed a detachable foot which has a screw mechanism to attach to the tibia because I hope to print it in TPU for grip and it also allows me to iterate between designs if needed
![](https://fabricate.hackclub-assets.com/0eddfa7f6d394ca82f4e377352b3f188644b4c3e2a632eb93ab1219b0662cb7e/image-png/femur%2C%20tibia%20and%20foot.png)

I really love this design as it looks so much cooler than my original one and is also going to look much more aesthetically pleasing which is what I was going for
I am going to build the quadruped out of this leg rather than the old one

**Total time spent: 9h 30m**

# December 5, 2026 (entry 3): Assembled leg design v2
<!-- fabricate:entry 4762 -->

After finishing v2 of the leg design, I then created and assembly and this was perhaps the most enjoyable part of the deisgn process as seeing everthing coming together was amazing
Although there were times when I used the wrong mates and created something weird, it didn't take me too long to fix the little mistakes
The assembly didn't take nearly as long as I thought it would, at least when compared to the time it took me to design it
The finished assembly looks just as good as I hoped it would, if not even better which was a win for me as I put a lot of effort into making it look good
![](https://fabricate.hackclub-assets.com/0145fc78671d866bed4acbf5655f8ba7d0f8595c3d9810cd20bea70feb623b13/image-png/isometric%20view.png)
![](https://fabricate.hackclub-assets.com/45018f44aaece5711e60f72db4a405a7af181f7ac6844a650a6ad7616cc2ba7b/image-png/right%20view.png)

I also created an exploded view which wasn't needed whatsoever but looks cool :)
![](https://fabricate.hackclub-assets.com/291a6cb72fddccdca8e25bfd85057bd408e15650ac89c39f97cad3ea47edcde5/image-png/exploded%20view.png)

Link to completed v2 design:
https://cad.onshape.com/documents/7d3e2932bf1dfa082b882d88/w/7f1301a09b71244b5e88a656/e/c2f29fb1b367547150ccc4a1

**Total time spent: 1h 30m**

# December 6, 2026: Designed a servo bracket for the hip
<!-- fabricate:entry 4913 -->

After completing the assembly of the leg, I started designing the body of the robot
This step begun with me creating a servo bracket to house the sevos required to move the leg at the hip
This took me some time because it required careful thought on how the servos are going to line up for example or how I'm going to mount it to the third servo for the third degree of freedom
I also designed grooves that go over the servo cable 
I made 2 versions that have alternating cable grooves positioning because of how the servos are mounted differently 
I then mirrored it for the 2 legs on the other side

![](https://fabricate.hackclub-assets.com/8eb103171a94007bc295a1f6d758b4ec16a5bd917939dd38568287739060ccbb/image-png/servo%20brackets.png)

I designed it so the servos sit horizontally on top of each other, making mounting easy and also saves space
It's also how it is in the leg assembly

**Total time spent: 5h**

# December 11, 2026: Designed the body
<!-- fabricate:entry 5954 -->

After designing the servo bracket, I started designing the body of the robot
This is one of the hardest parts of the design phase and definitely the longest stage
I had so many problems when designing it like where the 3rd servo is going to sit, the sensors and some other stuff but after perserverance, I was able to design the body of the robot, including a detachable battery holder, cover plates and a carry handle
![](https://fabricate.hackclub-assets.com/f9ef124981a047c8e9e6928cf2b2c5edaab5c45a2fbdd7cecb15f5468680b42e/image-png/battery%20holder.png)BATTERY HOLDER
![](https://fabricate.hackclub-assets.com/6c4936143d7796e86f92d8b263283e98a341bf7d4561658fcdd4313cb284a041/image-png/body.png)MAIN BODY
![](https://fabricate.hackclub-assets.com/108f21f616f6bbf22a74dc385dbf831615d477bb5ddac54bf958437e908dc0b2/image-png/cover%20plate.png)COVER PLATE
![](https://fabricate.hackclub-assets.com/f3e2b61f29a4085463026c3a483b511fdc129a850ff64562aaac53f44a6a853f/image-png/handle.png)CARRY HANDLE

Since the body is quite large, I made a couple splits so they can be printed separately and also made sure the sides were detachable so I can actually mount the 3rd servo 
This was another stage I had problems with because I then also had to think about how the servo cable would fit as well

**Total time spent: 20h**

# December 11, 2026 (entry 2): Assembled the entire robot design
<!-- fabricate:entry 5955 -->

After the designing the, I assembled the entire robot by importing the leg assemblies and then mounting everything where they need to go
![](https://fabricate.hackclub-assets.com/7e390017f3104b8dfe55957b00011d190f6f9967e00c0e543b9ab31b3389f523/image-png/fully%20assembled%20body.png)
The fully assembled robot looks really good in my opinion but it looks a bit wide which isn't too bad of a problem 

Next thing left for me to do is design the PCB

Link to body design:
https://cad.onshape.com/documents/50ea45c7714516b47f923bd3/w/b9c340407827d46af0240a50/e/f6377eeff43545c2bda2fcd0

**Total time spent: 3h**

# December 12, 2026: Started designing the PCB
<!-- fabricate:entry 6054 -->

I started designing the PCB of the quadruped in KiCad I watched a tutorial to get me started on KiCad which proved to be very helpful in learning the basics and helping me understand the PCB design process
I started by creating my own symbols and footprints for the ESP32, PCA9685, MP1584EN buck converter and the XT60PB-M conncector which took me some time to do as I had to find datasheets and dimensions

Macthing the symbol pins to the footprint wasn't too bad and was quite straightforward but creating the pins in the symbol editor wasn't very straightforaward as I had to decide what pin types to set them to so I avoid errors in the ERC

Since I already have a PCA9685, instead of having the footprint be like a shield I can plug it into like I am doing with the ESP32, I'll use wires to connect it to the board
This means I don't have to find dimensions and the one I have is already soldered which means the shield type design won't work anyway

![](https://fabricate.hackclub-assets.com/f4e55d775175ef6dc4ba3467fade903b5e7dce93fa84a66f398959a986f88e31/image-png/pilot%20ESP32.png)
![](https://fabricate.hackclub-assets.com/a2fa087988c45486c7b448d832ca59acb57fca1aca44d30fddc19a98184c904b/image-png/pilot%20ESP32.png)PILOT ESP32 (38-PIN DEVKIT)
![](https://fabricate.hackclub-assets.com/b0469134ff386eddbbf72a6c758423ad9d6e63466d098a5cc2df06dc63ad1b9c/image-png/gateway%20ESP32.png)
![](https://fabricate.hackclub-assets.com/52ff12172d4cb56c411429732546561b94560e10ee21db55a654cc3c0da5277d/image-png/gateway%20ESP32.png)GATEWAY ESP32 (ESP32-S3 N16R8)
![](https://fabricate.hackclub-assets.com/c677332b3dd54291745dc99fad7652c405bad252a3a606e6bd260c797d162138/image-png/MP1584EN.png)
![](https://fabricate.hackclub-assets.com/fd20d3bd491d41d7ae44ed4183a1d87b735b16c13b231f60d76d4a4916582834/image-png/MP1584EN.png)MP1584EN BUCK CONVERTER
![](https://fabricate.hackclub-assets.com/378d3932761d80ba962e15ba16f0e45b0ced96f8ad204f3fcc7dae27d95d718a/image-png/PCA9685.png)
![](https://fabricate.hackclub-assets.com/888b11e64b5545f814ccb9df0ffbf4a09e6e4d6aadc9523dda9647d1b9345ad7/image-png/PCA9685.png)PCA9685 PWM SERVO DRIVER BOARD
![](https://fabricate.hackclub-assets.com/e2ae808a4bcaf978dd95c937ea67930475165a05bc42c64e69821ab479d43ca1/image-png/XT60PB-M.png)
![](https://fabricate.hackclub-assets.com/4de15cc8147a93deadf4e72a4af249ea4bed90291b85d5d0cd466994827b994e/image-png/XT60PB-M.png)XT60PB-M CONNECTOR

Getting started with KiCad tutorial video that helped me:
https://www.youtube.com/playlist?list=PLEBQazB0HUyQ5YJSdCBb79orXaR3Uk5vm

**Total time spent: 8h**

# December 12, 2026 (entry 2): Started with the schematic diagram
<!-- fabricate:entry 6062 -->

After creating the necessary starting symbols and footprints, I started the schematic diagram
I've only wired the servos, PCA9685 and one of the ESP32s
This ESP32 is the 'pilot' ESP32 which would be the one managing the servos and doing everything related to moving the quadruped, it will be use the PCA9685 for PWM which is where all the servos are going to be connected to
The second ESP32 is the 'gateway' ESP32
This is going to be an ESP32-S3 N16R8
It's going to be in charge of reading and processing servo data, hosting the web server which is going to display servo information
I chose this design so I don't overload one ESP32 with everything and also the ESP32-S3 is more powerful but doesn't have Bluetooth Classic, only BLE, which won't work because I want to use a PS4 controller with it and that only works with Bluetooth Classic

![](https://fabricate.hackclub-assets.com/584e76025ca65de6924cac6cf45f0691046dc5238e22f524f1eaae75b7327a26/image-png/power%20section.png)POWER SECTION 

![](https://fabricate.hackclub-assets.com/b255a29ff37db56de96282a7da293fd980f261c6a406db2621325914c7cdbd7e/image-png/servo%20wiring.png)SERVO WIRING

![](https://fabricate.hackclub-assets.com/8e1a8b0f8e27c5ba1ff82e33e8d1491630d04bb1525353cfaf28d7fe63233e78/image-png/pilot%20ESP32%20%2B%20PCA9685%20wiring.png)PILOT ESP32 AND PCA9685 WIRING

**Total time spent: 2h 30m**
