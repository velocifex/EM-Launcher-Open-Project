This project uses two capacitors in parallel as the main source of energy to power all the coils. Some coilgun projects opt to have a separate capacitor for each stage individually, which is also a possible design this project may explore.
Power is carried from the capacitors to each coil stage along high-conductivity copper busbars (a.k.a. power rails) made from flattened copper pipe.
Currently the capacitors sit underneath the backbone T-slot rail with 3D printed fixtures that also serve as stabilizing feet. An image of it is here:![](photo_2026-12-03_00-38-03.jpg)

The capacitors used in the current prototype are Chemi-con brand aluminum electrolytic capacitors with the following specs:
- Series U32D
- 100V maximum voltage
- 39000 microfarad capacitance
	- They are attached in parallel which gives 78000 microF total capacitance
- 7.2 ohm maximum equivalent series resistance (at 25 degrees C and 120Hz)
	- This has not been measured directly, that is just from datasheet.
- Cylindrical case size 3in diameter and 4.625in long (nominal)

One datasheet for this model (and similar) capacitor is here: https://www.mouser.com/catalog/specsheets/Chemi_Con_442024_U32D_Series.pdf
