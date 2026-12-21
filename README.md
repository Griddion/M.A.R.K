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

## PCB
I decided to use a PCB for this project because it greatly simplifies the electronics and actuall uses less bulky parts 
I designed it in KiCad because KiCad is probably one of the best PCB designing softwares out there in my opinion

This involved me creating some custom symbols and footprints for the things like the ESP32 board, PCA9685 servo driver, etc
Designing custom symbols and footprints is actually very easy and was quite fun to do

This is the schematic diagram for the PCB:
<img width="1226" height="464" alt="power section" src="https://github.com/user-attachments/assets/fbd31375-60e8-43bf-8b04-66c7ee1207c7" />
<img width="902" height="835" alt="updated sensors wiring" src="https://github.com/user-attachments/assets/d4744dcb-8ca6-4c8d-8dc2-a792c3b910a5" />
<img width="546" height="552" alt="updated ESP32 wiring" src="https://github.com/user-attachments/assets/fb5e5dbe-7532-4aea-a125-9c3fa98137fb" />
<img width="1101" height="575" alt="servo wiring" src="https://github.com/user-attachments/assets/23710837-68c1-4866-a4d5-47eeba6121ae" />
<img width="1014" height="826" alt="PCA9685 wiring" src="https://github.com/user-attachments/assets/bd2124a8-5277-49ed-bb87-e3216defcbf1" />
<img width="429" height="551" alt="voltage divider" src="https://github.com/user-attachments/assets/5fdffd21-f5c3-4a2a-b819-08d65074a84b" />

The routed PCB and 3D view:
<img width="1304" height="720" alt="routed PCB v2" src="https://github.com/user-attachments/assets/848f46e6-ff68-450e-bd09-efad08608082" />
<img width="907" height="508" alt="updated 3D view" src="https://github.com/user-attachments/assets/a6cf5bd0-8f27-496a-9222-8b34d7ae0f99" />

