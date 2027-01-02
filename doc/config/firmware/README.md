# BearExxa V2

## Firmware Configuration

### Table of Contents

  1. [Original Prusa MK3(S, S+)](#original-prusa-mk3s-s)
  1. [Klipper or Kalico](#klipper-or-kalico)
  1. [Prusa AIO firmware (Marlin 2.x)](#prusa-aio-firmware-marlin-2x)
  1. [Generic](#generic)


### Original Prusa MK3(S, S+)

Please find all the modifications we applied for our custom firmware in the section [Modifications applied to the original Prusa firmware at github.com/bear-lab-3d/BearExxaV2-Prusa-Firmware](https://github.com/bear-lab-3d/BearExxaV2-Prusa-Firmware#modifications-applied-to-the-original-prusa-firmware)


### Klipper or Kalico

> [!IMPORTANT]
> We can only provide limited support for this firmware

> [!NOTE]
> These are not complete configurations. Please adjust your configuration to reflect the values below.

#### Extruder

##### For 13t pinion (custom motor)
```yaml
[extruder]
rotation_distance: 22.616
microsteps: 32
full_steps_per_rotation: 200
gear_ratio: 3.846:1
sensor_type: ATC Semitec 104NT-4-R025H42G
```

##### For 17t pinion
```yaml
[extruder]
rotation_distance: 22.616
microsteps: 32
full_steps_per_rotation: 200
gear_ratio: 2.94:1
sensor_type: ATC Semitec 104NT-4-R025H42G
```

#### Extruder motor driver
For TMC2209 and TMC2130 using the Klipper extension  [klipper_tmc_autotune](https://github.com/andrewmcgr/klipper_tmc_autotune).
```yaml
run_current: .39
```

#### X axis motor driver
For TMC2209 and TMC2130 using the Klipper extension  [klipper_tmc_autotune](https://github.com/andrewmcgr/klipper_tmc_autotune).
```yaml
run_current: .3
```
> [!NOTE]
> Using the TMC Autotune extension is not a requirement, and these motor currents are only a recommendation.
> 
> Please adjust these values according to the motors you are using, ideally >50% and <80% of the rated current.


### Prusa AIO firmware (Marlin 2.x)

> [!IMPORTANT]
> We can't provide support for this firmware, please refer to the original author

BearExxa V2 is supported by the Prusa AIO firmware. Please refer to the [GitHub](https://github.com/thisiskeithb/PrusaAIO) and [wiki](https://github.com/thisiskeithb/PrusaAIO/wiki) for the configuration.


### Generic

#### Extruder

```
Number of steps per motor rotation: 200
Microsteps: 32
Gear ratio for 13t pinion: 3.846:1  # custom motor
Gear ratio for 17t pinion: 2.94:1
Effective hobb gear diameter: 7.22mm
Running current: 420mA RMS
Holding current: 420mA RMS
Interpolation: true
Hotend thermistor: Semitec 104NT-4-R025H42G 
```

#### X axis

```
Number of steps per motor rotation: 200
Microsteps: 16
Running current: 300mA RMS
Holding current: 300mA RMS
Interpolation: true
 ```
