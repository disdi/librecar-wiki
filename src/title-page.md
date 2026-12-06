# LibreCar Control Wiki

**Welcome to the LibreCar Control Wiki!**

Current trend in  automotive world is moving towards a zone architecture that classifies ECUs by their physical location inside the vehicle, leveraging a central gateway to manage communication. This physical proximity reduces cabling between ECUs to save space and reduce vehicle weight, while also improving processor speeds.

ECUs with actuators and sensors are connected by lower bandwidth bus of 1Mb/s with CAN and main connection backbone is higher bandwidth of 10Mb/s or 100Mb/s with Automotive Ethernet.


 ![Zonal Architecture](zone-arch.png)


LibreCar Control is a automotive exploration tool that can emulate connections inside an automotive vehicle talking between different protocols and buses.

It can be used to:

- [x] Send and Receive CANbus data from any low cost fpga inside a vehicle.
 ![CAN-Gateway](CAN-Gateway.png)

- [x] Send and Receive Ethernet packets from the Arty onboard PHY (J9) for lab and TFTP use.

![ethernet2](ethernet2.png)

- [x] Act as a CAN-Ethernet Gateway on that lab network, carrying CAN frames over IP with [cannelloni](https://github.com/mguentner/cannelloni). See [Milestone 4](https://saketsinha.de/librecar-demo/2024/04/milestone-four-complete/).

![can-ethernet](can-ethernet.png)

- [ ] Send and Receive Automotive Ethernet (IEEE 802.3cg 10BASE-T1S) from the same FPGA, using the Step 0 LAN8670 PMOD on JB.

- [ ] Act as a CAN–10BASE-T1S zonal gateway, with CAN on JC and the 10 Mb/s mixing segment on JB.

- [ ] Drive a three-phase motor from the Arty with LiteX PWM. See [Three-phase motor](Three-phase-motor.md).

We use [LiteX SoC builder framework](https://github.com/enjoy-digital/litex) to provide a RISC-V soft processor core and integrate with it peripherals like CAN and Ethernet used in automotive world.

---

## Hardware Setup

The host for these pages is a Digilent Arty A7-100T.

![arty-a7-callout](arty-a7-callout.png)

The yellow numbers in the figure are the callouts below.

| Callout | On the board |
| --- | --- |
| 1 | DONE LED. On when the FPGA configuration has finished. |
| 2 | J10, shared USB JTAG and UART. USB power, console and programming. |
| 3 | J9, Ethernet jack. Onboard PHY for Linux TFTP and lab IP. |
| 4 | MAC address sticker on the Ethernet jack. |
| 5 | Power jack for an optional external supply. |
| 6 | Power good LED. |
| 7 | User LEDs, LD4–LD7. |
| 8 | RGB LEDs, LD0–LD3. |
| 9 | Slide switches, SW3–SW0. |
| 10 | Push buttons, BTN3–BTN0. |
| 11 | Arduino/chipKIT shield connectors. |
| 12 | Shield SPI connector. |
| 13 | JP2, CK_RST jumper. |
| 14 | JP1, FPGA programming mode. |
| 15 | RESET button. chipKIT processor reset. |
| 16 | Pmods JA, JB, JC and JD. |
| 17 | PROG button. FPGA programming reset. |
| 18 | SPI flash. |
| 19 | Artix-7 XC7A100T. |
| 20 | Micron DDR3. |
| 21 | Dialog DA9062 power supply. |

---

### PMOD Usage

PMOD Pin maps, termination and mating notes are on [Hardware PMODs](Hardware-PMODs.md).


 - JA and JD are planned to drive a [Three-phase motor](Three-phase-motor.md) from LiteX PWM.

- JC carries CAN bring-up stays on [CAN communication](Communication-with-CAN-devices.md). 

Milestones notes to reach CAN bringup are at [https://saketsinha.de/librecar-demo/](https://saketsinha.de/librecar-demo/).

- JB is used to run 10BASE-T1S. This is automotive Ethernet path on [10BASE-T1S bringup](10BASE-T1S-bringup.md).

The [10BASE-T1S LAN8670 module](https://github.com/disdi/10BaseT1S-PMOD) is designed and routed. LiteEth RMII/PLCA integration and a working 10BASE-T1S link remain open. Roadmap notes live in [Open Single Pair Ethernet](https://opensinglepairethernet.com/).

Putting both CAN and 10BASE-T1S on one SoC is [Zonal gateway](Zonal-gateway.md).

---

