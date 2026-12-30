# BMC Joy PCB

The BMC Joy PCB is a compact joystick adapter board that brings classic DB9 joystick ports (Atari / Commodore style) to modern Raspberry Pi based retro builds. It is compatible with:

* [BMC64](https://github.com/randyrossi/bmc64) users who want authentic 1 or 2 joystick ports on a minimal build
* [BMA800XL](https://github.com/aminch/bma800xl) for those who want to use original joysticks on Atari 8bit
* [8-bit PC Pi Compile](https://github.com/aminch/8-bit-pc-pi-compile) is built to run VICE on top of Pi OS Lite

**For new builds: [order v1.3 from JLCPCB](#order-v13-from-jlcpcb) with top-side assembly.** JLCPCB fits the surface-mount parts; you supply and solder the GPIO header and two DB9 connectors.

![BMC Joy PCB v1.3](images/bmc-joy-pcb-v1.3.png)

- [BMC Joy PCB](#bmc-joy-pcb)
	- [Order v1.3 from JLCPCB](#order-v13-from-jlcpcb)
	- [Finish assembly](#finish-assembly)
		- [Optional debug port](#optional-debug-port)
	- [Software](#software)
		- [BMC64](#bmc64)
			- [BMC64 Forks](#bmc64-forks)
		- [BMA800XL](#bma800xl)
		- [8-bit PC Pi Compile](#8-bit-pc-pi-compile)
	- [DIY](#diy)
	- [Hardware reference](#hardware-reference)
	- [History](#history)
		- [1.3](#13)
		- [1.0 (2025-08)](#10-2025-08)
	- [Disclaimer](#disclaimer)

---

## Order v1.3 from JLCPCB

1. Download the Gerber ZIP, JLCPCB BOM, and JLCPCB CPL (pick-and-place file) from the [v1.3 release](https://github.com/aminch/bmc-joy-pcb/releases/tag/V1.3).
2. Open the [JLCPCB quote page](https://jlcpcb.com/quote), choose **Standard PCB/PCBA**, and upload the Gerber ZIP. Select **2 layers** and **1.6 mm** board thickness.
3. Enable **PCB Assembly** and select **Economic** assembly on the **Top Side**.
4. Upload the JLCPCB BOM and CPL from the release when prompted.
5. Review the part matches and placement preview before ordering. Make sure all 17 surface-mount parts are included. Check the orientation of the regulator (`REG`) and the four ESD protection chips (`ESD1`–`ESD4`).

> [!WARNING]
> **Order at your own risk.** The v1.3 BOM was generated in December 2026 using Hydrogen by [Adom](https://adom.inc/). Supplier listings and stock can change. Before paying, verify the board settings, part numbers, footprints, quantities, availability, and component placement in JLCPCB's preview. Check any substitutions against the schematic and PCB.
>
> The BMC Joy PCB project is **not responsible** for ordering mistakes, manufacturing or assembly errors, or the cost of replacement boards.

## Finish assembly

The JLCPCB order does not include the through-hole connectors. Buy these separately for each board:

| Qty | Part | Digi-Key |
| --- | --- | --- |
| 1 | Right-angle 40-pin GPIO header | [S9208-ND](https://www.digikey.no/en/products/detail/sullins-connector-solutions/SFH11-PBPC-D20-RA-BK/1990101) |
| 2 | Right-angle DB9 joystick connectors | [A132510-ND](https://www.digikey.no/en/products/detail/te-connectivity-amp-connectors/2301843-1/7776536) |

1. Solder the GPIO header, keeping it aligned and level with the board.
2. Solder the two DB9 joystick connectors.
3. If you need the [optional debug port](#optional-debug-port), solder a 1×3, 2.54 mm pitch header.

The v1.3 adapter is shown below:

| Top | Bottom |
| --- | --- |
| <img src="images/bmc-joy-pcb-v1.3-top.png" alt="Top" width="300"> | <img src="images/bmc-joy-pcb-v1.3-bottom.png" alt="Bottom" width="300"> |

### Optional debug port

The `DEBUG` header exposes the Raspberry Pi's UART signals: **GND, TX, RX**. Use a **3.3 V logic** UART adapter only. Do not connect 5 V logic. You can leave the header unpopulated for normal joystick use.

> [!NOTE]
> UART debugging requires software support. Check your software's documentation or ask its maintainers whether your version supports it and how to enable it. See [Debugging BMC64](https://github.com/aminch/bmc64-pcb#debugging-bmc64) for an example.

## Software

The adapter plugs into the Raspberry Pi's GPIO header and works with software that supports the [BMC64 GPIO Config #1](https://github.com/randyrossi/bmc64/blob/master/docs/USER_GUIDE.md#gpio-config-1--menu-nav-buttons-and-joysticks) pin layout.

See the pin connections for that layout below:

GPIO BANK 1   | GPIO BANK 2 | C64 JOY PIN
--------------|-------------|-------------
GPIO17        |GPIO5        | 1 (Up)
GPIO18        |GPIO6        | 2 (Down)
GPIO27        |GPIO12       | 3 (Left)
GPIO22        |GPIO13       | 4 (Right)
GPIO23        |GPIO19       | 6 (Fire)
GND           |GND          | 8 (GND)

List of software supporting this layout is below:

> [!NOTE]
> Software support for this GPIO layout can change between releases and is not guaranteed. The BMC Joy PCB project is not responsible for changes to third-party software. Before using the adapter, check the software's current documentation or confirm with its maintainers that your version supports this GPIO layout.

### BMC64

**[BMC64](https://github.com/randyrossi/bmc64) is the original project this adapter was designed for.** The board follows BMC64's GPIO Config #1 pin layout, so there's no need to remap the joystick pins.

To get started, enable [GPIO Config #1](https://github.com/randyrossi/bmc64/blob/master/docs/USER_GUIDE.md#gpio-config-1--menu-nav-buttons-and-joysticks) in BMC64. Then just plug a joystick into either DB9 port and you're ready to play.

#### BMC64 Forks

Some BMC64 forks retain the original GPIO configurations: [BMC64-NG](https://github.com/lroby74/BMC64-NG) and [BMX](https://baremetalx.de/) are two examples, but please consult the project repositories first.

### BMA800XL

[BMA800XL](https://github.com/aminch/bma800xl) is a bare-metal Atari 800XL emulator and fork of BMC64. It uses the same GPIO joystick layout as BMC64 GPIO Config #1, so you can use the adapter to connect original Atari joysticks without remapping any pins.

### 8-bit PC Pi Compile

[8-bit PC Pi Compile](https://github.com/aminch/8-bit-pc-pi-compile) turns a Raspberry Pi running Raspberry Pi OS Lite into a retro computer that boots directly into either VICE (Commodore 64) or Atari800 (Atari 8-bit). It installs and configures both emulators and provides a menu for switching between them.

The setup also configures the adapter for you: the `gpio-key` overlay turns joystick movements and fire button presses into keypresses that the emulators treat as joystick input. Follow the project's installation guide to get started.

## DIY

You're welcome to try fabricating the PCB yourself or hand-soldering a bare board, but for v1.3 it is recommended to order it from JLCPCB with assembly.

If you want to hand-solder the board, v1.0 is a simpler starting point. See the [v1.0 guide at the original tag](https://github.com/aminch/bmc-joy-pcb/tree/V1.0) for bare-board ordering and hand assembly, and the [v1.0 release](https://github.com/aminch/bmc-joy-pcb/releases/tag/V1.0) for the release downloads.

## Hardware reference

The v1.3 PCB was designed with help from Hydrogen by [Adom](https://adom.inc/).

- [v1.3 schematic](schematics/Schematic_BMC-joy-PCB_v1.3.png)
- [v1.3 BOM](bom/bom.md) for DIY parts.
- [v1.3 release](https://github.com/aminch/bmc-joy-pcb/releases/tag/V1.3) for JLCPCB assembly files.

---

## History

### 1.3

Switched to a JLCPCB assembled design:

* 1 kΩ series resistors (R1–R10) between each joystick line and the Pi GPIO pins, so a fault on a joystick line can only pass a small current into a GPIO pin.
* Input and output capacitors (C1, C2) on the regulator.
* All SMD parts are now on the top side for single-sided assembly.
* Parts changed to JLCPCB basic / preferred parts: HT7550-1 regulator and SRV05-4 ESD protection (SOT-23-6).
* The joystick supply regulator is rated for 100 mA (the v1.0 regulator was rated for 250 mA).
* Ground pour added on the top layer, stitched to the bottom pour with vias, and wider power traces.
* Extra Pi GND pins connected.
* `GPIO1` / `GPIO2` port labels on the silkscreen, matching the BMC64 Joyports names (GPIO1 is J1).
* Pin 1 marks for the ESD parts on the silkscreen.
* JLCPCB BOM and CPL files, and a Digi-Key BOM file.

### 1.0 (2025-08)

Initial release. See [v1.0 — bare-board ordering and hand assembly](https://github.com/aminch/bmc-joy-pcb/tree/V1.0) for the original guide and assets.

---

## Disclaimer

This is a hobby project provided for educational and personal use only. I am not an electrical engineer, fabricate and use at your own risk. Always verify connections before powering your Raspberry Pi. No warranty is expressed or implied. Trademarks are property of their respective owners.

---

If you build one, feel free to open an Issue or PR with suggestion or improvements. Enjoy bringing classic joystick feel to your modern Pi setup!
