# Line-following-rc

A simple Arduino-based line-following robot that uses two IR sensors and an L298N motor driver to follow a dark line on a lighter surface.

## What it does
- Reads the left and right IR sensors
- Moves forward when both sensors detect the line
- Turns left or right when one sensor loses the line
- Stops when both sensors are off the line

## Hardware used
- Arduino board
- L298N motor driver
- 2 DC motors
- 2 IR sensors
- Power supply for the motors

## Pin mapping
- ENA -> D5
- IN1 -> D8
- IN2 -> D9
- ENB -> D6
- IN3 -> D10
- IN4 -> D11
- LEFT_SENSOR -> D2
- RIGHT_SENSOR -> D3

## Upload instructions
1. Open the sketch in the Arduino IDE.
2. Select your board and COM port.
3. Upload the sketch to the Arduino.
4. Power the robot and place it on a track with a dark line.

## Notes
- The sketch assumes the black line reads as LOW and the white surface reads as HIGH.
- You may need to adjust the motor speed value if the robot is too slow or too fast.
