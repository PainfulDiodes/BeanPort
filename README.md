# BeanPort

![BeanPort revision A PCB, assembled, with a Raspberry Pi Pico](./images/beanport_pcb.jpg)

Raspberry Pi Pico firmware, and a board to carry it, providing a USB bridge for retrocomputers.

See also: [PainfulDiodes Blog: BeanPort](https://painfuldiodes.wordpress.com/category/beanport/)

*Thank you to those helpful folks at [PCBWay](https://pcbway.com) who sponsored this build and provided the PCBs*

## Status

- [x] Research and design
- [x] Breadboarding - firmware tested on a 10MHz Z80 bus and a 65C02 bus, with a non-wireless RP2040 Pico
- [x] Prototype PCB layout - a piggyback board for [Bean65](https://github.com/PainfulDiodes/Bean65)'s VIA connectors
- [x] Prototype PCB fabrication and assembly
- [ ] PCB prototype testing - in progress

The revision A PCB is assembled and being tested.

## Introduction

Most homebrew retrocomputing designs provide a UART interface and use an FTDI UART-to-USB adapter to connect to a modern host computer. This means dealing with baud rates, and either fixing the CPU clock to a UART-friendly rate, or having a separate clock for the UART.

BeanPort provides an alternative solution: using a Pico, with its own USB interface, to replace the UART and FTDI adapter on the retro target.

The FTDI UM245R USB-to-parallel-FIFO module provides a similar function, but the Pico is lower cost and more readily available. It also has further potential through the Pico's SDK and additional capabilities.

The Pico's GPIOs present a two-register, 8-bit parallel interface to the target system's bus.

The Pico's USB appears as a standard CDC-ACM USB device (Abstract Control Model Communications Device Class) which the host computer recognises with a standard driver to deliver a VCP (Virtual COM Port) — on macOS: `/dev/cu.usbmodemXXXX`

USB CDC is provided by [TinyUSB](https://github.com/hathach/tinyusb) within the Pico SDK.

(By comparison, the UM245R communicates with an FTDI-specific driver on the host system, which also typically presents the device to the host as a VCP.)

Bytes flow transparently with buffering in both directions, so you can run a virtual terminal — PuTTY, screen, minicom, CoolTerm etc. — on the host computer to access the retrocomputer.

## Target Interface

BeanPort provides two 8-bit registers, distinguished by a Register Select (RS) input (which will typically be mapped to the target's A0):

| RS/A0 | Name   | Access     | Meaning                                                                                    |
|-------|--------|------------|--------------------------------------------------------------------------------------------|
| 0     | STATUS | read-only  | bit 0 = read-available, bit 1 = write-ready (matches the 6850 ACIA's RDRF/TDRE convention) |
| 1     | DATA   | read/write | write = byte to send to the host; read = byte received from the host                       |

The target will also provide EN# (enable), and R/W# - high for a read and low for a write, 6502-style. For a Z80 target: WR# would map directly to R/W#.

Reading data when none is available returns `0x00`.

## Bus Timing

The bus is handled by a PIO state machine. It responds a fixed number of PIO cycles after EN# falls - at 125MHz on an RP2040:

- **Read**: BeanPort drives the data bus as soon as EN# falls, but the byte is only valid about 90ns later for DATA, and about 145ns later for STATUS. The bus is released when EN# rises
- **Write**: BeanPort samples the data bus about 95ns after EN# falls, not when EN# rises
- RS (A0) and R/W# must be valid when EN# falls, and held until it rises

The figures above are estimated from the PIO cycle counts, and don't include level shifter delays.

Tests succeeded with:

- 10MHz Z80 - as a port-addressed device (IORQ#)
- 65C02 at up to 2.67MHz with a symmetrical clock - as a memory-mapped device on the breadboard, with EN# gated on PHI2
- Bean65 at 2MHz - on the PCB, behind its W65C22N VIA, with EN#, RS and R/W# driven by software

## Hardware

BeanPort should work with all current Raspberry Pi Pico variants: Pico (RP2040) and Pico 2 (RP2350), and wireless (`W`) versions. To date, it has only been tested with a non-wireless RP2040.

The schematic shows the designations of the Pico pins. Its 3.3V level shifters (SN74LVC245A) give about 3.1V out, which is in spec for TTL-level inputs - 74HCT/LS logic but not for CMOS-level inputs such as 74HC logic.

The board plugs into the two VIA Interface headers of my [Bean65](https://github.com/PainfulDiodes/Bean65) board, whose W65C22N VIA drives a "slow bus". The headers use the same layout as [Garth Wilson's 6502 design](https://wilsonminesco.com/6502primer/potpourri.html):

![Schematic](./images/beanport_schematic.png)

[kicad/beanport.pdf](kicad/beanport.pdf)

KiCad 3D render of the revision A board:

![BeanPort revision A PCB, KiCad 3D render](./kicad/beanport.png)

The revision A board, bare:

![BeanPort revision A PCB, bare](./images/beanport_pcb_bare.jpg)

Plugged into Bean65's VIA Interface headers:

![BeanPort plugged into Bean65](./images/beanport_on_bean65.jpg)

Breadboard prototype connected to a Z80 bus, with the addition of a '138 for port address decoding. Its firmware is on the [v1-breadboard](https://github.com/PainfulDiodes/BeanPort/tree/v1-breadboard) branch, and its schematics are in [breadboard_kicad/](breadboard_kicad/):

![Prototype](./images/beanport_z80_bus.jpg)

### Power

BeanPort can power its target from USB: a jumper connects the Pico's VBUS to the +5V pins of both VIA headers, so Bean65 and BeanPort need only one cable. Remove the jumper whenever the target has another supply, such as BeanBoard's, or that supply would feed back through VBUS into the host's USB port.

## Building and flashing

The repo's uf2 files can be transferred to Pico with standard BOOTSEL. Binary location: `build/<target>/bin/beanport.uf2`

Firmware can be built from source — see Pico documentation for the toolchain. After cloning, `./scripts/init-submodules.sh` pulls the Pico SDK, then:

```sh
./scripts/build.sh [board]     # board defaults to pico; also pico_w, pico2, pico2_w
./scripts/deploy.sh [board]    # load with picotool
./scripts/clean.sh [board]
```

Each board gets its own build directory, e.g. `build/pico2_w/`

## License

MIT — see [LICENSE](LICENSE).

## Links

- [BeanZee](https://github.com/PainfulDiodes/BeanZee)
- [Bean65](https://github.com/PainfulDiodes/Bean65)
- [BeanBoard](https://github.com/PainfulDiodes/BeanBoard)
- [PainfulDiodes Blog: BeanPort](https://painfuldiodes.wordpress.com/category/beanport/)