## BOM
[BOM.csv](https://github.com/user-attachments/files/36669335/BOM.csv)
Part,Required Quantity,Package quantity,Package price, Estimated individual price ,Shipping, Total price ,Link,Vendor,Extra information
2200uF electrolytic capacitor,3,10, £1.75 , £0.18 ,Free, £1.75 ,https://www.aliexpress.com/item/1005006186858370.html,Aliexpress,
100nF ceramic capacitor,11,100, £1.22 , £0.01 ,Free, £1.22 ,https://www.aliexpress.com/item/1005009806690692.html,Aliexpress,
10uF electrolytic capacitor,1,40, £1.52 , £0.04 ,Free, £1.52 ,https://www.aliexpress.com/item/1005011811368397.html,Aliexpress,
XT60PB-M connector,3,1, £1.13 , £1.13 ,Free, £3.39 ,https://www.aliexpress.com/item/1005004860327068.html,Aliexpress,
Male pin headers,70,400, £1.77 , £0.00 ,Free, £1.77 ,https://www.aliexpress.com/item/1005010759653046.html,Aliexpress,The package contains 10x 40-pin of each gender
Female pin headers,100,400, £1.77 , £0.00 ,Free, £1.77 ,https://www.aliexpress.com/item/1005010759653046.html,Aliexpress,It's the same package as the one for the male because it contains 10x 40-pin pin headers of each gender
AMG8833 thermal sensor,1,1, £17.59 , £17.59 , £2.87 , £20.46 ,https://www.aliexpress.com/item/4001191996280.html,Aliexpress,
MPU6050 IMU,1,1, £1.40 , £1.40 ,Free, £1.40 ,https://www.aliexpress.com/item/1005007169577953.html,Aliexpress,
VL53L0X laser ranging sensor,4,1, £1.17 , £1.17 ,Free, £5.85 ,https://www.aliexpress.com/item/1005006860737719.html,Aliexpress,The reason the total price is £5.85 is because I am going to buy 5 just in case one is defective
HLK-LD2450 human presence sensor,1,1, £5.09 , £5.09 ,Free, £5.09 ,https://www.aliexpress.com/item/1005007198006311.html,Aliexpress,
INMP441 MEMS microphone,2,5, £4.71 , £0.94 ,Free, £4.71 ,https://www.aliexpress.com/item/1005009213592784.html,Aliexpress,
AHT20+BMP280 environmental sensor,1,1, £0.97 , £0.97 ,Free, £0.97 ,https://www.aliexpress.com/item/1005006982266802.html,Aliexpress,
TCA9685 I2C multiplexer,1,1, £1.17 , £1.17 ,Free, £1.17 ,https://www.aliexpress.com/item/1005008598660767.html,Aliexpress,
MP1584EN buck converter,1,5, £2.27 , £0.45 ,Free, £2.27 ,https://www.aliexpress.com/item/1005010535958276.html,Aliexpress,
ESP32 Devkit V4,1,1, £3.84 , £3.84 ,Free, £3.84 ,https://www.aliexpress.com/item/1005007820190456.html,Aliexpress,
PCA9685 PWM servo driver board,1,1, £2.37 , £2.37 ,Free, £2.37 ,Already owned,,I already have this
100k resistors,1,600, £1.97 , £0.00 ,Free, £1.97 ,https://www.aliexpress.com/item/1005006706508149.html,Aliexpress,
20k resistors,1,600, £1.97 , £0.00 ,Free, £1.97 ,https://www.aliexpress.com/item/1005006706508149.html,Aliexpress,
KCD2-201-B toggle switch,1,3, £2.03 , £0.68 ,Free, £2.03 ,https://www.aliexpress.com/item/1005005814871991.html,Aliexpress,
25kg servo,12,1, £6.79 , £6.79 ,Free, £81.48 ,https://www.aliexpress.com/item/1005006887552361.html,Aliexpress,
Aluminium servo arm,4,4, £2.89 , £0.72 ,Free, £2.89 ,https://www.aliexpress.com/item/4000870666752.html,Aliexpress,
Round metal servo horm,8,5, £2.15 , £0.43 ,Free, £4.30 ,https://www.aliexpress.com/item/1005007361411594.html,Aliexpress,
M3 bearing - 623zz,12,20, £2.05 , £0.10 ,Free, £2.05 ,,Aliexpress,
M3 rod end bearing,16,10, £3.37 , £0.34 ,Free, £6.74 ,https://www.aliexpress.com/item/1005006995866051.html,Aliexpress,
M3 16mm threaded rod,4,25, £2.36 , £0.09 ,Free, £2.36 ,https://www.aliexpress.com/item/1005008647594308.html,Aliexpress,
M3 85mm push rod,4,10, £4.29 , £0.43 ,Free, £4.29 ,https://www.aliexpress.com/item/32468820900.html,Aliexpress,
6mm M2 screws,4,50, £0.90 , £0.02 ,Free, £0.90 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
6mm M2.5 screws,2,50, £0.90 , £0.02 ,Free, £0.90 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
6mm M3 screws,8,40, £1.06 , £0.03 ,Free, £1.06 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
8mm M3 screws,64,40, £1.06 , £0.03 ,Free, £2.12 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
10mm M3 screws,4,40, £1.30 , £0.03 ,Free, £1.30 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
12mm M3 screws,24,40, £1.30 , £0.03 ,Free, £1.30 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
14mm M3 screws,12,40, £1.49 , £0.04 ,Free, £1.49 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
16mm M3 screws,4,40, £1.47 , £0.04 ,Free, £1.47 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
20mm M3 screws,12,40, £1.73 , £0.04 ,Free, £1.73 ,https://www.aliexpress.com/item/4000784829771.html,Aliexpress,All screws are from the same store/order page
M3 washer,100,50, £1.34 , £0.03 ,Free, £2.68 ,https://www.aliexpress.com/item/1005002046188859.html,Aliexpress,
M3 heat set inserts,100,200, £3.89 , £0.02 ,Free, £3.89 ,https://www.aliexpress.com/item/1005006838108683.html,Aliexpress,
iMax B6 Lipo battery charger,1,1, £16.62 , £16.62 ,Free, £16.62 ,https://www.aliexpress.com/item/1005009609686432.html,Aliexpress,
80W UK power adapter - for iMax B6,1,1, £4.69 , £4.69 ,Free, £4.69 ,https://www.aliexpress.com/item/1005009920632452.html,Aliexpress,
3s 2200mAh Lipo battery,1,2, £31.19 , £15.60 ,Free, £31.19 ,https://www.aliexpress.com/item/1005007432989554.html,Aliexpress,
Lipo safe charging bag,1,1, £2.57 , £2.57 ,Free, £2.57 ,https://www.aliexpress.com/item/1005006949827877.html,Aliexpress,
Multimeter,1,1, £3.77 , £3.77 ,Free, £3.77 ,https://www.aliexpress.com/item/1005007530336684.html,Aliexpress,
1m 12AWG 2-pin wire,1,1, £3.79 , £3.79 ,Free, £3.79 ,https://www.aliexpress.com/item/1005008409314314.html,Aliexpress,
1m 18AWG 2-pin wire,1,1, £1.36 , £1.36 ,Free, £1.36 ,https://www.aliexpress.com/item/1005008409314314.html,Aliexpress,
300W 20A buck converter,1,1, £3.40 , £3.40 ,Free, £3.40 ,https://www.aliexpress.com/item/1005006068517950.html,Aliexpress,
Lipo buzzer alarm,1,1, £1.69 , £1.69 ,Free, £1.69 ,https://www.aliexpress.com/item/32723129432.html,Aliexpress,
Female spade connector,2,10, £1.99 , £0.20 ,Free, £1.99 ,https://www.aliexpress.com/item/1005004493230896.html,Aliexpress,
Heat shrink tubing,2,164, £0.81 , £0.00 ,Free, £0.81 ,https://www.aliexpress.com/item/1005006863956051.html,Aliexpress,
50g 0.8mm 63/37 solder,1,1, £4.33 , £4.33 ,Free, £4.33 ,https://www.aliexpress.com/item/1005012987943202.html,Aliexpress,
Breadboard,1,1, £1.59 , £0.59 ,Free, £1.59 ,https://www.aliexpress.com/item/1005007345339483.html,Aliexpress,I'm getting this to use to prototype the electronics so I can confirm everything works before using or ordering the PCB
Male XT60 connector,1,5, £1.37 , £1.37 ,Free, £1.37 ,https://www.aliexpress.com/item/1005006966165783.html,Aliexpress,The package consits of 5 pairs of male and female connectors
Female XT60 connector,3,5, £1.37 , £1.70 ,Free, £1.37 ,https://www.aliexpress.com/item/1005006966165783.html,Aliexpress,This is the same package as that of the male one because the package consits of 5 pairs of male and female connectors
M-F jumper wires,54,30, £2.82 , £0.09 ,Free, £5.64 ,https://www.aliexpress.com/item/1005007205694593.html,Aliexpress,"The package consits of 30x M-M, M-F and F-F each"
F-F jumper wires,56,30, £2.82 , £0.09 ,Free, £5.64 ,https://www.aliexpress.com/item/1005007205694593.html,Aliexpress,"This is the same package as that of the male one because the package consits of 30x M-M, M-F and F-F each"
Multifunctional crimping tool,1,1, £3.25 , £3.25 ,Free, £3.25 ,https://www.aliexpress.com/item/1005005255659484.html,Aliexpress,This tool can crimp as well as cut and strip wires
Soldering helping hands,2,4, £1.43 , £0.36 ,Free, £1.43 ,https://www.aliexpress.com/item/1005012095575767.html,Aliexpress,This is to help me hold the PCB up while I solder the components on it
PCB,1,5, £7.11 , £1.42 , £5.12 , £12.23 ,JLCPCB,JLCPCB,The minimum you can order is 5 and it's quite cheap anyway. The cheapest shippin is £5.12 and takes 8 - 12 days
1kg Orange PETG filament,1,1, £12.87 , £12.87 ,Free, £12.87 ,https://www.ebay.co.uk/itm/136050799761?var=435126553116,eBay,PETG is used because it's cheap and strong and quite light
1kg Black PETG filament,1,1, £11.93 , £11.93 ,Free, £11.93 ,https://www.ebay.co.uk/itm/136050799761?var=435126553035,eBay,The robot is designed in orange and black to reflect S.A.R. theme
250g Black TPU filament,1,1, £7.97 , £7.97 ,Free, £7.97 ,https://www.aliexpress.com/item/1005006860861474.html,Aliexpress,TPU of the foot to provide grip
1kg PLA filament,1,1, £13.38 , £13.38 ,Free, £13.38 ,https://www.ebay.co.uk/itm/136050799761?var=435126553016,eBay,PLA for prototyping before printing in PETG for the actual thing
,,,,,,,,,
,,,,,,,,,
Grand Total,,,,, £7.99 , £340.98 ,,,
