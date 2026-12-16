---
title: "bigbeater"
github: "https://github.com/lidmasina123/big-beater-3lb"
description: "a 3lb combat robot  with 4w driwe for the most control posable  and a large weapon maximized for inesia  i am making this bc me and my frends ar each making a combat robot and wil  fight with it later on and i wanted to  realy lock in and dominate them and research the most dom inant arcatype  which is  4w driwe eggbeater   like pinevictus  who is the world champion now "
created_at: "2026-12-03"
total_time: "30h 6m"
---

# December 3, 2026: research and first cad
<!-- fabricate:entry 4494 -->

Today I researched some of the most competitive combat robots and noticed that one of the most consistently successful robot types is the four wheel drive eggbeater spinner.

I think there are two main reasons for this. First, four wheel drive makes the robot very stable and provides a lot of traction, allowing it to control matches more effectively. Second, the eggbeater weapon concentrates most of its weight around the outside of the spinning mass, which maximizes rotational inertia and allows it to deliver more powerful hits.

Because of this, I decided to design my own four wheel drive eggbeater robot.

Choosing the Components

After some research, I selected the following components:

Drive motors: Just Cuz Robotics Blitz Lite motors. They are small but powerful and should provide plenty of drive power. Weapon motors: Two SunnySky X2814 brushless motors. ESCs: Two Repeat Robotics AM32 Dual Brushless ESCs. Battery: GAONENG GNB LiHV 4S 15.2V 1300mAh 120C LiPo battery.

These component choices may change as the design develops and I learn more about the robot's requirements.

After selecting the components, I proceeded to find CAD models for them.

Weapon motor: https://grabcad.com/library/repeat-2836-brushless-outrunner-motor-1

Drive motor: https://grabcad.com/library/blitz-lite-1604-brushless-gearmotor-for-combat-robotics-1

ESC: https://grabcad.com/library/repeat-am32-dual-brushless-drive-esc-1

I had to design the battery model myself

After gathering all of the CAD models, I imported the components into one CAD design and started arranging them to find a good layout for the robotimage

Then I started creating the first block CAD model of the robot's chassisimage

