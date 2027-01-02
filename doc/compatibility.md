# BearExxa V2

## Compatibility


### Frame

The BearExxa V2 is compatible with both Original and Bear frames of Prusa MK3(S, S+).

Original Prusa MK2(S) and MK2.5(S) frame are **not compatible**.


### X axis

#### Bearexxa V1 X axis

The X axis of BearExxa V1 or BearMera (E3D Hemera) is compatible with the BearExxa V2 extruder.

#### Original Prusa X axis and Extruder

The BearExxa V2 extruder is **only compatible** with the Bear X axis.

And the Bear X axis is **not compatible** with the Original Prusa extruder.

The main reason is that the belt path is different.


### Extruder motor

Starting from RC1 release, the BearExxa V2 is compatible with those 3 stepper motors:
- Our custom LDO motor (has a 13 teeth pinion) from [our official kit](/README.md#official-kit)
- Pancake motor NEMA 17 25mm LDO 42STH25-1004AC with the [Bondtech 17 teeth pinion](https://www.bondtech.se/product/motor-gear)
- Bondtech BMG OSM 17HS10-0704S with the [Bondtech 17 teeth pinion](https://www.bondtech.se/product/motor-gear)

It is possible that other NEMA 17 pancake stepper are compatible. The most limiting factor would be the shaft length of 25mm. You will also have to determine the wiring of phases by yourself.

### Firmware

#### BearExxa V2 Prusa firmware

We have developed a custom firmware based on the latest Prusa firnware version. This is the official BearExxa V2 firmware. You can find more information at [github.com/bear-lab-3d/BearExxaV2-Prusa-Firmware](https://github.com/bear-lab-3d/BearExxaV2-Prusa-Firmware).

This firmware is compatible with Prusa MK3(S, S+) only. MK2(S) and MK2.5(S) are **not compatible**.

#### Original Prusa firmware

> [!IMPORTANT]
> This is provided for information but we do not recommend to use the original Prusa firmware. Use the BearExxa V2 Prusa Firmware instead.

The stock Prusa firmware is supported with the following conditions:
- Self tests and XYZ calibrations need to be done with the [BearExxa V2 Prusa firmware](#bearexxa-v2-prusa-firmware) and then you have to flash the stock Prusa firmware. All the normal printing routines, including first layer calibrations, will work as normal with the stock Prusa firmware
- The thermal algorithm for the hotend introduced in the very latest Prusa firmwares can sometimes cause issues with the fast Revo heating. There are commands to use the previous standard method (we provide the documentation to do it)
- If you are using the official E3D Revo Micro fan (with two wires) youbhave to disable fan checks

You will also have to send the following g-code commands:
```
M350 E16   ;set 1/16 microstepping
M92 E415   ;set esteps
M500       ;save to eeprom
```

#### Klipper and Kalico

> [!IMPORTANT]
> We can only provide limited support for this firmware

We provide some Klipper and Kalico parameters in [/doc/config/firmware]

#### Prusa AIO Marlin 2.x

> [!IMPORTANT]
> We can't provide support for this firmware

[Prusa AIO Marlin 2.x firmware](https://github.com/thisiskeithb/PrusaAIO) has a version for BearExxa V2. This firmware can run on some 32b boards. Thanks Keith for this impressive work!


### MMU and ERCF

The extruder is designed from scratch to be capable of multicolour printing with systems like Prusa MMU or ERCF but it is experimental as we only provide parts and some documentation but **not configurations**. You can find all informations in [optional parts/mmu_ercf](/optional_parts/mmu_ercf/).
