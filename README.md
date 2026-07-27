<img width="4032" height="3024" alt="PXL_20260727_214221181" src="https://github.com/user-attachments/assets/e2d72915-4f9b-43b6-81dc-d5fdfe59a3d3" />
# Arduino HC-SR04 Ultrasonic Distance Sensor

## Overview
This project uses an Arduino UNO R3 and an HC-SR04 ultrasonic sensor to measure the distance of objects in centimeters.

The Arduino sends ultrasonic pulses through the sensor and calculates the distance based on the time it takes for the echo to return.

## Components Used
- Arduino UNO R3
- Sensor Shield V5.0
- HC-SR04 Ultrasonic Sensor
- Female-to-female jumper wires
- USB cable

## Wiring

HC-SR04 | Sensor Shield
--- | ---
VCC | V2 (5V)
GND | G2 (Ground)
Trig | S2
Echo | S3

## How It Works
1. The Arduino sends a trigger pulse to the HC-SR04.
2. The sensor sends out an ultrasonic wave.
3. The wave reflects off an object and returns to the sensor.
4. The Arduino measures the return time and converts it into distance.
5. The distance is displayed in the Serial Monitor.

## Example Output

Distance: 25 cm  
Distance: 24 cm  
Distance: 80 cm

## Future Improvements
- Add a servo to create a scanning radar system
- Create a visual distance display
- Integrate the sensor into an autonomous rover

## Author
Saman
