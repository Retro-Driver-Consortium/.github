# Retro Driver Consortium

Welcome to Retro Driver Consortium providing vintage Windows drivers that are from-scratch developed or sourced online.

These are community projects built with AI assistance so bugs are not unexpected. Back up your system before you install a driver and see each repository for its supported hardware, known problems and how to report a bug.

## For users

Start here if you want to install drivers. Each repository has its own releases and installation steps.

### USB

| Repository | Purpose | OS supported | Built from | Status | Maintainer |
| --- | --- | --- | --- | --- | --- |
| [rdc-usb-windows](https://github.com/Retro-Driver-Consortium/rdc-usb-windows) | USB host controller drivers for UHCI and OHCI (USB 1.x), EHCI (USB 2.0), xHCI (USB 3.x) and TB/USB4 controllers | 95, 98, ME; NT 3.1 to 4.0; 2000, XP, Vista, 7; Thunderbolt and USB4 also on 8 and 10 | [rdc-usb-core](https://github.com/Retro-Driver-Consortium/rdc-usb-core), [rdc-usb-function-drivers](https://github.com/Retro-Driver-Consortium/rdc-usb-function-drivers), [rdc-lib-msi4nt](https://github.com/Retro-Driver-Consortium/rdc-lib-msi4nt) | Beta for USB 1/2/3, Alpha for TB/USB4 | [Yeo Kheng Meng](https://github.com/yeokm1) |
| [rdc-usb-dos](https://github.com/Retro-Driver-Consortium/rdc-usb-dos) | USB host controller drivers for UHCI and OHCI (USB 1.x), EHCI (USB 2.0) and xHCI (USB 3.x) controllers, with basic USB device drivers built in, and drivers for touch pads, touch screens and keyboards built into laptops | MS-DOS 5.0 to 8.0, FreeDOS; Windows 1.0x, 2.x (except Windows/386), 3.0, 3.1, 3.11 | [rdc-usb-core](https://github.com/Retro-Driver-Consortium/rdc-usb-core), [rdc-usb-function-drivers](https://github.com/Retro-Driver-Consortium/rdc-usb-function-drivers), [rdc-winhid](https://github.com/Retro-Driver-Consortium/rdc-winhid), [rdc-platform-drivers](https://github.com/Retro-Driver-Consortium/rdc-platform-drivers) | Alpha | [Yeo Kheng Meng](https://github.com/yeokm1) |
| [rdc-winhid](https://github.com/Retro-Driver-Consortium/rdc-winhid) | Input device drivers: PS/2, SMBus and I2C touch pads, pointing sticks and touch screens, and USB touch screens, touch pads and game pads | 95, 98, ME; NT 3.1 to 4.0; 2000, XP, Server 2003, Vista, 7, 8, 10 (x86 and x64) | [rdc-platform-drivers](https://github.com/Retro-Driver-Consortium/rdc-platform-drivers) | Beta | [Yeo Kheng Meng](https://github.com/yeokm1) |
| [rdc-usb-external-drivers](https://github.com/Retro-Driver-Consortium/rdc-usb-external-drivers) | Manufacturer own USB drivers for older Windows | 98 SE to 7 | None | - | [Yeo Kheng Meng](https://github.com/yeokm1) |

### Storage

| Repository | Purpose | OS supported | Built from | Status | Maintainer |
| --- | --- | --- | --- | --- | --- |
| [rdc-nvmewin](https://github.com/Retro-Driver-Consortium/rdc-nvmewin) | NVMe SSD driver | 95, 98, ME; NT 3.1 to 4.0; 2000, XP, Server 2003, Vista, 7 (x86 and x64, also Alpha AXP) | [rdc-lib-msi4nt](https://github.com/Retro-Driver-Consortium/rdc-lib-msi4nt) | Beta | [Atakan Gesmeli](https://github.com/ages2001) |
| [rdc-ahciwin](https://github.com/Retro-Driver-Consortium/rdc-ahciwin) | SATA AHCI controller driver | 95, 98, ME; NT 3.1 to 4.0; 2000, XP, Server 2003, Vista, 7 (x86 and x64) | None | Beta | [Atakan Gesmeli](https://github.com/ages2001) |
| [rdc-idewin](https://github.com/Retro-Driver-Consortium/rdc-idewin) | PATA and SATA (IDE mode) controller driver with UDMA, 48-bit LBA, large sectors, SMART and TRIM, replacing the systems' own IDE drivers. | 95, 98, ME; NT 3.1 to 4.0; 2000, XP, Server 2003, Vista, 7 (x86 and x64) | None | Beta | [Atakan Gesmeli](https://github.com/ages2001) |
| [rdc-mmcwin](https://github.com/Retro-Driver-Consortium/rdc-mmcwin) | SD, SDHC, SDXC, MMC and eMMC driver for standard SD host controllers, presenting each card as a fixed, bootable disk. | 95, 98, ME; NT 3.1 to 4.0; 2000, XP, Server 2003, Vista, 7 (x86 and x64) | None | Beta | [Atakan Gesmeli](https://github.com/ages2001) |

### API extenders

These add newer Windows APIs to older systems: rdc-winwdm for drivers, RDC-RetroExtender for applications.

| Repository | Purpose | OS supported | Built from | Status | Maintainer |
| --- | --- | --- | --- | --- | --- |
| [rdc-winwdm](https://github.com/Retro-Driver-Consortium/rdc-winwdm) | Windows Driver Model (WDM) and KMDF driver APIs for older systems. | 95 and NT 3.1 to 4.0; optional on 98, ME, 2000, XP and Server 2003 | None | Beta for WDM 1.0 on 95 and 1.10 on NT 3.x-4. Alpha for others. | [Yeo Kheng Meng](https://github.com/yeokm1) |
| [RDC-RetroExtender](https://github.com/Retro-Driver-Consortium/RDC-RetroExtender) | Runs applications made for newer Windows on older Windows by supplying the Win32 APIs they are missing, without modifying system files | 95, 98, ME; NT 3.1 to 4.0; 2000, XP (x86 and x64) | None | Alpha | [Atakan Gesmeli](https://github.com/ages2001) |

## For developers

Shared code and components that the drivers above are built from or bundle. Users get them through the repositories above.

| Repository | Purpose | OS supported | Built from | Status | Maintainer |
| --- | --- | --- | --- | --- | --- |
| [rdc-usb-core](https://github.com/Retro-Driver-Consortium/rdc-usb-core) | Operating-system-independent USB host controller library: UHCI, OHCI, EHCI and xHCI and TB and USB4 connection manager | Best effort agnostic | None | Beta | [Yeo Kheng Meng](https://github.com/yeokm1) |
| [rdc-usb-function-drivers](https://github.com/Retro-Driver-Consortium/rdc-usb-function-drivers) | Basic USB device drivers bundled in rdc-usb-windows and rdc-usb-dos. Mass Storage, UAS drives, HID, UAC, MIDI, webcam, serial adapters and printers. They need Windows' own USB drivers or [rdc-usb-windows](https://github.com/Retro-Driver-Consortium/rdc-usb-windows). | Best effort agnostic | None | Beta | [Yeo Kheng Meng](https://github.com/yeokm1) |
| [rdc-platform-drivers](https://github.com/Retro-Driver-Consortium/rdc-platform-drivers) | Board-level drivers that other drivers build on: I2C controllers, GPIO pins and ACPI tables. Bundled in rdc-winhid and rdc-usb-dos. | DOS and Windows 1 to 3 (I2C); 95, 98, ME; NT 3.1 to 4.0; 2000, XP, Server 2003, Vista, 7 (x86 and x64) | None | Beta | [Yeo Kheng Meng](https://github.com/yeokm1) |
| [rdc-lib-msi4nt](https://github.com/Retro-Driver-Consortium/rdc-lib-msi4nt) | Driver library providing Message-signaled interrupts (MSI and MSI-X) for systems before Vista. Single C header. | NT 3.1 to 4.0 (classic build or under rdc-winwdm), 2000, XP (x86 and x64), Server 2003 x64 | None | Beta | [Yeo Kheng Meng](https://github.com/yeokm1) |
