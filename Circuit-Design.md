## Circuit Design

### UV Light Sensor
The UV light sensor system uses the Vishay VEML6075 sensor with pull-up resistors on the I2C bus. The schematic and PCB for this sensor can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware/UV%20Light%20Sensor).

### Environment Sensor
The environment sensor system uses the Bosch BME680 sensors which measure the temperature, relative humidity, air pressure and air quality. The circuit requires two pull-up resistors on the I2C bus. The schematic and PCB for this sensor can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware/Environment%20Sensor).

### Soil Moisture Sensor
The soil moisture sensor uses a waterproof capacitive probe, which consists of interdigitated tracks printed on a PCB. The probe is in series with a 1M Ohm resistor connected to the input of a buffer Op-Amp to reduce the parasitic capacitance produced by the leads of the probe. The output of the Op-Amp is fed into an ADC which converts the voltage reading from the capacitive probe into a digital value that can be read by the Raspberry Pi over I2C. The soil moisture readings return a value in the range of 0 to 255. Through testing with soils of different water content, it was found that "wet" soil produced a reading in the range of 10 to 40, whereas "dry" soil produced a reading of 60 or greater. Thus, a value of 60 was used as the threshold for "dry" soil. The schematic and PCB for this sensor can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware/Soil%20Moisture%20Sensor).

### Response Control 
#### LED Growth Panels
The LED growth panels are designed using ultra-bright red and blue LEDs to maximise foliage growth and flowering. The LED growth panels are powered from the 5V supply from the Raspberry Pi and are controlled using an N-channel MOSFET, which is switched on using one of the output pins of the Raspberry Pi. The schematic and PCB for the LED growth panels and the controller can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware). The first Smart Greenhouse features marigolds, which require 6 to 8 hours of sunlight daily [1]. Therefore, if the UV light level falls below a UV Index of 3, then it signifies that the light level is low [2]. This will cause the LEDs to turn on. The control of the LED growth panels can also be done through the website. The LED growth panels themselves can be placed on any smooth surface in the greenhouse due to their suction cups.

#### Electric Heat Mat
The electric heat mat is powered from the 5V supply from the Raspberry Pi and are controlled using an N-channel MOSFET, which is switched on using one of the output pins of the Raspberry Pi. Terminal blocks are used for the output connections to the LED panels and the electric heat mat, as this is the most secure type of connector. 4 pin and 2 pin molex connectors have been as the 5v supply and GPIO input respectively. These connectors are polarised and of different sizes to ensure all connections are made correctly. The schematic and PCB for the electric heat mat and the controller can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware). Since the Smart Greenhouse Marigold flowers require a temperature range of 18&deg;C to 20&deg;C for optimal growth but cannot service in temperatures below 10&deg;C [3], the electric heat mat will turn on when the temperature falls below 18&deg;C.


#### Automated Watering System
The automated watering system uses a DC pump submerged in a small water tank, which is connected to plastic tubing to provide the plants with water. The control circuit for the automated watering system uses an N-channel MOSFET, which is switched on using one of the output pins of the Raspberry Pi. The DC pump requires its own power supply, to provide DC 12V at 0.5A; this low current supply is extremely safe to use. A flyback diode has been used in parallel with the DC pump to protect the circuit against any sudden voltage spikes produced by the DC pump as a result of the supply current being suddenly reduced or interrupted. 2 pin molex connectors have been used for convenience on this small breakout module, as the DC pump has in-built connection. The PCB comes pre-mounted to the Raspberry Pi with all connections already made. The schematic and PCB for control circuit can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware).


### Smart Greenhouse Pi HAT
The Raspberry Pi HAT sits on top of the Pi to provide safe and sturdy communication between the Smart Greenhouse sensors and response system to the Raspberry Pi. The sturdy connection ports are molex connectors, which are polarised to ensure correct orientation to prevent any damage to the Smart Greenhouse sensors. Additional ports have been included for use with other breakout modules and for future additions to the Smart Greenhouse hardware.

The Smart Greenhouse sensors can be connected to any of the I2C and 3v3 ports, as each device has a unique address that is used to identify itself over I2C. The connector size to the Smart Greenhouse Pi HAT depends on the application, for example the I2C ports are 2 pin molex connectors and the 3v3 ports are 3 pin molex connectors to ensure that everything is connected properly. Additionally, the molex connectors can only be connected in one orientation to prevent any damage to the Smart Greenhouse sensors or response system. 

Features:
* HAT format board
* 6x I2C ports (2 pin)
* 3x GPIO access ports (4 pin)
* 3x 3v3 supply access ports (3 pin)
* 2x 5V supply access port (6 pin)
* Standoffs to hold the Pi HAT securely
* Reverse polarity protection built into the 5v and 3v3 supply ports


[1] https://ipm.missouri.edu/MEG/2010/4/The-Marvelous-Marigold/

[2] https://www.epa.gov/sunsafety/uv-index-scale-1

[3] https://www.quickcrop.co.uk/learning/plant/marigold