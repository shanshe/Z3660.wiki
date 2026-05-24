# Z3660 by sHaNsHe (Double H Tech)
![bootscreen_z3660_800x600_blue](https://github.com/user-attachments/assets/7d576bd2-ebdd-4c9a-b695-b6dcd62ee6e0)

Z3660 is an Amiga 4000 CPU accelerator board designed by sHaNsHe, which is based on the [A3660](https://www.reamiga.info/?page_id=55) and optionally uses the [Z-turn FPGA board](https://www.myirtech.com/list.asp?id=502) - but as the zTurn is needed to provide local RAM, RTG, Networking, AHI Audio, SCSI emulation and CPU emulation via onboard ARM, it is **_strongly recommended_**. Z3660 also works on the Amiga 3000 with some [known issues](Known-Issues#using-with-an-amiga-3000). 

The hardware, firmware and software is currently in BETA, and whilst it is incredibly capable you will find things that need addressing. There is an [active discord server](https://discord.gg/ua4u6SzyHf) which is the best place to ask questions and get support after working through this Wiki!

This wiki is of course under constant development - please do submit your feedback on the Discord server!

[Specifications](specifications)
* Overview
* Requirements
* CPU support
* Networking, Audio (AHI) and Video (RTG)
* On board SCSI emulation / fast hard disk
* USB (OTG) support

[Known issues](known-issues)
* Latest Beta (1.03 beta 4) issues
* Limited file system support for on-board SCSI emulation
* DMA gotchas
* Issues with Amiga 3000

[How to get one](how-to-get-one)
* Build your own
* Buy from trusted builders:
   * USA / ...?
   * EU / UK


[Installation: Hardware](https://github.com/shanshe/Z3660/wiki/Installation%E2%80%90Hardware)
* Getting started: what you need to know
* Hardware in Amiga 4000
* Hardware in Amiga 3000
* Known good (and bad) extenders for SD, HDMI, Network ports
* SCSI emulation / Disk images on SD card


[Installation: Software](https://github.com/shanshe/Z3660/wiki/Installation%E2%80%90software)
* CPU support in the OS
* Graphics: RTG with Picasso96
* Networking
   - Configuring RoadShow
   - (OTHERS)
* Audio: AHI

[Usage](https://github.com/shanshe/Z3660/wiki/Using-your-z3660)
* The Boot Screen (available on HDMI output)
* zTop tool
* Configuration file settings
* Switching CPU modes dynamically
* Using RTG with Picasso96: screen modes & mode promotion
* Using AHI

[Updating releases](https://github.com/shanshe/Z3660/wiki/Updating-your-z3660-firmware-and-configuration)
* Firmware releases
* CPLD releases


[Troubleshooting](https://github.com/shanshe/Z3660/wiki/Troubleshooting)
* Using the Serial console for debug
* How to get help on Discord
