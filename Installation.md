No matter what machine you are installing in, it is **strongly recommended** to use an Micro SD extender cable to bring your SD card out somewhere more convenient, as you **will** need to access it to update files from time to time, and back up your drive images. Long cables are known to **not** work so a 15cm extension is recommended. HDMI and Ethernet extension cables are recommended if you intend to make use of them.

##Prepping the z3660 / board reference
There are no jumpers on the 3660 itself, however there are a few headers:

J2: used for CPLD flashing 
JP6: SCSI ACTIVITY LED IN.   3 pin.  Centre pin = +5v, outside pins = grounded when activity present
JP7: SCSI ACTIVITY LED OUT   3 pin.  Centre pin = +5v, outside pins = grounded when activity present.
FAN: 3 pin header for 5V fan

## A4000 installation
It is assumed you are comfortable taking your Amiga 4000 apart. For how-to guides, please look online. You will find it necessary to remove the drive bays, which means removing the front of the Amiga to access the necessary screws.

### A4000 + 4000T Jumpers
The card provides its own clock signal, so your motherboard jumpers should be set to EXT:
J100: set to pins 2-3 (external)
J104: set to pins 2-3 (external)

### SCSI activity light
Connect the 3 pin header from your case front to JP7. Orientation is irrelevant, it works both ways.
If you want to also have IDE activity shown on your case LED, connect 3 pins between the motherboard HDD led connection and JP6. (Note: only the centre pin and one outside pin are needed, you do not need a 3 way connector)


## A3000 installation
Fitting any processor card inside the 3000 necessitates removing all expansion cards and the daughterboard in order to remove the drive bay and PSU carrier to get access underneath. This is a pain, and a third party 'split drive bay' is available from [a seller on AmiBay](https://www.amibay.com/threads/amiga-3000-drive-bay-frame-split.2444489/). I have one and it makes life a lot more pleasant.

### A3000, 3000T and ReAmiga 3000 Jumpers
Set the same as when using an A3640:
100 (QUADCLK): 3-4 (EXT)
J102 (BRDCLK) : 2-3 (INT)
J103 (FPU)    : 1-2 (DISABLED)
J104 (CPUCLK) : 2-3 (EXT)

If you have a 16MHz machine, you should change jumpers for 25MHz operation:
J151 (ROM SPEED): 1-2 (25M)
J152 (ROM SPEED): 1-2 (25M)
J851 (CPU SPEED): 2-3 (25M)





