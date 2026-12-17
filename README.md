# Mecanum-Wheel Robot

A student robotics project exploring omnidirectional movement through independent control of four DC motors and serial/Bluetooth commands.

## Project objective
Explore how a mecanum-wheel platform can translate in different directions and rotate by coordinating the wheel directions.

## Recovered firmware

| Sketch | Purpose |
| --- | --- |
| [Bluetooth control](bluetooth-control/BLUETOOTH_Mecanum/BLUETOOTH_Mecanum.ino) | HC-05 wireless command handling with translation and rotation modes |
| [Serial control](serial-control/mecanum_wheel_car__v1_/mecanum_wheel_car__v1_.ino) | Earlier serial-command movement experiment |

Both sketches are archived from the project backup with whitespace normalized. Their motor-direction and speed settings differ, so they are preserved separately rather than combined.

## Technologies and components
- Arduino and embedded C++
- Four DC motors and mecanum wheels
- L293D-compatible motor shield with the Adafruit Motor Shield V1 library (AFMotor)
- HC-05 Bluetooth module and SoftwareSerial

## Working principle
The microcontroller interprets incoming single-character commands and selects a corresponding motor-control routine. Coordinated motor direction and speed produce the intended movement. Actual motion depends on wheel arrangement and motor polarity.

## Technical learning
Motor interfacing, serial communication, independent motor control, movement logic and hardware troubleshooting.

## Project evidence
[Wiring and movement reference diagrams](https://drive.google.com/drive/folders/1J-2vWFHYMEuWf12_6lT_4owh34n_iX2o) (access depends on Drive permissions). These are reference visuals, not verified photographs of the original robot.

## Current status and limitations
Archived educational firmware; neither sketch has been compiled or hardware-tested during this portfolio preparation. The saved versions do not include a verified communication-loss timeout. The Bluetooth sketch also lacks initialization of the hardware serial port used for its debug print. Treat both as historical project material, not validated deployment firmware. Attribution for any earlier reference code is not established.
