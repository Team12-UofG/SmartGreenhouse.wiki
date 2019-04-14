## Circuit Design

### UV Light Sensor
The UV light sensor system uses the Vishay VEML6075 sensor with pull-up resistors on the I2C bus. The schematic and PCB for this sensor can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware/UV%20Light%20Sensor).

### Environment Sensor
The environment sensor system uses the Bosch BME680 sensors which measure the temperature, relative humidity, air pressure and air quality. The circuit requires two pull-up resistors on the I2C bus. The schematic and PCB for this sensor can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware/Environment%20Sensor).

### Soil Moisture Sensor
The soil moisture sensor uses a waterproof capacitive probe, which consists of interdigitated tracks printed on a PCB. The probe is in series with a 1M Ohm resistor connected to the input of a buffer Op-Amp to reduce the parasitic capacitance produced by the leads of the probe. The output of the Op-Amp is fed into an ADC which converts the voltage reading from the capacitive probe into a digital value that can be read by the Raspberry Pi over I2C. The soil moisture readings return a value in the range of 0 to 255. Through testing with soils of different water content, it was found that "wet" soil produced a reading in the range of 10 to 40, whereas "dry" soil produced a reading of 60 or greater. Thus, a value of 60 was used as the threshold for "dry" soil. The schematic and PCB for this sensor can be found [here](https://github.com/Team12-UofG/SmartGreenhouse/tree/master/Hardware/Soil%20Moisture%20Sensor).

### Response Control 

### LED Matrices