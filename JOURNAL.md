---
title: "M.A.R.K(Miniature Autonomous Rescue K-9)"
github: "https://github.com/Griddion/M.A.R.K"
description: "A small custom built quadruped robot designed for search and rescue but with a regular consumer budget in mind, aimed at somewhat replicating real-world industrial search and rescue robots\nIt will be designed in CAD - Onshape, 3D printed and will have a custom PCB for the electronics"
created_at: "2026-12-03"
total_time: "69h 6m"
---

# December 3, 2026: Designed the first version of the leg
<!-- fabricate:entry 4535 -->

This is where I got started with the project in mid november
I used onshape to design the first version of the leg based on research and some ideas I looked at and think woud work wekk
It took me a while to land on the design but when I did, I got started by designing the servo motor using reference online which wasn't very straightforward but I got there in the end

I chose to use a 25kg servo for this project as it's a very good price to performance servo 
Because there were so many slight manufacturer variations, there were quite a lot of slightly different datasheets but the most recurring one is the one I used to base of the design
I also found a GrabCAD model that matches the dimensions and I used it as a reference when I was designing it in Onshape
![](https://fabricate.hackclub-assets.com/f4cb64e5bc6d147185acbae7d9936f40985a03425844ec534c11e4880b7daa67/image-png/servo.png)

GrabCAD link:
https://grabcad.com/library/dsservo-ds3225mg-metal-gear-25kg-4-8-6-5v-servo-1

**Total time spent: 1h 30m**

# December 3, 2026 (entry 2): Continued leg design v1
<!-- fabricate:entry 4564 -->

After designing the servo, I started designing the actual leg parts of the quadruped - the femur (thigh) and the tibia (lower leg)
I designed model servo horns - standard metal one and a rounded metal one - as those are what I'm going to be using
I also designed a model 623zz bearing which was really easy to do since it's just cylinders
Designing the leg parts was a bit hard to do and took me the longest as choosing the lengths was a crucial decision to make as it was affected by the torque of the servo I'm choosing - 25kg
I ended up designing it to be 12.5cm for both the femur and tibia
I feel like this should provide enough torque for the robot 
![](https://fabricate.hackclub-assets.com/388a93b636d1f1a42b9d1ff3b010fca62ee09a05c5a99b6070a277aaf08ec80b/image-png/accessories.png)SERVO HORNS, SERVO HORN EXTENSION AND 623ZZ BEARING
The blue piece is a servo horn attachment I desinged which just extends the length from 24mm to 32mm to increase the length of the parallelogram's short side
The parallelogram in question is the mechanism behind the design as a parallelogram will be formed from  the linkages
To see this visually, I did a basic drawing of what the linkage looks like
![](https://fabricate.hackclub-assets.com/cfa8385e457d4777314ea9ab754605e48f17ef15b911c1f17d5be0ffa1c85f9f/image-jpeg/parallelogram%20linkage%20sketch.jpg)

![](https://fabricate.hackclub-assets.com/a33e2d9a58dd5ab872a306e1dc0fcd2fb2d0a3d4623570619195038d31941a32/image-png/thigh.png)THIGH
![](https://fabricate.hackclub-assets.com/187229738d3c0cab26cd7f8767e93ff75e85d37e3e1134b2878890f62d05f9b4/image-png/calf.png)CALF
The grey piece is the push rod which makes up the other long side of the parallelogram

**Total time spent: 5h 12m**

# December 4, 2026: Leg v1 assembled and updated
<!-- fabricate:entry 4680 -->

After designing the leg parts, I created an assembly of the leg in onshape
After a bit more research, I decided to change the length of the femur from 12.5cm to 10cm because it means that the torque output is a bit higher and the robot would be able to hold a bit more weight
Although this means that the quadruped would be a bit ligheter and have a higher power to size ratio, its going to end up being quite small which I don't mind too much

The tibia's length remained the same at 12.5cm as it makes the design look much proportional

![](https://fabricate.hackclub-assets.com/3993039655d1a129524c48e4936d953e548cc431d12e76276de64bfe3fbd0d75/image-png/isometric%20view.png)
![](https://fabricate.hackclub-assets.com/d95305f05d5f17a84a119802c8fc69ded5473041b67ba5da3c826b5231757c70/image-png/right%20view.png)

Link to completed leg design v1:
https://cad.onshape.com/documents/7825eb21a8a0a5fd88e10e57/w/fb48005fedc6c256cbf3021e/e/49717b99723b5f9d5739f44f

**Total time spent: 3h 6m**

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

**Total time spent: 4h 42m**

# December 5, 2026 (entry 2): Continued designing v2 of the leg
<!-- fabricate:entry 4761 -->

After the designing the linkage driver piece, I continued desiging the second version of the leg 
This was where I designed the femur, tibia and the foot
This new design was also much more complex to design as I designed the tibia to be much more organic like, as in not just a simple sketch and extrude, there were a few curves which required a couple of plane sketches that required careful thought to carry out and make it look good
I designed them to be 8mm thick which is a good thickness in my opinion for this
It also took even longer than I thought because of the tibia design I chose to use
Compared to design v1, I designed a detachable foot which has a screw mechanism to attach to the tibia because I hope to print it in TPU for grip and it also allows me to iterate between designs if needed
![](https://fabricate.hackclub-assets.com/0eddfa7f6d394ca82f4e377352b3f188644b4c3e2a632eb93ab1219b0662cb7e/image-png/femur%2C%20tibia%20and%20foot.png)

I really love this design as it looks so much cooler than my original one and is also going to look much more aesthetically pleasing which is what I was going for
I am going to build the quadruped out of this leg rather than the old one

**Total time spent: 6h 42m**

# December 5, 2026 (entry 3): Assembled leg design v2
<!-- fabricate:entry 4762 -->

After finishing v2 of the leg design, I then created an assembly and this was perhaps the most enjoyable part of the deisgn process as seeing everthing coming together was amazing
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
This step begun with me creating a servo bracket to house the servos required to move the leg at the hip
This took me some time because it required careful thought on how the servos are going to line up for example or how I'm going to mount it to the third servo for the third degree of freedom
I also designed grooves that go over the servo cable to allow efficient cable routing
This require me to think about how I think it would mount on the body when I design it
I made 2 versions that have alternating cable grooves positioning because of how the servos are mounted differently 
I then mirrored it for the 2 legs on the other side
Since this piece pivots, I also added a slot at the opposite side of where the 3rd servo mounts (hip servo)
This slot is going to contain a bearing - 623zz bearing
It has to be properly aligned with the output shaft of the servo opposite it so nothing breaks and this was quite easy to do

![](https://fabricate.hackclub-assets.com/8eb103171a94007bc295a1f6d758b4ec16a5bd917939dd38568287739060ccbb/image-png/servo%20brackets.png)

I designed it so the servos sit horizontally on top of each other, making mounting easy and also saves space
It's also how it is in the leg assembly

**Total time spent: 4h 48m**

# December 11, 2026: Designed the body
<!-- fabricate:entry 5954 -->

After designing the servo bracket, I started designing the body of the robot
This is one of the hardest parts of the design phase and definitely the longest stage
I had so many problems when designing it like where the 3rd servo is going to sit, the sensors and some other stuff but after perserverance, I was able to design the body of the robot, including a detachable battery holder, cover plates and a carry handle
I had to also estimate the dimensions of the PCB so I created 
![](https://fabricate.hackclub-assets.com/f9ef124981a047c8e9e6928cf2b2c5edaab5c45a2fbdd7cecb15f5468680b42e/image-png/battery%20holder.png)BATTERY HOLDER
![](https://fabricate.hackclub-assets.com/6c4936143d7796e86f92d8b263283e98a341bf7d4561658fcdd4313cb284a041/image-png/body.png)MAIN BODY
![](https://fabricate.hackclub-assets.com/108f21f616f6bbf22a74dc385dbf831615d477bb5ddac54bf958437e908dc0b2/image-png/cover%20plate.png)COVER PLATE
![](https://fabricate.hackclub-assets.com/f3e2b61f29a4085463026c3a483b511fdc129a850ff64562aaac53f44a6a853f/image-png/handle.png)CARRY HANDLE
I designed everything simultaneously hence why this was a very long session 
Since the body is quite large, I made a couple splits so they can be printed separately and also made sure the sides were detachable so I can actually mount the 3rd servo 
This was another stage I had problems with because I then also had to think about how the servo cable would fit as well
And since I didn't design the servo to have cables, I had to think really hard abput the rough positioning of the servo cable and also how I'm going to route it into the body
I created some cuts in some parts for this to be possible and I just have to hope it's right

**Total time spent: 17h 48m**

# December 11, 2026 (entry 2): Assembled the entire robot design
<!-- fabricate:entry 5955 -->

After the designing the, I assembled the entire robot by importing the leg assemblies and then mounting everything where they need to go
I had to make new versions of the leg design before I could import it into the assembly which means if I import it and made a cahnge in the leg design, I'm going to have to make a new version for the change
This started to become frustrating because if I only updated a small feature in the leg design, I'm going to have to create a new version for it
![](https://fabricate.hackclub-assets.com/7e390017f3104b8dfe55957b00011d190f6f9967e00c0e543b9ab31b3389f523/image-png/fully%20assembled%20body.png)
The fully assembled robot looks really good in my opinion but it looks a bit wide which isn't too bad of a problem 

Next thing left for me to do is design the PCB

Link to body design:
https://cad.onshape.com/documents/50ea45c7714516b47f923bd3/w/b9c340407827d46af0240a50/e/f6377eeff43545c2bda2fcd0

**Total time spent: 2h 12m**

# December 12, 2026: Started designing the PCB
<!-- fabricate:entry 6054 -->

I started designing the PCB of the quadruped in KiCad
I watched a tutorial to get me started on KiCad which proved to be very helpful in learning the basics and helping me understand the PCB design process
I started by creating my own symbols and footprints for the ESP32, PCA9685, MP1584EN buck converter and the XT60PB-M conncector which took me some time to do as I had to find datasheets and dimensions
I know this is a strange way to begin designing a PCB but I find it easier because I know I have everything sorted and designing the schematic diagram can be streamlined
Macthing the symbol pins to the footprint wasn't too bad and was quite straightforward but creating the pins in the symbol editor wasn't very straightforaward as I had to decide what pin types to set them to so I avoid future errors in the ERC
Since I already have a PCA9685, instead of having the footprint be like a shield I can plug it into like I am doing with the ESP32, I'll use wires to connect it to the board
This means I don't have to find dimensions and the one I have is already soldered which means the shield type design won't work anyway

![](https://fabricate.hackclub-assets.com/f4e55d775175ef6dc4ba3467fade903b5e7dce93fa84a66f398959a986f88e31/image-png/pilot%20ESP32.png)
![](https://fabricate.hackclub-assets.com/a2fa087988c45486c7b448d832ca59acb57fca1aca44d30fddc19a98184c904b/image-png/pilot%20ESP32.png)ESP32 (38-PIN DEVKIT)
![](https://fabricate.hackclub-assets.com/c677332b3dd54291745dc99fad7652c405bad252a3a606e6bd260c797d162138/image-png/MP1584EN.png)
![](https://fabricate.hackclub-assets.com/fd20d3bd491d41d7ae44ed4183a1d87b735b16c13b231f60d76d4a4916582834/image-png/MP1584EN.png)MP1584EN BUCK CONVERTER
![](https://fabricate.hackclub-assets.com/378d3932761d80ba962e15ba16f0e45b0ced96f8ad204f3fcc7dae27d95d718a/image-png/PCA9685.png)
![](https://fabricate.hackclub-assets.com/888b11e64b5545f814ccb9df0ffbf4a09e6e4d6aadc9523dda9647d1b9345ad7/image-png/PCA9685.png)PCA9685 PWM SERVO DRIVER BOARD
![](https://fabricate.hackclub-assets.com/e2ae808a4bcaf978dd95c937ea67930475165a05bc42c64e69821ab479d43ca1/image-png/XT60PB-M.png)
![](https://fabricate.hackclub-assets.com/4de15cc8147a93deadf4e72a4af249ea4bed90291b85d5d0cd466994827b994e/image-png/XT60PB-M.png)XT60PB-M CONNECTOR

Getting started with KiCad tutorial video that helped me:
https://www.youtube.com/playlist?list=PLEBQazB0HUyQ5YJSdCBb79orXaR3Uk5vm

**Total time spent: 5h 24m**

# December 12, 2026 (entry 2): Started with the schematic diagram
<!-- fabricate:entry 6062 -->

After creating the necessary starting symbols and footprints, I started the schematic diagram
To get started, I only wired the servos, PCA9685 and the ESP32
The ESP32 will be accompanied by the PCA9685
The PCA9685 PWM servo driver is going to be the one generating the PWM signals for the servos so the ESP32 doesn't have to
It also makes wiring a bit cleaner and can control up to 16 servos
The ESP32 I plan on using is a regular Devkit ESP32, I was thinking of using a more powerful one like the ESP32-S3 N16R8 but it uses BLE and not Bluetooth classic which I need because I'm planning on using a PS4 controller to control the robot and it doesn't work on BLE
![](https://fabricate.hackclub-assets.com/584e76025ca65de6924cac6cf45f0691046dc5238e22f524f1eaae75b7327a26/image-png/power%20section.png)POWER SECTION 
![](https://fabricate.hackclub-assets.com/b255a29ff37db56de96282a7da293fd980f261c6a406db2621325914c7cdbd7e/image-png/servo%20wiring.png)SERVO WIRING
![](https://fabricate.hackclub-assets.com/d6bbe38979d0928b6ea670c3f8f1019632c077982df9cb09052ecadbe1f35d16/image-png/ESP32%20wiring.png)ESP32 WIRING
![](https://fabricate.hackclub-assets.com/821ad55ef5e5ccae112d3d4d606960b379dfd0d6d32f1be3261c555b107e0be4/image-png/PCA9685%20wiring.png)PCA9685 WIRING

**Total time spent: 2h 18m**

# December 14, 2026: Updated body design
<!-- fabricate:entry 6290 -->

I realised I missed out one of the sensors I wanted to add to the robot - the microphone (INMP441 module)
So I went back the the design of the body and added a slot for the INMP441 module on either side of the robot
I chose to add 2 microphones either side in order to provide some sort of spatial stereo audio
![](https://fabricate.hackclub-assets.com/881099018e91c21898a3f0953c9252dbe8950b6ab0cf2bf6eb5b09d083165024/image-png/INMP441%20slot.png)

**Total time spent: 24m**

# December 15, 2026: Updated body design
<!-- fabricate:entry 6429 -->

I decided to add an additional sensor to the quadruped - AHT20+BMP280 for environmental data - temperature, barometric and humidity
I was going to add an ESP32-CAM but it's a hassle, especially when designing a way to mount it, it's also quite costly
This gives a bit more data for the quadruped and it's a good thing because it's designed around search and rescue so the more data collected, the better I think
So I added a the required slot for the environmental sensor on the design of the body
This just require me to draw another rectangle and extrude it (remove extrude)
![](https://fabricate.hackclub-assets.com/b35bc978bbdfefd9f6c7aedffdfd1ac6c46fc67af57f34d867a48e9e4d31969a/image-png/AHT20%2BBMP280%20slot%20added.png)

**Total time spent: 18m**

# December 16, 2026: Finished schematic diagram
<!-- fabricate:entry 6550 -->

I finished wiring up everything that's needed in the schematic diagram
I wired up all the sensors and updated the ESP32 wiring because additional connections are required with the ESP32 and the sensors
I also added a voltage divider so the battery voltage can be monitored by the ESP32
I had to consider how many male and female pin headers there are going to be because it determines how many jumper wires I'm going to need to buy 
This took me a while to get my head around because I had to think about that at the same time as I'm adding things to the schematic diagram
Assigning footproints for the capacitors and resistors was a guessing game because I'm going to buy them from AliExpress and they don't really provide dimensions for the capacitors and resistors so I did a bit of research and used common most likely to be dimensions
![](https://fabricate.hackclub-assets.com/910e47296601de42e229b8f0b7bc2f174d04373768e90628d789fabc30933c8d/image-png/sensors%20wiring.png)SENSORS WIRING
![](https://fabricate.hackclub-assets.com/51b1a0338afe528cd9b0247c122e1167b48987a67a216004b43c054b60a87849/image-png/voltage%20divider.png)VOLTAGE DIVIDER
![](https://fabricate.hackclub-assets.com/df84441ad32d68af182d99bdfefb8e19e68a1e1e546b201daed3a82bcf7ec0ce/image-png/updated%20ESP32%20wiring.png)UPDATED ESP32 WIRING
The reason why there are 2 TCA9548 symbols with diferent footprints is because I'm planning using 4 VL530X sensors and they all share the same I2C address, so the I'm going to use the TCA9548 I2C multiplexer module to assign different addressess to the VL53L0X sensors
Since there are 3 sensors at the front of the robot and one at the back, I'm placing the 6-pin pin header for the front 3 and one 2-pin header for the back one
Since the TCA9548 still needs to communicate to the ESP32 and also recieve power, I'm using a 4-pin pin header for that
After finishing, I did an ERC and there was nothing major wrong
![](https://fabricate.hackclub-assets.com/9969f2fc9dbce9da6d7bac0b885784d6e6688f923714f5f7beb47f00669041d0/image-png/image.png)
The error I'm getting here is only because of the way I designed the XT60PB-M symbol - I used passive pins and didn't specify if it's input or output
This doesn't affect anything so it's safe to ignore

**Total time spent: 4h**

# December 17, 2026: Routed the PCB
<!-- fabricate:entry 6686 -->

I finished designing the PCB and routed everything together
This process took me a while because I had to consider the size of the PCB and how everything is going to be laid out
Making sure that the pins are oriented in a way that would save some space was something that took me some time to get right
After I finished designing the PCB, I ran the DRC and this was very usefult because there were some times where I misclicked and didn't finish routing a track and the DRC pointed out exactly where I went wrong which was a huge help
After everything was completed, I exported the PCB as 3D model so I can import it in Onshape and see how it's going to look in the robot
![](https://fabricate.hackclub-assets.com/ed7d9267063e06d2d7d62422e2a7d35748f7472e6d679d31a8ff5c50bc8c4b73/image-png/routed%20PCB.png)ROUTED PCB
![](https://fabricate.hackclub-assets.com/c4d45c5a17eebe0e9d698ebe46512d7e1eb026a1e136ff6c07c612a95c5f1eb7/image-png/3D%20view.png)3D VIEW

The PCB is 150mmx75mm
The holes are spaced horizontally by 142mm and vertically by 67mm

**Total time spent: 5h**

# December 19, 2026: Imported PCB model into Onshape
<!-- fabricate:entry 6963 -->

I imported the 3D model of the PCB into Onshape so I can see how it's going to fit in the robot and if everything was designed correctly
![](https://fabricate.hackclub-assets.com/7f838d51ea02c9738349456be9d34e7333f5dd520c58ac7d2b74253248bd0d37/image-png/onshape%20import.png)
After importing the PCB into Onshape, before I imported it into the assembly, I changed the PCB mounting holes spacing because I originally had them spaced 160mm horizontally and 75mm vertically because those were the dimensions I thought I would get 
I then changed it to match the hole spacing on the PCB
![](https://fabricate.hackclub-assets.com/dfe7805f6e906c0d0e3e5620c93ac7aab67c01cd57406784747c9ab5cff275a8/image-png/updated%20mounting%20hole%20dimension.png)
Since the PCB model has every component as a separate model, I only imported the bare PCB board into the assembly because that's all I really need anyways
I hid the cover plates, carry handle and battery holder so I can fasten it into the robot's assembly
![](https://fabricate.hackclub-assets.com/a623ab6641895fba7d86e5443ddacd26ef63eeead0396cec2958685b7bc22e51/image-png/PCB%20mounted.png)
The PCB aligns perfectly which means everything is correct

**Total time spent: 12m**

# December 19, 2026 (entry 2): Updated PCB
<!-- fabricate:entry 6977 -->

I decided to see if I could make the PCB smaller with efficient track routes because I think there are ways to make it better
There were more vias and bottom routing than I really wanted so that was one of the main things I changed, I also reoriented a few of the pin headers so that the pins are in a position that makes routing 
more efficient
Most things were already in their right spots anyway so there wasn't too much that needed changing
Since there were quite a few pins that were closer to each other than the ESP32, I routed them to each other instead of having to do extremely long awkward routes to get to where it needs to be
This reduced some track lengths and makes the PCB look nicer
The major pin header that I reoriented was the one for the MPU6050 IMU sensor
I made the pins sit vertically rather than horizontally because it's shorter than it is wide and since there was quite a lot of vertical spaec to spare in the position it's in, I was able to save a bit more horizontal space and reduce the width of the PCB by 10mm
I also added all text and markings onto the front silkscreen of the PCB to define the pins which is going to be very useful during physical assembly
![](https://fabricate.hackclub-assets.com/4ef8a4afc7441eeb7e316ce22622e04977efef017b58eb830aaba07b3d225b7c/image-png/routed%20PCB%20v2.png)UPDATED PCB ROUTING
![](https://fabricate.hackclub-assets.com/f6594b8dd43200455aa314e922ddea1210be2943bef5f0ec6ca6c204bf5420cf/image-png/updated%203D%20view.png)UPDATED 3D VIEW
I aslo changed the naming conventions used in the schematic diagram for the VL53L0X's SCL and SDA connections to the TCA9548
I changed it from SDA-MXn and SCL-MXn to a simple SDn and SCn because it also matches how it is on the TCA9548 board as well, making wiring a little bit easier
![](https://fabricate.hackclub-assets.com/a020674d8ceece65fc79f8409c7b0a5b865b8042f27bb1adcb82803311607262/image-png/updated%20sensors%20wiring.png)UPDATED SENSORS WIRING

I re-imported the new version into onshape, changed the mounting hole dimensions on the body and mounted it in the assembly
![](https://fabricate.hackclub-assets.com/eea6ef4c76006a698cf9d8421c608c8d8e7635d4b41ff00682ba9f94cfdcf741/image-png/onshape%20import%20v2.png)
![](https://fabricate.hackclub-assets.com/3b3cc5d99a240c2131fa25c8e8e6ce91d5e64af85947632e4e322ebbc32b5a04/image-png/updated%20mounting%20hole%20dimension%20-%20v2.png)
![](https://fabricate.hackclub-assets.com/68199bbc9eb456d54e890d07d781ff808d580b65613ecee6c811d6c936a7f0b8/image-png/PCB%20v2%20mounted.png)


I created the gerber files for the PCB as well

**Total time spent: 2h 30m**

# December 19, 2026 (entry 3): Updated body design
<!-- fabricate:entry 6993 -->

I updated the body design by adding additional slots for where the pieces join together
I think this should make the body more sturdier and attach together better and easier as the slots would line up the pieces together
It should also reduce flex at the bottom of it
![](https://fabricate.hackclub-assets.com/b249187235c176ca837d769003cbd864503ffcc4975ae9c6b28b354ffe9d7e3e/image-png/updated%20body%20design.png)UPDATED BODY DESIGN

**Total time spent: 24m**

# December 21, 2026: Updated the leg design
<!-- fabricate:entry 7247 -->

I spent a little bit of time updating the pivot point at the 'knee' of the leg - the pivot point at the femur and tibia
I redesigned the way the bearings are positionned at the pivot
Instead of having it placed on the tibia, I placed them both back to back on the femur instead with a 1mm standoff spacing between them so they don't physically touch and lock up
This means I can shorten the screw length required becasue I can use a heat set insert on the other side of the tibia instead of using a nut
This means that the femur rotates around the axle made by t
he screw connecting the two parts of the tibia together which makes no difference to the functioncality of the pivot
![](https://fabricate.hackclub-assets.com/e8ac46044fedcd5bb8ca1dad8cefc80572ee27240bd9cd76ebca807d55a5ae4f/image-png/updated%20pivot%20-%20assembly.png)
![](https://fabricate.hackclub-assets.com/c2eca8f214c13b4a6f201a1be571f26e7b4b4db987c215ed378ce890092aa42b/image-png/updated%20pivot%20-%20femur.png)
![](https://fabricate.hackclub-assets.com/da8a04ce744f01d90d714a8a90b5fa922e78f73131bdad78d5cc8ae9aba6e72e/image-png/updated%20pivot%20-%20tibia.png)
In the top side view of the tibia, there is a little groove about 2mm deep
This is so the screw can be seated a little lower into the tibia so the screw length stays short
I also made the surface of the touching parts about 0.5mm higher so that the bearing doesn't touch the part as well and lock up

FINAL ASSEMBLY:
![](https://fabricate.hackclub-assets.com/1311e746fc916bcf7030ef51fe543cfd86c9c74090938f3fadd3375a6bffe485/image-png/final%20assembly%20-%20open%20top%20with%20PCB.png)W/O COVER + W/ PCB
![](https://fabricate.hackclub-assets.com/1b52f374cd4f7f05cdb76da68f177fb11d8970e946429d3dfcc2793f0c6731f3/image-png/final%20assembly.png)
W/ COVER + HANDLE

**Total time spent: 36m**

# December 21, 2026 (entry 2): Updated footprint pad sizes
<!-- fabricate:entry 7262 -->

I was doing a sanity check on the PCB design when I realised that the pad sizes I had in my custom footprints were different to the default/normalised ones
I had mine set to 2mm and it's usually 1.7 mm so I changed all the pads that had 2mm sizes
This was very easy to do thanks to KiCad because there was an option that allowed me to copy the properties of one pad to every other pad of the same type
So I just had to change one pad, right click on it and select 'push pad properties to other pads'
This saved me having to change each and every one of the pads which could have taken a while on footprints like the ESP32 which has 38
![](https://fabricate.hackclub-assets.com/0bbb4b78005e6b80ebb2a172c689cf345e5e094ad25cbdec89b6457479e75232/image-png/ESP32.png)
![](https://fabricate.hackclub-assets.com/932808b21f1c26d29ea1ae2f406daa93f9370cacfd16975b225f62994af9b76d/image-png/MP1584EN.png)
![](https://fabricate.hackclub-assets.com/c8cfb81ed81d54b292a337dd99625fc1ed76da710425d5345b5fd08eb026167f/image-png/PCA9685.png)

**Total time spent: 6m**

# December 24, 2026: Updated PCB silkscreen
<!-- fabricate:entry 7675 -->

I realised some text were missing or just not laid out properly on the front silkscreen of the PCB so I adjusted that and added whatever seemed to be missing on there
Since there wasn't space to write the corresponding pin names for the 3 VL53L0X pin headers at the front of the robot, I renamed them according to the SCn and SDn pins they connect to, for example, the one that connects to SC2 and SD2, I renamed it to VL53L0X_1 which is the easiest thing to do
I also adjusted a bit of the track routing 
![](https://fabricate.hackclub-assets.com/ae943cf036cdb7ae2dde21880af9f0342feae3903d773b99d46f4fec17741fb7/image-png/routed%20PCB%20v3.png)

**Total time spent: 24m**
