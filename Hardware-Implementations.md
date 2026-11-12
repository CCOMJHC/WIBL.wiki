# Introduction

Using the Arduino core interface allows the firmware to be compiled for different hardware implementations with limited adjustments.  For the test implementations, for example, there are only modifications to the specific hardware GPIOs being used for the most part.

Details of the known implementations are provided here.

# ESP32 Implementation

The primary design for deployment of a low-cost logger uses an [ESP-WROOM-32](https://www.espressif.com/en/products/hardware/esp-wroom-32/overview) System-on-Module (SoM) which includes an [ESP32](https://www.espressif.com/en/products/hardware/socs) dual-core processor, 4MB flash storage, and a PCB antenna for WiFi.  This module also provides a direct high-speed SD interface, a CAN bus controller (apparently equivalent to an [SJA1000](https://www.nxp.com/products/interfaces/can-transceivers/stand-alone-can-controller:SJA1000T) chip), and UARTs for RS-422, so that there are minimal external requirements: a CAN bus transceiver, an RS-422 transceiver and opto-couplers along with a DC-DC converter for isolated receive of NMEA0183, and a micro-SD card holder and card (along with a power regulator, passives, and physical connectors).

The simplest version of this can be done with a simple breakout module and external discrete components:

![ESP32_Implementation.jpg](assets/HardwareImplementation-ESP32DevBoard.jpg)

although the more sophisticated WIBL (Wireless Inexpensive Bathymetry Logger) integrated version of the design:

![WIBL_Implementation.jpg](assets/WIBL-2.3-Assembled.jpg)

is generally preferred, and is described in detail here.  [Manufacturing information](Manufacturing) for the latest version of WIBL, including schematic, board layout, bill of materials, and pick-n-place positions, suitable for production through [JLCPCB](https://www.jlcpcb.com) are provided on the project's [website](https://wibl.ccom.unh.edu/pages/downloads.html).

## CAN Bus Interface

The implementation uses the standard CAN bus interface on GPIO16 (TX) and GPIO17 (RX).  Any plausible CAN transceiver can be used; the reference design uses the TJA1051T/3.

## RS-422 Bus Interface

The implementation uses UART1 and UART2 for the two receive channels, which are mapped to GPIO34 (RX1) and GPIO35 (RX2).  The TX side is generally not used, but can be useful for making a [hardware data simulator](Hardware-Simulator), and the two channels are mapped to GPIO18 (TX1) and GPIO19 (TX2).

## LSM6DS3 IMU Interface

The system design includes a small six degree of freedom IMU (three axes of acceleration, three axes of gyro rate measurements), the LSM6DS3.  This is relatively cheap and easy to interface through the I2C bus on GPIO22 (SCL) and GPIO21 (SDAT), and can provide relatively rapid motion estimates if required (certainly fast enough to monitor the motion of smallcraft).  The reference design has 10 kΩ pull-up resistors for I2C; these may need to be adjusted for other implementations.  The IMU interrupt line is connected to GPI37 (module pin 5) to allow the logger to react to new data being available, rather than polling the device.  By default, the firmware configures the IMU for 13Hz updates, 245 degrees/s full scale on the gyros, and 4.0G full scale on the accelerometers.

## SDIO Interface for SD Card

The standard `SD/MMC` interface on the ESP32 module is used; 47 kΩ pull-up resistors are used for all lines (opinions differ on whether this is wise, but it does appear to work).  This interface requires:

* DATA0: GPIO2
* DATA1: GPIO4
* DATA2: GPIO12
* DATA3: GPIO13
* CLK: GPIO14
* CMD: GPIO15

Note that these lines cannot be reassigned, since they are tied directly to the SD/MMC protocol controller on the ESP32 (the second of two, the other being used for the on-module flash).  The module also uses GPIO2 and GPIO12 for boot-strapping pins (i.e., to configure the module during the boot process), and therefore the system pulls those low when attempting to go into programming (download) mode, along with GPIO0 (which sets the module into download) so that the system boots appropriately.

## Indicator LEDs

By default, the firmware assumes that the red, green, and blue LEDs will be present on GPIOs 25, 26, and 27.  They do not need to exist, however, for the hardware to work: these are mostly just useful for debugging during development.  See [the firmware](Firmware) description for state indications using the LEDs.

# Arduino Due Implementation

For development, the better-developed Arduino Due platform was used, along with an [Adafruit Datalogger Shield](https://www.adafruit.com/product/1141) to provide the SD card interface, and the [Adafruit Bluefruit SPI friend](https://www.adafruit.com/product/2633) for Bluetooth LE connectivity.  The Due has a native CAN bus controller, and uses the [MCP2562](https://www.microchip.com/wwwproducts/en/MCP2562) chip for a CAN transceiver.

![ArduinoDue_Implementation.jpg](assets/HardwareImplementation-ArduinoDueDevBoard.jpg)

Note that BlueTooth is not used in hardware versions 2.0 and above.

## Bluefruit Module Interface

The Arduino Due has hardware SPI interfaces, but the Adafruit Datalogger Shield sits on the ICSP connector, and does not pass-through the SPI lines.  Consequently, the hardware SPI implementation can't be used for connection to the Bluetooth module.  Software SPI is used instead.  This uses pins:

* SCK: GPIO2
* MISO: GPIO3
* MOSI: GPIO4
* CS: GPIO5
* IRQ: GPIO6
* RST: GPIO7

## Indicator LEDs

By default, the firmware assumes that the red, green, and blue LEDs will be present on GPIOs 8, 9, and 22.  GPIOs 8 and 9 are the on-board LEDs on the Datalogger shield (green and red, respectively).  GPIO 22 for blue is essentially chosen at random, and isn't really required for V1.0 of the logger hardware.  See [the firmware](Firmware) description for state indications using the LEDs.

## RS-422 Bus Interface

The implementation uses UART1 and UART2 for the two receive channels, connected to GPIO19 and GPIO17, respectively.  The TX side is not used.

## SD Card Interface

The Datalogger shield automatically taps into the hardware SPI interface present on the ICSP connector on the Due, but uses GPIO 10 for chip-select on the SD card.  This is the default for the card, and therefore requires no modification.

# Test Environment

In order to test logging NMEA data, a simple transmitter of NMEA2000 and NMEA0183 data can be constructed by re-flashing a WIBL logger with [new firmware](Hardware-Simulator).

# Integrated Boards

## Development Board

A number of different approaches to manufacturing have been tested.  Initially, a "plug in module" version of the board was facilitated by building a PCB through [OSH Park](https://oshpark.com), who aggregate small-run PCBs into panels and then have the panel fabricated through a partner fab.  The resulting board:

![IMG_0014.jpg](assets/HardwareImplementation-OSHPark_Boards.jpg)

is designed to be used with through-hole components and sub-modules (e.g., the SD card), making assembly a lot simpler (although a little less dense).  This system, built from a version of [this schematic](https://github.com/CCOMJHC/WIBL/blob/main/Hardware/projects/DevBoardDemonstrator/ESP32-DevBoard-Prototype.sch), contains slightly more hardware than would be required for a standard data logger, and provides for fully-isolated transmit and receive channels for the RS-422 data, allowing the system to be used as a data generator in addition to a data logger.  RS-422 interface is by miniature screw terminals (right hand side), while NMEA2000 interface is via the standard male plug (top left), with optional termination and cable-shield to ground via pin headers.

The board is populated in height order:

![IMG_2069.jpg](https://bitbucket.org/repo/Lr68yLK/images/2036130827-IMG_2069.jpg)

with:

1. Resistors.

2. 19-pin headers for ESP32 module.

3. DIL sockets.

4. Capacitors.

5. Pin headers for jumpers, etc.

6. LEDs.

7. Screw terminal block.

8. DC/DC converter IC.

9. NMEA2000 socket.

The SD card module can be added at any point.  Fitting the ESP32 module into the 19-pin headers can be problematic, since the pin pitch doesn't appear to be exactly 2.54mm as might be expected.

## NEMO-30

A [CCOM](https://ccom.unh.edu) [Industrial Partner](https://ccom.unh.edu/partners), SeaID, has committed to building a commercially supported low-cost logger, called NEMO-30:

![SeaID-Nemo30-Annotations-small.jpg](assets/HardwareImplementation-SeaID_NEMO30.jpg)

For details, contact [SeaID](<mailto:kenneth@sea-id.org>).

## WIBL (Wireless Inexpensive Bathymetry Logger)

Assembling boards by hand can be difficult and time consuming, and a number of fabrication houses now provide Surface Mount Device assembly services in addition to PCB construction.  An example of this has been developed to demonstrate the possibility, and to assess the costs of manufacturing.  The resulting board:

![WIBL Board Version 2.4.1](assets/WIBL-2.4.1-Assembled.jpg)

integrates all of the components for the board, as detailled above.  Note that the board shown, v 2.4.1, is designed to allow the use of a DIP version of the RS-422 transceiver (top left in image), rather than an SMD version, which can be hard to procure for manufacturing.  The v 2.3.1 board has the configuration for SMD.  The v 2.5.1 version continues the use of the DIP version of the transceiver, and is slightly larger due to the addition of mounting holes.  All manufacturing files are available in the project [website](https://wibl.ccom.unh.edu/pages/downloads.html).

A switch-mode power supply is used to transform down from the nominal 12V input to 5V, and an LDO is then used to generate the 3.3V power supply for the ESP32, SD card, etc.  The board is based on [the KiCAD project](https://github.com/CCOMJHC/WIBL/blob/main/Hardware/projects/Current-KiCAD-Design) in the repository.  (Be sure to read the [readme file](https://github.com/CCOMJHC/WIBL/blob/main/Hardware/projects/Current-KiCAD-Design/README.md) in the repository for extra information on the KiCAD project, and specifically on library consistency issues that may occur.)  Board manufacturing files (Bill of Materials, Pick and Place) are also provided in the project [website](https://wibl.ccom.unh.edu/pages/downloads.html), along with Gerbers, formatted for construction at [JLCPCB](https://jlcpcb.com).

There are many possible ways to encapsulate the board so that it can be taken into the field.  The initial implementation for NMEA0183 used an IP65 enclosure to provide a measure of protection from the environment:

![2021-08-03_WIBL_EnclosureCompleted.jpg](assets/HardwareImplementation-IP65Enclosure.jpg)

The data wiring for the NMEA0183 is Cat-6 Ethernet unshielded twisted pair, using one pair for each receive and transmit channel.  The colour-coding is arbitrary, but the current implementation is:

* Blue/White (Ethernet pair 1): Receive channel 1.
* Orange/White (Ethernet pair 2): Receive channel 2.
* Green/White (Ethernet pair 3): Transmit channel 1.
* Brown/White (Ethernet pair 4): Transmit channel 2.

In each case, the solid coloured wire is used for the "A" line, and the white wire (with matching colour stripe) for the "B" line.  So, the blue wire is RX-1A, and the white with blue stripe is RX-1B, etc.

An alternative commercial option is a [Nanuk Nano 310](https://nanukcases.ca/products/nanuk-nano-310) box (reported by the Canadian Hydrographic Service's [Community Hydrography]((https://www.dfo-mpo.gc.ca/science/documents/hydrography-hydrographie/empowering-coastal-communities-autonomiser-communautes-cotieres-eng.pdf)) program), which fits the board very well:

![A WIBL 2.4.1 board in the Nanuk Nano 310 enclosure (exterior)](assets/HardwareImplementation-NanukNano310-Exterior.jpg)
![A WIBL 2.4.1 board in the Nanuk Nano 310 enclosure (interior)](assets/HardwareImplementation-NanukNano310-Interior.jpg)

The box is reported to be IP68 (essentially waterproof and dustproof when closed), and the o-ring seal on the NMEA2000 connector should maintain this once properly installed; interior mesh holders could be used for a dessicant package to manage humidity changes.

As a lower price option, the boards can use 3D-printed enclosures:

![WIBL Board 2.4.1 Printed Enclosure](assets/WIBL-2.4.1-PrintedBox.jpg)

the STLs for which are available in the manufacturing archive.  Typical materials costs in PLA are $3.50 (2023-03).

## GNSS Daughterboard

From WIBL hardware 2.5.2 it is possible to add a daughterboard to the logger containing the uBlox ZED-F9P receiver module, enabling GNSS capabilities for the logger.  This allows the logger to capture real-time estimates of position and time (keeping the time of day set on the board and reporting high-precision timestamps to match elapsed times for packets) and, critically, to record the raw observations from the receiver for post-processed positioning solutions.  This allows the post-processing software to implement the Trusted Community Bathymetry ([Calder et al., 2020](https://www.tandfonline.com/doi/full/10.1080/01490419.2020.1718255)) model of operation:

![WIBL Board 2.5.2 with GNSS daughterboard](assets/WIBL-2.5.2-GNSS.jpg)

This system requires at least firmware 1.8.0 to operate, and assumes an active antenna with 3.3V power supply from the board.