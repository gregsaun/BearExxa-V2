# BearExxa V2


## Table of contents
  1. [Introduction](#introduction)
  1. [Features](#features)
  1. [Disclaimer](#disclaimer)
  1. [Project Status](#project-status)
  1. [How To](#how-to)
  1. [Compatibility](#compatibility)
  1. [Bill Of Materials](#bill-of-materials)
  1. [Download](#download)
  1. [Print Settings](#print-settings)
  1. [Assembly Guide](#assembly-guide)
  1. [Configuration](#configuration)
  1. [Optional Parts](#optional-parts)
  1. [Official Kit](#official-kit)
  1. [Community, Help And Contact](#community-help-and-contact)
  1. [Support My Work](#support-my-work)
  1. [Credits And Thank you](#credits-and-thank-you)
  1. [License](#license)


## Introduction 

This is the repository for the Bear EXtruder and X Axis version 2 also called "BearExxa V2". It's intended to improve Prusa MK3(S, S+) print quality, speed, reliability and serviceability. It's the [BearExxa V1](https://github.com/gregsaun/bear_extruder_and_x_axis) successor.

![BearExxa V2 left view](extra/images/assembly_01.jpg)

![BearExxa V2 right view](extra/images/assembly_02.jpg)


## Features

  - Compatible with stock Prusa MK3(S, S+) hardware as well as Bear frame
  - High print quality by solving both repetitive and random extrusion artifacts. Read our [Design Goals](extra/design_goals.md) for more information
  - High torque and cold extruder motor for the best reliability and print quality in all conditions
  - Compatible with custom LDO motor with 13 teeth or Bondtech BMG motor with the standard 17 teeth
  - Light print head without compromising features
  - Short filament path
  - Built-in filament sensor
  - Stiffer X axis
  - Efficient belt tensioning system
  - E3D Revo hotend with quick swap nozzles
  - Super quick and easy to service
  - Optimized for high reliability
  - Compatible with Bondtech IDGA gears (optional)
  - Support multicolour printing like MMU or ERCF (experimental)
  - Improved cable management
  - Special attention to safety with CE compliant hardware and careful testing
  - No special tools, no crimping, no soldering and no difficult adjustments required during the assembly
  - Detailed assembly guides and documentation
  - Certified open source hardware by OSHWA, certification ID [CH000027](https://certification.oshwa.org/ch000027.html)
 
:arrow_right: [Read our detailed Design Goals](extra/design_goals.md) to understand how we engineered those features.

[![OSHW CH000027 certified open source hardware](extra/oshw_cert_ch000027.png)](https://certification.oshwa.org/ch000027.html)


## Disclaimer

This project is only to provide an alternative extruder and X axis to your Prusa printers. We are not related to Prusa Research. We cannot be taken responsible for any damages you may do by using this project nor any decision Prusa would take on you (e.g.: loosing warranty). This project is at your own risk.


## Project Status

Status: Building RC1 release


## How To

How to print, build and start using the BearExxa V2:

1. Read the [Project Status](#project-status), [Disclaimer](#disclaimer) and [Compatibility](#compatibility) to make sure you agree to the limitations
2. Buy the official BearExxa v2 kit or gather the parts using the [BOM](#bill-of-materials)
3. Buy the filament according to the [Print Settings](#print-settings)
4. [Download](#download) the BearExxa V2 printed parts
5. Calibrate your filaments with our [Calibration Guide](https://guides.bear-lab.com/Guide/Extrusion+multiplier+and+filament+diameter/8)
6. Slice and print the parts according to the [Print Settings](#print-settings)
7. Follow the [Assembly Guide](#assembly-guide)
8. Enjoy your new extruder :)


## Compatibility

The BearExxa V2 is compatible with Prusa MK3(S, S+). The original and Bear frames are both supported. The stock firmware can be used except for the initial calibration (self tests) for which we provide our own firmware.

  - :green_circle: Prusa MK3, MK3S and MK3S+
  - :green_circle: Original Prusa frame
  - :green_circle: Bear Upgrade frame
  - :green_circle: Custom firmware
  - :yellow_circle: Original firmware is partially supported ([more info](doc/compatibility.md)). We provide a custom firmware
  - :red_circle: Prusa MK2, MK2.5, MK2.5S
  - :red_circle: Prusa MK3(S, S+) extruder on BearExxa X axis (without BearExxa extruder)

:arrow_right: [Read all the compatibilities in details here](doc/compatibility.md)



## Bill Of Materials

The BOM includes the list of printed parts and hardware needed.

:arrow_right: [Read the BOM here](doc/bom.md)


## Download

Click here to download the printed parts for currently the recommended version (v2.0.0-rc.1:

[![Static Badge](https://img.shields.io/badge/download_bearexxa_v2_files-blue?style=for-the-badge)](../../releases/download/2.0.0-rc.1/bearexxa2_printed_parts.zip)



## Print Settings

> [!WARNING]
> Follow the recommended print settings and [**calibrate your extrusion multiplier**](https://www.ifixit.com/Guide/Extrusion+multiplier+and+filament+diameter/247678) before printing the parts.

:arrow_right: [Read the print settings here](doc/print_settings.md)


## Assembly Guide

For the time being we only provide a quick assembly guide.

:arrow_right: [Read the quick assembly guide here](doc/quick_assembly_guide/README.md)


## Configuration

Configurations needed for steppers and extruder values.

> [!NOTE]
> The configuration for the Original Prusa MK2.5(S, S+) and MK3(S, S+) is covered in the assembly guide.

➡️ [Find the configuration here](doc/config)


## Optional Parts

### Official optional parts

  - Bondtech IDGA gears: [optional_parts/bondtech_idga](optional_parts/bondtech_idga)
  - Multicolour with MMU or ERCF: [optional_parts/mmu_ercf](optional_parts/mmu_ercf)
  - Reverse Bowden: [optional_parts/reverse_bowden](optional_parts/reverse_bowden)
  - X-end tensioner for original Prusa smooth idler: [optional_parts/x_end_idler_tensioner_mk3_smooth](optional_parts/x_end_idler_tensioner_mk3_smooth)

Click here to download all optional parts (v2.0.0-rc.1):

[![Static Badge](https://img.shields.io/badge/download_optional_parts-blue?style=for-the-badge)](../../releases/download/2.0.0-rc.1/bearexxa2_optional_parts.zip)


### Community's optional parts

Find optional parts designed by the community at [ifixit.com/Wiki/Bear_Community_Optional_Parts](https://www.ifixit.com/Wiki/Bear_Community_Optional_Parts).


## Official Kit

> [!NOTE]
> The official kit is available on demand, please [contact me](#community-help-and-contact) if you like to get one.

### What's included
  - Custom extruder motor by LDO Motors (read the [Design Goals](extra/design_goals.md) for more information)
  - Hotend fan with tachometer wire to pass Prusa firmware self tests and have extra safety
  - Quality toothed idler with dual bearings and correctly sized flanges
  - Wires and textile sleeve for a clean wiring
  - Bondtech hardware
  - All the necessary small hardware (screws, nuts, dowel pins, PTFE tube, etc.)

### What's not included
As the kit is dedicated to Original Prusa printers the kit doesn't include:
  - Z axis Lead screw nuts
  - X axis smooth rods
  - X and Z axis linear bearings
  - X axis motor
  - Filament sensor PCB, ball and magnets
  - SuperPinda (or Pinda v2)

To allow flexibility on the hotend side the kit doesn't include:
  - E3D Revo Micro heatsink
  - E3D Revo HeaterCore
  - E3D Revo nozzle


## Community, Help And Contact

- Bluesky: [@gregsaunier.bsky.social](https://bsky.app/profile/gregsaunier.bsky.social)
- Discord server "The 602 Wasteland": [discordapp.com/invite/hYUjSnW](https://discordapp.com/invite/hYUjSnW)
- GitHub: [github.com/gregsaun](https://github.com/gregsaun)
- Mastodon: [fosstodon.org/@bear_lab](https://fosstodon.org/@bear_lab)
- Patreon: [patreon.com/gregsaun](https://www.patreon.com/gregsaun)

Do not hesitate to ask if you have a question. My DM are open.


## Support My Work

The bear project is made possible thanks to its supporters. You can help via

- Patreon: [patreon.com/gregsaun](https://www.patreon.com/gregsaun)
- PayPal: [paypal.me/gregsaun](https://www.paypal.me/gregsaun)
- GitHub Sponsor: [github.com/sponsors/gregsaun](https://github.com/sponsors/gregsaun)

Massive thank you in advance :heart:


## Credits And Thank You

- The close help of Florian Däubler, [Paul_GD](https://github.com/PaulGD03), [Schaun Doe](https://www.printables.com/@ShaunDoe), Sleene and  [vertigo235](https://www.printables.com/@vertigo235_33)
- All [my Patreons](https://www.patreon.com/gregsaun), it would have been impossible without their help
- [LDO Motors](https://ldomotors.com) for their continuous and precious support and sponsoring. LDO will manufacture the official kit for the final release with a custom stepper
- [E3D Online](https://e3d-online.com) for providing free hotends for development
- [Bondtech](https://www.bondtech.se) for providing free IDGA gears for development
- The [fan duct knob](https://www.printables.com/model/113157-bear-extruder-v1-fan-duct-knob) by Amelia Marie Collins
- [René Jurack](https://rene-jurack.de) for helping me on CFD simulation for the nozzle fan duct
- [Credits from BearExxa V1](https://github.com/gregsaun/bear_extruder_and_x_axis?tab=readme-ov-file#credit-and-inspiration) related to X Ends: Vecko Kojchevski, Arnaud Rousseau and Jon Madden
- Keith Bennett for making the [Prusa AIO firmware](https://github.com/thisiskeithb/PrusaAIO) compatible
- [iFixit](https://www.ifixit.com/) for storing Bear projects assembly guides
- [PoiTEE](https://x.com/PoiTEE) for the great talks and testing
- [FilamentFrenzy](https://x.com/FilamentFrenzy) for having tested and make noise for an early version
- Prusa Research for their MK3 designs
- Adrian Bowyer for inventing [RepRap](https://reprap.org)

Thank you everyone :heart:


## License

The Bear EXtruder and X Axis v2 (BearExxa V2) is an open-source hardware project created from scratch by Grégoire Saunier with help and inspiration from the people and companies listed under "Credits and Thank You" as well as contributions linked to this repository.

All texts, images, PDF files and animations in this repository are licensed under the terms of the CC-BY-SA 4.0 license. The full license text of CC-BY-SA 4.0 is available in this repository at [`./LICENSE-CC-BY-SA-4.0`](./LICENSE-CC-BY-SA-4.0). Read more about this license [here](https://creativecommons.org/licenses/by-sa/4.0/).

All G-code files in this repository are licensed under the terms of the MIT license. The full license text of MIT is available in this repository at [`./LICENSE-MIT`](./LICENSE-MIT). Read more about this license [here](https://opensource.org/license/MIT).

All content in this repository, except for texts, images, PDF files, animations and G-code files is licensed under the terms of the CERN-OHL-P v2 license. The full license text of CERN-OHL-P v2 is available in this repository at [`./LICENSE`](./LICENSE). Read more about this license [here](https://cern-ohl.web.cern.ch/).
