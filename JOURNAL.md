---
title: "M.A.R.K(Miniature Autonomous Rescue K-9)"
github: "https://github.com/Griddion/M.A.R.K"
description: "A small custom built quadruped robot designed for search and rescue but with a regular consumer budget in mind, aimed at somewhat replicating real-world industrial search and rescue robots\nIt will be designed in CAD - Onshape, 3D printed and will have a custom PCB for the electronics"
created_at: "2026-12-03"
total_time: "36h 30m"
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

![](https://fabricate.hackclub-assets.com/a06488f19336de23fe27cc047c035cfb3cd0e6743cc37340ad7bcfa02608a742/image-png/femur%20sketch.png)
![](https://fabricate.hackclub-assets.com/a33e2d9a58dd5ab872a306e1dc0fcd2fb2d0a3d4623570619195038d31941a32/image-png/thigh.png)
![](https://fabricate.hackclub-assets.com/2dfca30e0b9f37bec13c41e07c3e8adbac8efc3d05b2893656bdf9fa5515ae56/image-png/tibia%20sketch.png)
![](https://fabricate.hackclub-assets.com/187229738d3c0cab26cd7f8767e93ff75e85d37e3e1134b2878890f62d05f9b4/image-png/calf.png)

The grey piece is the push rod which makes up the other long side of the parallelogram

**Total time spent: 10h**

# December 4, 2026: Leg v1 assembled and updated
<!-- fabricate:entry 4680 -->

After designing the leg parts, I created an assembly of the leg in onshape
![](https://fabricate.hackclub-assets.com/deed08b01d0bab7e6883fa98bdd8ee613b3dac08c3591927c543479f763b66a4/image-png/isometric%20view.png)
![](https://fabricate.hackclub-assets.com/e0c8a8f3060d8fe5bd796cf131ba8bf48e132bac2402fffe679a50691e8b0950/image-png/right%20view.png)

After a bit more research, I decided to change the length of the femur from 12.5cm to 10cm because it means that the torque output is a bit higher and the robot would be able to hold a bit more weight
Although this means that the quadruped would be a bit ligheter and have a higher power to size ratio, its going to end up being quite small which I don't mind too much
![](https://fabricate.hackclub-assets.com/6ad31807c4d34c2eb304ef31dac16fc449af154120d3ed59daaa36e2f6b7103f/image-png/femur%20skecth%20-%2010cm.png)


The tibia's length remained the same at 12.5cm

This then updated the assembly of the leg:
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
This only took a few minutes to make and it means I have a physical reference for when I desing it in CAD
![](https://fabricate.hackclub-assets.com/8d4f352f10d1dd562163522cdb732efeecb8df60497130146ae4ced740a621e2/video-mp4/cardboard%20prototype%20demo%20video.mp4)

![](https://fabricate.hackclub-assets.com/efe7dee25c12d6bc5de9e6c7cad91f29f900a8b72d5f1bac1ffa4c3c351f1458/image-jpeg/cardboard%20prototype.jpg)

Then I started designing the main driver piece that will create the linkage in CAD and this took much much longer than originaly anticpated, at least when compared to the cardboard prototype
It was also a very complicated piece to design but when I finished, it looked better than I thought it would
![](https://fabricate.hackclub-assets.com/fe587201d261513dec9e49d4aef71522540084b824195a5fd26fb9416b55310c/image-png/new%20linkage%20mechanism.png)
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
![](https://fabricate.hackclub-assets.com/bc4b3488d3d22f99c9501b76df222c3c9383e0eaa91d59c69c2b9475d73ee08f/image-png/femur%2C%20tibia%20and%20foot.png)

I really love this design as it looks so much cooler than my original one and is also going to look much more aesthetically pleasing which is what I was going for
I am going to build the quadruped out of this leg rather than the old one

**Total time spent: 9h 30m**

# December 5, 2026 (entry 3): Assembled leg design v2
<!-- fabricate:entry 4762 -->

After finishing v2 of the leg design, I then created and assembly and this was perhaps the most enjoyable part of the deisgn process as seeing everthing coming together was amazing
Although there were times when I used the wrong mates and created something weird, it didn't take me too long to fix the little mistakes
The assembly didn't take nearly as long as I thought it would, at least when compared to the time it took me to design it
The finished assembly looks just as good as I hoped it would, if not even better which was a win for me as I put a lot of effort into making it look good
![](https://fabricate.hackclub-assets.com/8b00da80e29dce1d0c00624ed0ec48b9562346301005838fc88ef6f5cd64d073/image-png/isometric%20view.png)
![](https://fabricate.hackclub-assets.com/e698301b3ff9bbc6259b1e7bf2a746e3ab36b6a6744eab3ef3059d93b5bbc545/image-png/right%20view.png)

I also created an exploded view which wasn't needed whatsoever but looks cool :)
![](https://fabricate.hackclub-assets.com/11ee07fc43fad44e195d4d0cd2701531ece99bae342d55bcafb53d32e79d9ddb/image-png/exploded%20view.png)

**Total time spent: 1h 30m**
