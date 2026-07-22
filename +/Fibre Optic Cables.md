![[Pasted image 20260713110424.png]]

OM1 - orange - 100MB/s - low cost leds
OM2 - green jacket - 1GB/s - low cost leds
OM3 - aqua jacket - 10GB/s (300meters)- LOMFF (laser optimized multimode fiber)
OM4 - magenta jacket
OM5 - lime green jacket - 


| Core Network Speed | OM3 Maximum Distance           | OM4 Maximum Distance     |
| ------------------ | ------------------------------ | ------------------------ |
| 10GB/s             | 300 meters                     | 550 meters               |
| 25GB/s             | 70 meters (not standard speed) | 100 meters               |
| 40GB/s             | 100 meters (not recommended)   | 150 meters (recommended) |
| 100GB/s            | 70 meters (not prefered cable) | 150 meters (standard)    |


duplex - two strands in one jacket
multimode - physical thickness of the glass strand - multimode the light bounces off the glass
singlemode - light travels in a perfectly straight path for kilometers

multimode - 850nm
singlemode - 1310nm or 1550nm

SFP - small form factor pluggable
- you can have either singlemode or multimode SFP modules



connector types
ST - legacy / obsolete (OM1)
SC - legacy (OM1 / OM2)
LC - standard (OM3/OM4/OM5)
MTP/MPO - specialist / multifiber (OM3/OM4/OM5)
![[FG-TRAN-SX-C.jpg]]

FG - fortigate
SX - short wavelength (8b/10b encoding) - every 8 bits of regular data maps them to a pre-set 10-bit pattern
1000BASE - 1Gbps
850nm - laser wavelength
550m - max cable length
DOM - digital optical monitoring - the switch can read live data from the module for its temp/laser power/if the connected cable has a fault

SX - short wavelength (550meters)
LX - long wavelength (10km)
EX/ZX - extended range (40/80km)
