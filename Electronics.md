<p align="center">
  <em>Quick links</em><br>
  <a href="#gearmotors">Gearmotors</a> - <a href="#encoders">Encoders</a> - <a href="#endstops">Endstops</a> - <a href="#motor-numbering">Motor numbering</a> - <a href="#db37-port">DB37 port</a> - <a href="#db15-port">DB15 port</a> - <a href="#motor-controllers">Motor controllers</a>
</p>

## Gearmotors
#### Used for base, shoulder, elbow, and wrist (bend)
* Make/model = Pittman GM9413G937-R3
* Voltage = 24VDC
* Current rating = 1.4A (max)
* Gear reduction ratio = 127.7:1
* [Datasheet](https://github.com/jasonwebb/loogie-robot-arm/blob/master/docs/datasheets/DC%20gearmotor%20(large)%20-%20GM9413-1.pdf)

#### Wrist (rotate)

* Make/model = Pittman GM8712F255-R2
* Voltage = 24VDC
* Current rating = 1.76A (max)
* Gear reduction ratio = 60.5:1
* [Datasheet](https://github.com/jasonwebb/loogie-robot-arm/blob/master/docs/datasheets/DC%20gearmotor%20(small)%20-%20GM8712-21.pdf)

## Encoders

#### Used for base, shoulder, elbow, and wrist (bend)
* Part number = HEDS-9100 C00
* Counts per revolution (CPR) = 100
* [Datasheet](https://github.com/jasonwebb/loogie-robot-arm/blob/master/docs/datasheets/Encoder%20-%20HEDS-9100.pdf)

#### Wrist (rotate)

* Part number = HEDS-5500 C04
* Counts per revolution (CPR) = 100
* [Datasheet](https://github.com/jasonwebb/loogie-robot-arm/blob/master/docs/datasheets/Encoder%20-%20HEDS-5500.pdf)

## Endstops

* All endstops are N.C. (normally-closed).

## Motor numbering
In various diagrams you'll see numbers used to identify motors. Here's how those numbers correspond to the motors:

* Motor 1 = gripper
* Motor 2 = wrist rotate
* Motor 3 = wrist bend
* Motor 4 = elbow
* Motor 5 = shoulder
* Motor 6 = base

## DB37 port
![DB37 pinout](https://raw.githubusercontent.com/jasonwebb/loogie-robot-arm/master/docs/images/db37-pin-mapping.png)

## DB15 port
![DB15 pinout](https://raw.githubusercontent.com/jasonwebb/loogie-robot-arm/master/docs/images/db15-pin-mapping.png)

## Motor controllers

Closed-loop control of the gearmotors is handled by a set of [RoboClaw 2x7A](http://www.basicmicro.com/Roboclaw-2x7A-Motor-Controller_p_13.html) drivers from Basicmicro.

Each motor controller allows for robust PID-based position control of up to two motors using real-time feedback from the quadrature encoders. In this project I plan to network these controllers to a single microcontroller and communicate with them via the provided "packet serial" interface. 