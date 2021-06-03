# BlueROV DVL wiki

## introduction
The DVL estimates velocity relative to the sea bottom by sending acoustic waves from the four angled transducers and then measure the frequency shift (doppler effect) from the received echo. By combining the measurements of all four transducers and the time between each acoustic pulse, it is possible to very accurately estimate the speed and direction of movement.

This is the repository of the DVL group for Marine Robotics at Jacobs University. The file 'dvl-history.md' is our main working doc.


## LED Signals

* No green light: Power is off.

* Flashing green light (slow): DVL loocking for bottom lock.

* Fixed green light: DVL has bottom lock. The LED is mostly on and blinks quickly to show we are alive.

## DVL data

`wrx,[time],[vx],[vy],[vz],[fom],[altitude],[valid],[status]`

| name         | default value        | description                                                                 | Unit    |
| ------------ | -------------------- | --------------------------------------------------------------------------- |------   |
| `time`       |                      | Milliseconds since last velocity report                                     | ms      |
| `vx`         |                      | Measured velocity in x direction                                            | m/s     |
| `vy`         |                      | Measured velocity in y direction                                            | m/s     |
| `vz`         |                      | Measured velocity in z direction                                            | m/s     |
| `fom`        |                      | Figure of merit, a measure of the accuracy of the measured velocities       | m/s     |
| `altitude`   |                      |                                                                             | m       |
| `valid`      |                      | bottomlock and valid altitude and velocities (y/n)                          | boolean |
| `status`     |                      | 0 for normal operation, 1 for high temperature warning                      |         |

example of valid velocity
