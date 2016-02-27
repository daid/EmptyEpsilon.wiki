# Configure hardware.ini

The basis of hardware configuration is `hardware.ini` file. Used to configure lights, sounds, smoke and such systems to be triggered by events in the game or changes of the game state. For example illuminate the room of blue color when shields are up or blink lights when your ship takes hull damage.

This article shows the basics of configuration but doesn't cover DMX configuration.

## `hardware.ini`

The file is not created by game so it needs to be created manually. The table below shows where `hardware.ini` must be created.

| Operation system | Location of `hardware.ini`                                           |
|------------------|----------------------------------------------------------------------|
| Linux, Mac OS X  | `~/.emptyepsilon/hardware.ini`                                       |
| Windows          | `hardware.ini` is in the same directory where `EmptyEpsilon.exe` is. |


## Sections
`hardware.ini` consists of sections. Each section starts with `[...]` and ends with an empty line. Comment lines start with `#`.

#### `[hardware]`

Only one `device` can be defined at a time. Below are all supported devices. `VirtualOutputDevice` is for debugging as it draws device blocks on top of the game. Port is the device name of the port where your dmx device is connected. For using VirtualOutputDevice port name doesn't need to be valid.

```
[hardware]
device = DMX512SerialDevice
device = EnttecDMXProDevice
device = VirtualOutputDevice
port = COM1
```

#### `[channels]`

To use a channel a name must be assigned to it. In this case we're configuring three lamps. `4channelSpot` represents generic rgb device that needs four channels, one for intensity and three for each color channel. `MainCabinLights` and `WarningLights` need one channel respectively.
There is 512 channels available to use.
```
[channels]
MainCabinLights    = 1
WarningLights      = 2

4channelSpotIntensity = 10
4channelSpotRed       = 11
4channelSpotGreen     = 12
4channelSpotBlue      = 13
```

#### `[state]`

To simply turn on lights give a value to some channel. The value is float.

```
[state]
condition = Always           # The simplest condition
target = MainCabinLight      # Channel
value = 1                    # value can be 0..1
```

To turn on all lights on 4 channel device you need to create similar state for each of the colors and one for the intensity. You can change colors by tweaking color values and dim the light by tweaking intensity.

```
[state]
condition = Always
target = 4channelSpotIntensity
value = 1

[state]
condition = Always
target = 4channelSpotRed
value = 1

[state]
condition = Always
target = 4channelSpotGreen
value = 1

[state]
condition = Always
target = 4channelSpotBlue
value = 1
```

`condition` can of course be more complex. This section set's cabin light to 50% when the game is not yet started.

```
[state]
condition = HasShip == 0
target = MainCabinLight
value = 0.5
```

It's possible to light up warning lights when the ship has taken quite a lot of damage.

```
[state]
condition = Hull < 50
target = WarningLight
value = 0.5
```

State can also have effects. Two different effects are supported, `Glow` and `Blink`.

`Glow`
```
[state]
condition = ShieldsUp
target = WarningLights
effect = Glow               # Effect name
min_value = 0.3
max_value = 1
time = 1.0                  # Seconds
```

`Blink`
```
[state]
condition = Hull < 50
target = WarningLights
effect = Blink          # Effect name
on_time = 0.1           # Seconds
off_time = 0.1          # Seconds
```


### `[event]`

Events are one time only type of things. For example when the ship takes a hit lights blink.

`trigger` is a parameter to look for. When it changes the event fires. Before `trigger` it's possible to have operator `<` or `>`. Couple of examples:

```
[event]
trigger = HasShip
target = WarningLights
runtime = 1.0             # Seconds
value = 1.0

[event]
trigger = Energy          # Energy level changes
target = MainCabinLights
runtime = 1.0
value = 1.0

[event]
trigger = <Hull           # Hull takes damage
target = WarningLights
runtime = 1.0
value = 1.0
```