![](https://fabricate.hackclub-assets.com/d838a125e8620c487e5cf7f899344a91303e6c14012770dcb42b33ae89ec73dd/image-webp/Screenshot%202026-06-16%20145501.webp)
![](https://fabricate.hackclub-assets.com/0b609fd984af2c0fb1bd5c0e75ae9dc6575bce0441448eeac405949853ba0190/image-png/Screenshot%202026-06-16%20145510.png)
![](https://fabricate.hackclub-assets.com/fbfa2fd876865cc40d5de9feed730b773abfe6b4e78193fba3b6fd38cb1395b8/image-webp/Screenshot%202026-06-16%20141749.webp)

**Total time spent: 5h**

# December 3, 2026 (entry 2): changes
<!-- fabricate:entry 4495 -->

After some more research, I decided to replace the two SunnySky motors with a Repeat Robotics 2836 brushless motor. It was about two times cheaper while providing similar power and being more compact.

![](https://fabricate.hackclub-assets.com/06a2a33f8c35a029ba2bba301774d632395a397452370ecfcce607c0a30c6feb/image-png/Screenshot%202026-06-16%20164143.png)

**Total time spent: 30m**

# December 3, 2026 (entry 3): more changes
<!-- fabricate:entry 4496 -->

I also switched the battery to a GAONENG GNB LiHV 4S 15.2V 720mAh 100C XT30 LiPo battery because it is smaller and lighter while still providing more than enof

![](https://fabricate.hackclub-assets.com/0cf416e8fbfa078c032a9b328f3a4a543758746c5c1189cc833552216044bb09/image-webp/Screenshot%202026-06-16%20165609.webp)

**Total time spent: 24m**

# December 3, 2026 (entry 4): wepon esc
<!-- fabricate:entry 4497 -->

Since I am now using only one weapon motor, I decided to use a Flycolor Francy 2 50A BLHeli_32 3–6S Brushless ESC for the weapon system. It is capable of handling the power requirements of the motor

![](https://fabricate.hackclub-assets.com/6581e9c8fd3bc995aa09fbb8017610f447341597c2118dc634e28efd147d5e79/image-webp/Screenshot%202026-06-16%20170154.webp)

**Total time spent: 12m**

# December 3, 2026 (entry 5): eggbeater
<!-- fabricate:entry 4498 -->

This session, I designed the eggbeater weapon. First, I thought about how such a weapon could be manufactured.

I came to the conclusion that it would need to be machined either with a CNC mill or a wire EDM machine.

The easier method would likely be wire EDM. The manufacturing process would be to first cut the internal pocket and then flip the part and cut the outer profile.

After that, I started designing the weapon itself. I looked at the eggbeaters used by other successful robots. For example, the reigning world champion Pine Victus has several features that I found interesting.

First, it uses an asymmetrical eggbeater design. This allows the weapon to spin quickly while still having a lot of bite.

Second, it has a second tooth. If the weapon has too much bite, it can instead hit with the second tooth, which is located on the opposite side and closer to the center.

Third, it has a high rake angle, which helps throw opponents upward rather than forward.

I used these ideas as inspiration when designing my own eggbeater weap

The first version was too thin, and I could not get it properly balanced. I also wanted the weapon to be heavier to increase its energy storage.

imageimage

In the second version, I fixed these issues by increasing the thicknes of the weapon and adjusting the shape to improve balance

![](https://fabricate.hackclub-assets.com/4da38f5de92cc50ddb410b47e171d62816e782d108c05c3617f50a78fbf0e36b/image-webp/Screenshot%202026-06-17%20180113.webp)
![](https://fabricate.hackclub-assets.com/91df56c9f5805166764580e00975ed4981ea67c8eace7e520b61ef172af28a0a/image-webp/Screenshot%202026-06-17%20180031.webp)
![](https://fabricate.hackclub-assets.com/96efb7e4a0cfbb85eaa03493c1b185388b37b4c1111fed27718264ec536c48dd/image-webp/Screenshot%202026-06-17%20173028.webp)

**Total time spent: 2h**

# December 3, 2026 (entry 6): mounting motors
<!-- fabricate:entry 4499 -->

The drive motors will be mounted with carbon fiber plates. This provides a rigid mounting point for the motors. If they were mounted directly to the main rails, the rails could bend under load.imageThe weapon motor will be mounted in an aluminum mount. This acts as a heat sink, helping the motor stay cooler and allowing the weapon to maintain full power for longer.

![](https://fabricate.hackclub-assets.com/fce9db3d0c05a1e0b9975ec971e55ba7872fa87214de691cd881f3e7b89e267a/image-webp/Screenshot%202026-06-17%20191701.webp)
![](https://fabricate.hackclub-assets.com/b86977c62ba0c8b5cdeb16e2ff038a5772268d43137517038f6501b27c2c6251/image-webp/Screenshot%202026-06-17%20191653.webp)

**Total time spent: 36m**

# December 3, 2026 (entry 7): wheels and speed
<!-- fabricate:entry 4500 -->

imageThis session, I was designing the drivetrain. Initially, I was using a 15T pulley on the motor and a 22T pulley on the wheel. This provided a small reduction, resulting in a wheel speed of around 100 RPM. With 38 mm wheels, the robot's maximum speed was only about 2.35 m/s.

This is roughly the same speed as one of my antweight robots, which I felt was far too slow for a 3 lb robot.

I had two options: switch to a 6S battery or use different motors. In the end, I chose different motors. For about the same price, I could use Blitz Pro 2306 motors, which provide roughly twice the power.

However, this required me to almost completely redesign the robot.

I also decided to mount the motor directly to the wheel. This makes the robot more compact, simpler, and eliminates the need for the belt reduction system.

Here is the first implementation of this new design.

image

I also changed the battery to a GAONENG GNB 4S 14.8V 1100mAh 120C battery because it offers a higher discharge rate and longer runtime.

imagemounted the motors

With this new setup, I will be using 55 mm wheels. The Blitz Pro motors spin at around 2000 RPM on 4S, giving the robot a theoretical top speed of about 5.8 m/s. This is much faster than the previous design and should give the robot excellent mobility around the arena.

![](https://fabricate.hackclub-assets.com/bb8a2c57c2035f4c991f3d6a2f5794a5ee7b7a8143aa1855da3dbe4cf2880ed0/image-webp/Screenshot%202026-06-17%20202246.webp)
![](https://fabricate.hackclub-assets.com/d68521ce6769fdcdaf0d5421d501e12fe56f78a9569e1baf7aabef3711847688/image-webp/Screenshot%202026-06-18%20002741.webp)
![](https://fabricate.hackclub-assets.com/87cb176577e4a27fb938cbf1e357fbd1a62b6f4505d0c5029c82eeb8d1a4984d/image-webp/Screenshot%202026-06-18%20012051.webp)

**Total time spent: 3h 12m**

# December 3, 2026 (entry 8): wheels again
<!-- fabricate:entry 4501 -->

imageimageNow that the drive motor is directly attached to the wheels, the wheels need to be both durable and capable of absorbing impacts.

One thing I noticed is that on Pine Victus, the wheels can separate from the hubs during very hard impacts, while the pulley remains attached. This means the front wheels stay connected to the robot even after a major hit.

The wheels separate instead of transferring the impact into the shaft and potentially bending it.

I decided to implement a similar idea in my design. I added a 0.4 mm gap between the pulley and the wheel, connected by several 0.8 mm thick breakaway links. The goal is for the wheel to separate under extreme impacts while keeping the pulley attached.imageHowever, I still need to test this design to find the right balance between keeping the wheel securely attached during normal driving and allowing it to separate when hit hard. and the wheels hold on to tme motor with Repeat robotics Gold Screw Hub

![](https://fabricate.hackclub-assets.com/c71180595c085041ba7bfa43cc09bed210015c75e1658b0b6322ebce3b55f5e4/image-webp/Screenshot%202026-06-18%20125049.webp)
![](https://fabricate.hackclub-assets.com/1fe590fcfc1fb2cfe0fdf9da3cf21e1a4ff6195848b83a7a2665b1f6ccf94fc6/image-webp/Screenshot%202026-06-18%20125026.webp)
![](https://fabricate.hackclub-assets.com/08e895b184db5f8fb53b158faf2e9befe158c714f01a3dd0e1b9d0b9d950501a/image-webp/Screenshot%202026-06-18%20125426.webp)

**Total time spent: 2h**

# December 3, 2026 (entry 9): front wheels
<!-- fabricate:entry 4502 -->

The wheels will rotate on 6×10×10–14×2 mm brass bushings and be mounted using 12 mm long 6mm shoulder bolts.

The front wheels are smaller than the rear wheels because they are easier to armor and help reduce the overall weight of the robot

![](https://fabricate.hackclub-assets.com/d0a0224e2791b85a1996cfe249e87cbaaf0432807ac7f8e8c8ca422c87d6b8ec/image-webp/Screenshot%202026-06-18%20151712.webp)

**Total time spent: 30m**

# December 3, 2026 (entry 10): front armor
<!-- fabricate:entry 4503 -->

I designed the front armor, which also serves as the mounting point for the forks.
![image](https://fabricate.hackclub-assets.com/0b54e975bd8f466f9c7de19254d3a3ca3cba2f5112ba80ad654e0c8c1503c47c/image-webp/Screenshot%202026-06-18%20154512%20%281%29.webp)
I also started adding pockets to the main rails to reduce the weight of the robot
![image](https://fabricate.hackclub-assets.com/d5bd910e751a8a727f371fb0d934524cca3324b37f6093b37e707a5f777b057f/image-webp/Screenshot%202026-06-18%20154346%20%281%29.webp)

**Total time spent: 54m**

# December 3, 2026 (entry 11): lots of changes
<!-- fabricate:entry 4504 -->

I really wanted to use a 6S battery. To make this possible, I had to redesign the chassis to fit the larger GAONENG GNB LiHV 6S 22.8V 850mAh 120C battery.

The main change is that the top plate is no longer parallel to the ground. This creates enough space for the larger battery while also giving the robot a unique appearance that differs from the traditional shape of most four-wheel-drive eggbeater robots.
![image](https://fabricate.hackclub-assets.com/25bd4dcbe96213e0c104737fa2fe1c78bb8931003c4ed12e39a141938a4338c1/image-webp/Screenshot%202026-06-19%20191448%20%281%29.webp)
I also switched the weapon motors to dual T-Motor Velox V2207 motors because they can reliably handle 6S voltage.

Another reason for using two motors is reliability. I have noticed that many robots lose fights because their weapon motor fails. By using two motors, the weapon can continue operating even if one motor is damaged, reducing the chance of a single failure disabling the entire weapon system.
![image](https://fabricate.hackclub-assets.com/a1365b59f9decb896bdce855313aa15a5e9a80c4c89cf8def06e05d0b371d1d3/image-webp/Screenshot%202026-06-19%20192042%20%281%29.webp)

**Total time spent: 2h 30m**

# December 3, 2026 (entry 12): nevemind
<!-- fabricate:entry 4505 -->

After some more layout work, it turned out that I could still fit the 6S battery while keeping the traditional chassis layout. I decided to switch back to this design because it allows the battery to be changed without removing the entire top plate, making maintenance much easier between fights.

![](https://fabricate.hackclub-assets.com/6c7361dedb6b2bfa945fe813474518cd4a4b4c1a9ba09a6f7d2bc4ed8dd10f46/image-webp/Screenshot%202026-06-19%20215259.webp)
![](https://fabricate.hackclub-assets.com/3ab3426be5e338333fd87fb3b32240d5a323a4430c429d2090c22cfe8bb51424/image-webp/Screenshot%202026-06-19%20215618.webp)

**Total time spent: 1h**

# December 3, 2026 (entry 13): mounting motrors
<!-- fabricate:entry 4506 -->

![image](https://fabricate.hackclub-assets.com/428cdc5a5777beea80702b07fc5793e3e40ccc8bcd78be5b074df1931260f305/image-webp/Screenshot%202026-06-19%20225320.webp)This session, I mounted the weapon motors. At first, I wanted to mount them using a single-piece mount, but that would have made installation and maintenance more difficult.

Instead, I chose a two-piece design. This makes the motors easy to remove and replace if needed. The pocket in the middle also provides space for the MR30 connectors![image](https://fabricate.hackclub-assets.com/46ecd304ee70c14c20aad82c522a36a1bcfb2ba8d985837004ebbc155ef46a0e/image-webp/Screenshot%202026-06-19%20225414.webp)
Ideally, these mounts would be made from aluminum so they can act as heat sinks

**Total time spent: 36m**

# December 3, 2026 (entry 14): top plates
<!-- fabricate:entry 4507 -->

The top plates for the robot will be made from 1.5 mm carbon fiber sheets. These carbon fiber plates add rigidity to the chassis while keeping the weight lowht.

![](https://fabricate.hackclub-assets.com/263a251f8aab8936beb989846c24e081e497ac502ad228213924f20448ef2e5c/image-webp/Screenshot%202026-06-19%20230747.webp)

**Total time spent: 30m**

# December 3, 2026 (entry 15): weapon
<!-- fabricate:entry 4508 -->

I wanted to see how much it would cost to manufacture the weapon, so I uploaded the design to PCBWay for a quote. It turned out that the weapon would cost around $160 to make, which is far more than I wanted to spend.

Because of this, I started researching alternative weapon designs that would still have high rotational inertia while fitting within my frame. I eventually settled on a dual-disk setup.

I then began designing the new weapon. I wanted to maintain as much inertia as possible, so I concentrated most of the weight near the outer edges of the disks.

The two weapon disks will be connected using six M4 steel standoffs. Altogether, the complete weapon assembly should weigh around 300 g, which is right in my target range.


weapon can be cut as a 2D profile by a local fabrication shop, the same place that will cut the forks. The estimated cost for both the weapon and the forks is around €75, which is more than twice as cheap as the original design.

![](https://fabricate.hackclub-assets.com/75ab97300f3e0bb634d78e2e086efea0f87b4a442d95695f1db11547de46d564/image-webp/Screenshot%202026-06-20%20143339.webp)
![](https://fabricate.hackclub-assets.com/2c00c9b2139d4f2e675c1cb6512d616b579f5015995408845057729736b05191/image-webp/Screenshot%202026-06-20%20143328.webp)
![](https://fabricate.hackclub-assets.com/1f48b7364042ca8bdf1b3a3c2451e1d3d918e927a37e732dd070ec7519d30a00/image-webp/Screenshot%202026-06-20%20143323.webp)
![](https://fabricate.hackclub-assets.com/64e6c9c2fa31959a54366b88631227b0c18ffc1ef4fc092f42603316e0c06b3b/image-webp/Screenshot%202026-06-20%20140448.webp)

**Total time spent: 2h 30m**

# December 3, 2026 (entry 16): more weapon
<!-- fabricate:entry 4509 -->

I designed the weapon pulleys, and the new gear ratio is 5.5:10.

With a 1750 KV motor running on 6S, the weapon should reach around 23,100 RPM. This gives a tip speed of about 348 km/h, which is a very high speed for a 3lb combat robot weapon.

![](https://fabricate.hackclub-assets.com/edd1d8580437e56045067dd2fb2b7e141bd2becc17f328440ca8d1061d3ba0e2/image-webp/Screenshot%202026-06-20%20184550.webp)

**Total time spent: 30m**

# December 3, 2026 (entry 17): more wepon
<!-- fabricate:entry 4510 -->

The weapon will be mounted on a 10 mm × M8 × 110 mm shoulder bolt. Many successful builders use this type of setup, so it should provide a strong and reliable mounting solution.
and will be rinfing on 10x15x15 needle roler bearings



The weapon drive will use an HTD-3M timing belt, 204 mm long and 6 mm wide

![](https://fabricate.hackclub-assets.com/23916b1628cce96fba840d9487561d1300a084fb01aebc11ae76159e797e708c/image-webp/image.webp)

**Total time spent: 12m**

# December 3, 2026 (entry 18): ading details
<!-- fabricate:entry 4511 -->

This session, I designed the bottom plate and added several pockets 



The bottom plate will be made from 3 mm carbon fiber, providing a good balance of rigidity and low weight.

I also added ears to the design. These allow the robot to drive while upside down. weapon can still touch the ground slightly, helping the robot self-right

 aso these help disapate he shock more evenly in the mainrails

aso changed the forks now they have a hook so i can drag the oponents around the arena 


aso made some side armor but these are mostly to protect the drive belts


and then i worked on my git hub reposetory

![](https://fabricate.hackclub-assets.com/749216d1738509d61b7a7a21765ed677daf1ba9154903b0b5bc53566a5a74f81/image-webp/Screenshot%202026-06-21%20011027.webp)
![](https://fabricate.hackclub-assets.com/f95d691bdf27d37ddef237203b8a6efac4255ee6869e4d363dccfe5257e91f54/image-webp/Screenshot%202026-06-21%20011122.webp)
![](https://fabricate.hackclub-assets.com/f2d6e2966f4c391c29bc8e234d94bc9f184de060760dea55f2e6f7880db589ed/image-png/Screenshot%202026-06-21%20011450.png)
![](https://fabricate.hackclub-assets.com/2a9e3e6267523da34fe2f20de39170f56cd744301fa56d784b75952d9c8e342e/image-webp/Screenshot%202026-06-21%20011602.webp)

**Total time spent: 3h 18m**

# December 3, 2026 (entry 19): MOTOR CHANGES
<!-- fabricate:entry 4513 -->

i noticed that  more pepole where using repeat pros 2004    and since they coud be bought in eu i will use them 
even with the smaler stator they have  more torqe  since the bigger ratio 
i converted to theze motors

![](https://fabricate.hackclub-assets.com/76c1d0e1672f1806f50594f632370a340bac5f0613a4e288928e5e28e588afbf/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-03%20133033.png)

**Total time spent: 30m**

# December 3, 2026 (entry 20): weapon motor
<!-- fabricate:entry 4515 -->

i swiched form the dual motors to a single 2810 1300kv motor as this woud be more space and cost efective and prowide more power  and since i had already bouth this motor 
AND THE WEAPON ESC WILL BE  Vortex 80A ESC by Repeat Robotics as it is made specificly for combat robots and is avalable in eu stor

![](https://fabricate.hackclub-assets.com/6d0e59575d9fb5275200a044d117e96ee1a1d0d22175393e57871128758e6926/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-03%20134624.png)

**Total time spent: 1h 36m**

# December 16, 2026: READ ME
<!-- fabricate:entry 6508 -->

did a lot on the readme  formated it and organized 
and i swiched the bom  and the components now i will use a er4 radiomaster reciver and a tattu 650 mlah 6s batery this shoud be enuf   and saves wheight  

and it is done
 full cad of the bot

![](https://fabricate.hackclub-assets.com/2aeb77f94b99620ca29560874ba104e0a3c511376a72fda1c5cc11966dddf4d3/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-16%20185256.png)
![](https://fabricate.hackclub-assets.com/a6e194f67baef9fdb86d84504b82f58ad6b8cef34c2a7ff781d7a4370ed62fe6/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-16%20184957.png)
![](https://fabricate.hackclub-assets.com/95a4d697f19adc5c4498100513c68cdd3719edc3f42135604774cec16f9f5e68/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-16%20184924.png)
![](https://fabricate.hackclub-assets.com/ed3033871113bbcb38f3110db823110f5dcac88edaf324fecf3d4fb108b56d93/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-16%20184857.png)
![](https://fabricate.hackclub-assets.com/6da2e64074b17644b49a95537a9e9dfef8bfd17293dcd24b4d34c58bfe1555ea/image-png/Ekr%C4%81nuz%C5%86%C4%93mums%202026-12-16%20184821.png)

**Total time spent: 1h 36m**
