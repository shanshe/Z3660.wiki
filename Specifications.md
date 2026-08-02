The z3660 is a high performance accelerator card for Amiga 4000 and 3000 models. 

## Feature Overview
* 68060 CPU support
* zTurn FPGA support, which adds:
   * 128MB of DMA-compatible local CPU RAM
   * 256MB of fast RAM (non-DMA compatible)
   * Fast CPU emulation on ARM core
   * 16 bit RTG graphics card
   * 16 bit AHI audio
   * Ethernet networking
   * SCSI emulation with hard file support
   * Kickstart loaded from SD
   * Flexible configuration
   * Ability to select between real CPU and emulation via reset, or configuration files
* ZTop software that enables configuration changes from Amiga (with zTurn)
* zTurn Online update via early boot menu
* Open hardware released under GPL3 licence

## Requirements
* An A4000, 4000T, 3000 or 3000T.
* 68060 and/or zTurn FPGA  model MYS-7Z020-V2 from [mouser](https://www.mouser.com/c/?q=MYS-7Z020-V2-0E1D-766-C) (C or C-S. C-S has restrictions on EU - UK)
* Recommended: Kickstart 3.2.2

## CPU Support
* Z3660 supports both a physical 68060 and emulated 68040 CPUs. Physical 68040s are not supported.
* For 100MHz operation of a physical CPU, a rev 6 68060 with the latest mask is recommended, along with cooling.
* Multiple emulated options: UAE-sourced JIT, UAE-sourced non-JIT, and MUSASHI emulators.  (Emu68 not available as the zTurn arm core is only 32 bit, and Emu68 requires a 64 bit processor)

## Networking with zTurn
* 100MB Ethernet networking supported
* Available in zTurn Early Boot up for direct update of firmware: follow on screen instructions from HDMI
* SANA-II compatible driver.  (Supported by all TCP/IP stacks)
* **Requires INT6 modification to work in Amiga 3000**

## Audio (AHI and MHI) 
* AHI driver providing X bit audio across Y channels
* MHI driver providing MPEG decoding for use by AmigaAMP and other players
* **Requires INT6 modification to work in Amiga 3000**

## Video (RTG)
* HDMI output in up to 16-bit colour depth, with resolutions up to 2560x1440
* Accelerated functions where possible
* P96 driver provided along with monitor settings file and (coming soon) an installer script
* Does **not** require any modifications in order to work in A3000

## On board SCSI emulation / fast hard disk
* Hard file mapped to SCSI disk
* Full RDB mode within the hard file
* Support for up to 6 disks
* Speeds of >15MB/second
* Supports PFS3 and FFS, with further support being planned

## On board USB (OTG)
* Poseidon compatible driver, ported from @MiDWaN ZZ9000 firmware/drivers
* HID: mice, keyboards, ...
* USB mass storage (FAT/FFS/RDB)
* USB Ethernet (ASIX AX88772, ...)
* Hot-plug / re-enumeration
* Low-speed + full-speed + high-speed (dynamic ULPI XCVR)
* For now (firmware 1.03 beta 20) USB HUBs are not supported
<br><br><br>
Note: The USB closest to the SD is the debug USB. The USB furthest from the SD is the OTG USB. They are mini-USB type connectors.<br>

<img width="303" height="415" alt="image" src="https://github.com/user-attachments/assets/6db5b6d2-17f8-405c-a77d-5c683ba7abcb" />
<br>
What I use are these types of adapters, forming a chain: (left hand 90 degrees mini-USB male to mini-USB female, mini-USB to USB-A OTG, and USB-A extender)<br>
<img width="150" height="207" alt="image" src="https://github.com/user-attachments/assets/baadbfb2-abc8-4b49-b415-13504e540c70" />
<img width="312" height="195" alt="image" src="https://github.com/user-attachments/assets/9564ab57-225a-43a6-95a9-880b3565421b" />
<img width="312" height="227" alt="image" src="https://github.com/user-attachments/assets/9ad5f032-c716-4a77-8183-acc2053b548c" />

