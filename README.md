# M.A.R.K (Miniature Autonomous Rescue K-9)
<img width="909" height="746" alt="final assembly" src="https://github.com/user-attachments/assets/9d2fddd9-bcc6-43cf-b31f-2f83d280a94e" />
M.A.R.K is a custom desktop sized quadruped robot that is designed for search and rescue on a consumer budget
It is inspired by other S.A.R quadrupeds out there like the Boston Dynamics spot who also
It's designed to be budget focused and use budget alternative sensors and parts to what they use

It will be equipped with quite a lot of sensors sensors in hope to be able to detect a human in a hypothetical disaster zone
I will also have 'spatial' sensors like laser ranging sensors which can be used to potentially make it autonomous
I have only designed it and havent built it yet because I hope I can get a grant to be able to actually bring M.A.R.K. to life

I'm doing this project because I am interested in robotics and always wanted to build my own robot
I want to use robots to help people, hence the S.A.R. addition

## Sensors for human detection
- HLK-LD2450 human presence radar sensor
- AMG8833 thermal sensor
- INMP441 microphone for listening

These sensors give the robot the ability to search for humans

## Other sensors
- VL53L0X laser rangin sensors
- - This is going to act a proximity sensor for the robot so it can know how close somehting is in case I make it autonomous so it doen;t bump into things
- MPU6050 IMU
- - This is an Inertial Measurement Unit which will be used to check the orientiation of the robot and can be used for balance correction
- AHT20+BMP280 environmental sensor
- - This isn't exactly needed to search for humans but is useful to collect environmental data

## CAD
M.A.R.K. was designed in Onshape
The design is quite simple yet complex as it's very involved and requires careful thought on how things are going to connect with each other
The design of the leg went through 2 iterations and I prefer the second version because it looks much better than the first one and also a bit more mechanically stable

The first design:
<img width="958" height="1300" alt="isometric view" src="https://github.com/user-attachments/assets/198d8ad5-a2a9-4798-bdfb-fe6072e6471b" />
It uses the most basic form of the parallelogtam linkage and doen't look the best

The second version:
<img width="1156" height="1406" alt="isometric view" src="https://github.com/user-attachments/assets/00bd24a1-c6a3-4a63-85d9-36beba478ec8" />
It's more involved in the design due to the curves an all that but it was worth the time it took to design ecause it looks awesome on my opinion

It actually involved me making a cardboad brototype so I can better understand how the design works:
<img width="3072" height="4096" alt="cardboard prototype" src="https://github.com/user-attachments/assets/5b7e7452-d8a1-453c-9781-28522fc0a507" />

The body is split up into different parts so they can be printed off spearately because the body is quite large
<img width="1047" height="717" alt="body" src="https://github.com/user-attachments/assets/0ec8eb33-fec2-430d-b5c9-b1cf899e2ff7" />

I added additional 'slotting pieces' to the body to make assembly hopefully a but better:
<img width="1129" height="628" alt="updated body design" src="https://github.com/user-attachments/assets/5224bbd1-5995-4468-ae81-682d097a7211" />

This is the full assembly of the robot in CAD:
<img width="909" height="746" alt="final assembly" src="https://github.com/user-attachments/assets/14d5b07a-77e9-4554-8c00-f42bae27c3a9" />

The same assembly but without the cover plates or handle and shows the PCB mounted on it:
<img width="1007" height="727" alt="final assembly - open top with PCB" src="https://github.com/user-attachments/assets/289a8088-d154-48d3-a757-e33ae77747d6" />

Link to Onshape:
Leg design v1: https://cad.onshape.com/documents/7825eb21a8a0a5fd88e10e57/w/fb48005fedc6c256cbf3021e/e/812d5141c4e7e3c9c0ea12aa
Leg design v2: https://cad.onshape.com/documents/7d3e2932bf1dfa082b882d88/w/7f1301a09b71244b5e88a656/e/9d50fbde54bc16be06e57b56
Fully assembled design: https://cad.onshape.com/documents/50ea45c7714516b47f923bd3/w/b9c340407827d46af0240a50/e/8be57e89af6171996d13cb52

## PCB
I decided to use a PCB for this project because it greatly simplifies the electronics and actuall uses less bulky parts 
I designed it in KiCad because KiCad is probably one of the best PCB designing softwares out there in my opinion

This involved me creating some custom symbols and footprints for the things like the ESP32 board, PCA9685 servo driver, etc
Designing custom symbols and footprints is actually very easy and was quite fun to do

This is the schematic diagram for the PCB:
<img width="1226" height="464" alt="power section" src="https://github.com/user-attachments/assets/fbd31375-60e8-43bf-8b04-66c7ee1207c7" />
Above is the power section
M.A.R.K. will be powered using a 2200mAh 3s lipo battery
Since every component uses less than this, buck converters will be used to step down the voltage
A 300W 20A buck will be used to step it down to 6.8V for the servos and an MP1584EN will step it down to 5V for the ESP32 and other 5V components
<img width="902" height="835" alt="updated sensors wiring" src="https://github.com/user-attachments/assets/d4744dcb-8ca6-4c8d-8dc2-a792c3b910a5" />
<img width="546" height="552" alt="updated ESP32 wiring" src="https://github.com/user-attachments/assets/fb5e5dbe-7532-4aea-a125-9c3fa98137fb" />
<img width="1101" height="575" alt="servo wiring" src="https://github.com/user-attachments/assets/23710837-68c1-4866-a4d5-47eeba6121ae" />
<img width="1014" height="826" alt="PCA9685 wiring" src="https://github.com/user-attachments/assets/bd2124a8-5277-49ed-bb87-e3216defcbf1" />
<img width="429" height="551" alt="voltage divider" src="https://github.com/user-attachments/assets/5fdffd21-f5c3-4a2a-b819-08d65074a84b" />

The routed PCB and 3D view:
<img width="1304" height="720" alt="routed PCB v2" src="https://github.com/user-attachments/assets/848f46e6-ff68-450e-bd09-efad08608082" />
<img width="907" height="508" alt="updated 3D view" src="https://github.com/user-attachments/assets/a6cf5bd0-8f27-496a-9222-8b34d7ae0f99" />
