# BMC Joy PCB

The BMC Joy PCB is a compact joystick adapter board that brings classic DB9 joystick ports (Atari / Commodore style) to modern Raspberry Pi based retro builds. It is compatible with:

* [BMC64](https://accentual.com/bmc64/) users who want authentic 1 or 2 joystick ports on a minimal build
* [8-bit PC Pi Compile](https://github.com/aminch/8-bit-pc-pi-compile) is built to run VICE on top of Pi OS Lite
* [BMA800XL](https://github.com/aminch/bma800xl) for those who want to use original joysticks on Atari 8bit 

All project assets (BOM, Gerbers, schematic, images) are included in this repository for DIY fabrication and personal experimentation.

- [BMC Joy PCB](#bmc-joy-pcb)
	- [PCBs \& Parts](#pcbs--parts)
		- [Main PCB](#main-pcb)
		- [BOM](#bom)
		- [Ordering PCBs](#ordering-pcbs)
			- [JLCPCB assembly](#jlcpcb-assembly)
		- [Schematics](#schematics)
	- [Assembly](#assembly)
	- [Software](#software)
		- [BMC64](#bmc64)
			- [BMC64 Ports](#bmc64-ports)
		- [VICE on PiOS Lite (Pi 400 / Pi 500 / Pi 500+)](#vice-on-pios-lite-pi-400--pi-500--pi-500)
	- [History](#history)
		- [1.3](#13)
		- [1.0 (2025-08)](#10-2025-08)
	- [Disclaimer](#disclaimer)

---

## PCBs & Parts

### Main PCB

![BMC Joy PCB](images/bmc-joy-pcb-v1.3.png)

### BOM

Full [BOM](bom/bom.md) of parts needed, with Digi-Key part numbers. A [Digi-Key BOM file](bom/digikey-bom-v1.3.csv) is included for uploading to Digi-Key's BOM Manager.

### Ordering PCBs

Use the Gerber archive `gerbers/Gerber_BMC-joy-PCB_v1.3.zip` to order boards from your preferred fab (e.g. JLCPCB, PCBWay, OSH Park). Standard settings work: 2 layers, 1.6 mm thick.

#### JLCPCB assembly

All SMD parts are on the top side, so JLCPCB's Economic (single-side) assembly can fit them. Every part is a JLCPCB basic or preferred part, so there are no extended-part fees.

1. Upload `gerbers/Gerber_BMC-joy-PCB_v1.3.zip` and select PCB Assembly, Economic, top side.
2. Upload `gerbers/BOM_BMC-joy-PCB_v1.3_JLCPCB.csv` as the BOM and `gerbers/CPL_BMC-joy-PCB_v1.3_JLCPCB.csv` as the CPL (pick and place) file.
3. Check the placement preview, especially the orientation of the regulator and the 4 ESD parts.

The DB9 connectors and GPIO header are through-hole and are not included. Solder them yourself after the boards arrive.

### Schematics

![BMC Joy PCB Schematic](schematics/Schematic_BMC-joy-PCB_v1.3.png)

---

## Assembly

Assembly is easiest by soldering the small SMD components first, then the large connectors. All SMD parts are on the top side. If JLCPCB assembled the SMD parts, start at step 4.

1. Solder the 10 resistors (R1–R10) and the 2 capacitors (C1, C2).
2. Solder the regulator (REG).
3. Solder the 4 ESD protection chips (ESD1–ESD4). Check the pin 1 mark on each.
4. Solder the GPIO header, making sure it's in line and level with the board.
5. Now solder the 2 joystick (DB9) ports.
6. Optionally you can solder a header to the debug port if you want to use it.

The v1.3 adapter is shown below:

| Top | Bottom |
| --- | --- |
| <img src="images/bmc-joy-pcb-v1.3-top.png" alt="Top" width="300"> | <img src="images/bmc-joy-pcb-v1.3-bottom.png" alt="Bottom" width="300"> |

## Software

This adapter has been designed to be used on a Pi 400, Pi 500 or Pi 500+ with the project: [8-bit PC Pi Compile](https://github.com/aminch/8-bit-pc-pi-compile). It uses the same GPIO configuration as [GPIO Config 1](https://github.com/randyrossi/bmc64/blob/master/docs/USER_GUIDE.md#gpio-config-1--menu-nav-buttons-and-joysticks) in the BMC64 project so that the adapter is directly compatible with both.

GPIO BANK 1   | GPIO BANK 2 | C64 JOY PIN
--------------|-------------|-------------
GPIO17        |GPIO5        | 1 (Up)
GPIO18        |GPIO6        | 2 (Down)
GPIO27        |GPIO12       | 3 (Left)
GPIO22        |GPIO13       | 4 (Right)
GPIO23        |GPIO19       | 6 (Fire)
GND           |GND          | 8 (GND)

### BMC64

When using [BMC64](https://accentual.com/bmc64/) enable [GPIO Config 1](https://github.com/randyrossi/bmc64/blob/master/docs/USER_GUIDE.md#gpio-config-1--menu-nav-buttons-and-joysticks), and you're good to go!

#### BMC64 Ports

Should also work on BMC64 ports for Pi4 and up too:

* [BMC64-NG](https://github.com/lroby74/BMC64-NG)
* [BMX](https://baremetalx.de/)

### VICE on PiOS Lite (Pi 400 / Pi 500 / Pi 500+)

Follow the instructions to set up PiOS and Vice from this project: [8-bit PC Pi Compile](https://github.com/aminch/8-bit-pc-pi-compile)

This uses the dtoverlay `gpio-key` to map keyboard keys to GPIO pins, then those keyboard keys are mapped to joystick actions within Vice. This is all done for you in the project above.

---

## History

### 1.3

Revisions 1.1 and 1.2 were not released; their changes are included here. The design files moved from EasyEDA to KiCad.

* 1 kΩ series resistors (R1–R10) between each joystick line and the Pi GPIO pins, so a fault on a joystick line cannot drive a GPIO pin directly.
* Input and output capacitors (C1, C2) on the regulator.
* All SMD parts on the top side for single-sided assembly.
* Parts changed to JLCPCB basic / preferred parts: HT7550-1 regulator and SRV05-4 ESD protection (SOT-23-6).
* Ground pour added on the top layer, stitched to the bottom pour with vias, and wider power traces.
* Extra Pi GND pins connected.
* `GPIO1` / `GPIO2` port labels on the silkscreen, matching the BMC64 Joyports names (GPIO1 is J1).
* JLCPCB BOM and CPL files, and a Digi-Key BOM file.

### 1.0 (2025-08)

Initial release. See [v1.0 — bare-board ordering and hand assembly](https://github.com/aminch/bmc-joy-pcb/tree/V1.0) for the original guide and assets.

---

## Disclaimer

This is a hobby project provided for educational and personal use only. I am not an electrical engineer, fabricate and use at your own risk. Always verify connections before powering your Raspberry Pi. No warranty is expressed or implied. Trademarks are property of their respective owners.

---

If you build one, feel free to open an Issue or PR with suggestion or improvements. Enjoy bringing classic joystick feel to your modern Pi setup!
