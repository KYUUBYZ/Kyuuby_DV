---
title: "Kyuuby DV"
github: "https://github.com/KYUUBYZ/Kyuuby_DV"
description: "Kyuuby DV (Displaceable Visual)\n\nIm building a small but functional drone, its design it's inspired by the Tom Clancy's Rainbow Six Siege drone. \nIt will have a 3D printed enclosure and TPU printed wheels, using DC motors to move and of course a camera and a local hosted web app so you can see from its Visual (main concept of the project is having a Displaceable Visual)."
created_at: "2026-11-19"
total_time: "22h"
---

# November 19, 2026: I started researching for Kyuuby DV

(From this point ahead i'm gonna start shorting "Kyuuby DV" in "KDV")
# I started researching for components
I did a lot of calculations on how much Torque i would need to get it to move on the slopes i plan to drive it through and i kind of done all the preparation it needs.

I looked for the batteries, i chose to *use 3.7V 1500mah batteries* and in the next timelapse/devlog i will look for a voltage step up (3.7V nominal to 12V) for the motors.

I plan to use N20 DC motors because they work at 12 volts, so i get more torque. And i gave a quickly look at the ESP32-WROOM MCU (the brain im gonna use for KDV), but nothing special.

---

I've written a file on all the calculation i did, its a .md file :

![](https://fabricate.hackclub-assets.com/6f477b371487c08a45d4465a1918c20bb77fa76533637c4a47ebb432971397d5/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/NfpdUkaFdrAE

**Total time spent: 3h**

# November 20, 2026: I started researching for Kyuuby DV

## In this session i almost finished looking for the right components, i chose to use an ESP32-P4 as main chip for KDV, i took the time to carefully look at datasheets and value of the components and this is the rough BOM:

-  ESP32-P4NRW32X
- ESP32-C5HF4 (The dedicated wifi chip because the P4 sacrifices wifi and BL for power)
- L298N (motors driver)
- diymore OV5640 160° (5MP Camera)
- TPS61087 (3.3V to 12V step up)
- GA12-N20 x2 (DC motors)
- Dual Band Antenna (i dont have a specific name for this one cuz they're almost all the same)

And that's it, i'm almost done with the theoretical part of KDV, in not much time (est. 1 day) i should be able to get started one the Schematic.

![](https://fabricate.hackclub-assets.com/3544863aa5dd9056925e0f772e53a5387e423a26f6709e69dc56436e05c388ea/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/xPhZAIVUoupc

**Total time spent: 3h 6m**

# November 24, 2026: Big changes in KDV

In these 2 sessions of KDV i did a lot of researches and came to this end:
I need both more computational power and better video encoder if i want 4k 30fps.

the first Lapse is just me looking and despairing for the ESP32-P4, watching every possible European site i could find. Long story short: it was a big waste of time.

So, i made a decision, which is to completely change KDV's Computational system, going for a RV1126, an advanced SoC with a better video encoder and NPU so i can add AI-based objects and people relevation.
The problem is that i have to re-think things like the whole system (luckily not the motors) but it won't be a problem because i asked to Rockchip electronics (the RV1126's producers) for the Reference designs.

Timelapse: https://lapse.hackclub.com/timelapse/K4xRjqCgv3M3
Timelapse: https://lapse.hackclub.com/timelapse/hQ_eqRQE1YvU

**Total time spent: 2h 48m**

# December 3, 2026: Started KDC's schematic

# In this session of KDV,
# i officially started building the schematic for the RV1126, and i realized it is gonna take a while to build.

### For reference, i used the Reference designs of this link here: https://www.96boards.org/documentation/consumer/tb-96aiot-1126ce/hardware-docs/files/tb-96aiot-1126ce-schematics.pdf

### And this is its datasheet: https://rockchip.fr/RV1126%20datasheet%20V1.4.pdf

I did the main power symbols that administrate the NPU, CPU, VEPO and LOGIC:
![](https://fabricate.hackclub-assets.com/f3a9fb8c925fffce83a90e501db08fab1f7f1d384ee9c3d62428e9326fed729c/image-png/image.png)


---

### And i Stopped at building the VSSs (GNDs pins) symbols:

![](https://fabricate.hackclub-assets.com/83f3e6ba7bffb9348dfbce6d95a1f98e86963507ead58fe3a4b707f8924d470a/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/FUg7PMqD8goU

**Total time spent: 54m**

# December 7, 2026: Finished the DDR controller symbol

In this session i finally found the camera module i will use for KDV : the SONY IMX415-MIPI-CS!!
It's a 8MP sensor with integrated IR cut filter so it's perfect for both dark and bright enviroments.

I then finished the ddr controller symbol, this is how it looks: 

![](https://fabricate.hackclub-assets.com/a1523e93b7d8b7de770ddf8ceb554dfe4e59fe6f443bd420401e2db5340ded58/image-png/image.png)

As for now, im very proud of how my project is going, it's gonna look beautiful, when it will make its firsts meters.

Timelapse: https://lapse.hackclub.com/timelapse/cdZNqCTIAvil
Timelapse: https://lapse.hackclub.com/timelapse/tPl7VCIA3BWb

**Total time spent: 2h 24m**

# December 8, 2026: Kyuuby, Big problems

## In this session i did a lot of things, i was initially proud of how it was going, stated what technology and size i'm gonna use for the non-volatile memory (eMMC 4.5 for the OS and QUAD-SPI NAND for the bootloader).

# ---

But then, i was looking for the eMMC 4.5 modules on LCSC and i randomly ran in the RV1126's page and found out it was out of service, discontinued, not gonna lie i kind of panicked there, but thanks to google and Claude (shut out to Claude, thanks for its help on things i don't know about and opinions from something/someone else) i rapidly found calm again.

- I came to this conclusion: I had to redo almost the whole schematic i had in my mind, i still am kinda annoyed by this thing but i WANT TO finish Kyuuby Displaceable Visual. It's my goal.

- The K4B4G1646E ram and the memory modules i haven't looked for yet should not have any compatibility problem with the current settings, but i'll se what time has for me.

- The reality is that i have to use the RV1126B-P, which is a more similar version to the original RV1126 and it uses a whole different voltage, maximum values and a lot of other things, what i understood of Rockchip's chip was almost useless, as for now.

- I paste here the image of the full pinout that i got by writing:
 `easyeda2kicad --full --lcsc_id=C54771186 --output F:\KiCad\RV1126\RV1126B-P` in windows's CMD

# ---

# ![](https://fabricate.hackclub-assets.com/0ebc4eb27fa7bcb830532b10418b7efc588f0c9e983d52fc38a6328a2957eab4/image-png/image.png)
(this thing want an A1 sheet to stay between the borders btw)

Timelapse: https://lapse.hackclub.com/timelapse/xkoTuyQBzzCa

**Total time spent: 1h 48m**

# December 11, 2026: KDV - Power and components

# We did some BIG steps!
## In these two sessions of an overall of almost 6 hours i did a lot of things:
In the first session of 2 hours and 13 minutes i chose what technology i will use to store the main OS, and after some researches i came to the conclusion that if i want to cut prices and space, but still having a fast non volatile memory, eMMC 5.1 is the perfect choice, because it's fast (up to 200MB/s) and cheap enough.
I will use 2x Kingston EMMC08G-ML36-01B00 of 8Gb of memory each, with a total of 16gb of eMMC 5.1 storage for the Main environment of the system (OS, data, AI...). Thus, in the RV1126B-P datasheet is well specified the fact that it supports up to eMMC 4.51 technology, but luckily enough modern eMMC chips are backwards compatible so it has no problem.
I then brought the original DDR controller symbol i did a while ago and merged it with the current RV1126B-P symbol, creating two separates units (A & B) and deleted the pins that duplicated during this process.

# ---------------------------------------------------------------

## In the second session,
this session was the longest i had in a while and it was funny and cool to discover so many things.
In this time i started "wiring" the DDR controller and RAM symbols with this schematic i found online:
#### -
![](https://fabricate.hackclub-assets.com/56d511346bbe939668fa51733d6eb199a840a89d6597c9d8ef20ee02fc3a4377/image-png/image.png)
#### -
And, after finishing the wiring process i started building the things that worries me the most as for now: the *Power supply circuit* for the system, and so i first thing first opened aliexpress to look for some suitable, spacious and efficient batteries, and after some time i finally found [The right ones](https://it.aliexpress.com/item/1005012031070489.html?spm=a2g0o.cart.0.0.178d18fcKlZPd1&mp=1&pdp_npi=6%40dis!USD!USD+87.53!USD+33.60!!USD+33.60!!!%400b88ad2b17969345973854925e1084!12000057336188840!ct!IT!6215000935!!1!0!&gatewayAdapt=glo2ita) <-- Link.
I then searched for anything that could explain how to power a SoC and a NPU efficiently and without errors, and i stun upon this video (big shout out to pajoPCB for this video): [Really good video here](https://www.youtube.com/watch?v=8b-N_6YoJKQ&list=WL&index=1) <-- Link
#### -
Lastly, i looked for what was the last main component: The motors, some *strong DC motors*.
And after re-doing almost all of my calculations with new weights (i reached what is around the realistic weight of Kyuuby DV) and found the right motors at [Pololu's shop](https://www.pololu.com/product/4682/resources) <-- Link for motors.
And i examined their charts for the efficiency, torque, current, and RPM of their motors:
#### - 
![](https://fabricate.hackclub-assets.com/cbf0ecb0500a2dfe07e3c4f3838bfd5636df46dade4d37b5873a95df1dccd1f3/image-png/image.png)
#### -
The scribbles you see on the chart are a round calculation following their formulas.
# ------------------------------------------------------
#### And this was my 6 hour journey of the past 2 days, I hope I have taught you something new :)

Timelapse: https://lapse.hackclub.com/timelapse/Tw3CMgk31r7h
Timelapse: https://lapse.hackclub.com/timelapse/0RgDyyytr9H4

**Total time spent: 5h 48m**

# December 11, 2026: KDV - Motors

# KDV - Motors
In this session i haven't done much: 
- I looked for cheaper components.
- I Made some changes in the power and torque of the motors.
- I corrected my calculations.

# -----------------------------------------------

### As i just said, the first thing i did was looking for cheaper components (because i don't wanna abuse the money Fabricate gives me, you know), i tried to look on aliexpress and i found cheaper motors, but they weren't strong enough, so, to have a clear thought on how much it's costing as for now, i calculated how much it will cost in $ dollars and i found out to casually planning of spending around $400, which is too much in my opinion.
### -

#### So in the meantime, i realized there will surely be some cheaper IMX415 (the 4K 30fps camera) and in fact, there was, costing $30 less, i then found the right DC motors, this time with a *19:1 gear ratio* instead of the *30:1 gear ratio* i had before, found them in a [Polish shop](https://kamami.pl) so i don't have to pay EU taxes and international shipping (resulting in around $50 less) than from [Polulu shop](https://www.pololu.com/product/4691)(the original shop where i found the DC motors).
# -----------------------------------

### These are the calculations i came up with: 

#### How to calculate the A from the torque: f(t) = 0.077 + 0.031t =
= 0.077 + 0.031 × 42,8 = 1,404 A

How to calculate ω: ω = RPM × 2π / 60 =
= 200 × 2π / 60 = 20,94 rad/s

How to calculate the Wout: t × ω =
= 0,42 × 20,94 = 8,80 W

How to calculate the V needed: V = (A × R) + (RPM × Ke) =
= (1,404 × 7,74) + (200 × 0,0442) = 19,7 V

How to calculate the PWM duty: V / V in =
= 19,7 / 24 = 82%

How to calculate the Efficiency: Wout / ( V × A ) =
= 8,80 W / (19,7 × 1,404 = 27,66 W) = 31,8%
# ----------------------------------- 
## And this is the somewhat outcome from their chart:

# ![](https://fabricate.hackclub-assets.com/515d0db03f5708661e8cf62cbe70670ef1809b65b9d7a82899dfa4224930eaa2/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/OUh_0X-RCbH6

**Total time spent: 2h 12m**
