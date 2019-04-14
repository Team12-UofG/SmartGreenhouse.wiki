## Component List 
| Item          | Source         | Price         | Link  |
| ------------- |-------------   |-------------   | ----- |
| Planter       | Zoro | £4.79 | [here](https://www.zoro.co.uk/shop/office-supplies-and-stationery/plastic-storage-boxes/allstore-5-8ltr-350x190x120mm-storage-box-with-lid/ps/ZT1053115X?utm_campaign=pla-Office+Supplies+%26+Stationery+-+&utm_source=google&utm_medium=shopping-pla&utm_keyword=ZT1053115X&istCompanyId=6aa6787b-063e-4414-802d-129f235df603&istItemId=wtqitaqqxr&istBid=tztx&gclid=CjwKCAiAqOriBRAfEiwAEb9oXVgaVr7igdg9EMyAitKHyWwhL_ADk_pCZo07LlG5CLdbwRtpNXiO1RoCmfgQAvD_BwE) |
| GreenHouse     | IKEA      |   £12.00 | [here](https://www.ikea.com/gb/en/products/decoration/plants-pots-stands/socker-greenhouse-white-art-70186603/) |
| Soil           | Amazon      |    £6.25 | [here](https://www.amazon.co.uk/Westland-Houseplant-Potting-Compost-Enriched/dp/B0765YZN47/ref=sr_1_1?s=outdoors&ie=UTF8&qid=1549455334&sr=1-1&keywords=2l%2Bsoil&th=1) |
| Vishay VEML6075 UV Light Sensor | Farnell      |    £2.32 |    [here](https://uk.farnell.com/vishay/veml6075/light-sensor-digital-i2c/dp/2523611)      |
| Bosch BME680 Environment sensor | RS Online      |    £15.95 |     [here](https://uk.rs-online.com/web/p/products/1767943/?grossPrice=Y&cm_mmc=UK-PPC-DS3A-_-google-_-3_UK_EN_Temperature+Sensors+%26+Humidity+Sensors_Bosch+Sensortec_Exact-_-Bosch+Sensortec+-+Temperature+Sensors+%26+Humidity+Sensors+-+1767943-_-bme680&matchtype=e&kwd-320472624184&s_kwcid=AL!7457!3!315332403730!e!!g!!bme680&gclid=CjwKCAiAqOriBRAfEiwAEb9oXSnZUJpcRgREnbH8uz0gloWG1HzE3Zg4n9WtB_9hyaTsoccKkxFx4xoCMgkQAvD_BwE&gclsrc=aw.ds)  |
| Electric heating pad 10cm x 5cm          | Pimoroni      |    £5.00 |      [here](https://shop.pimoroni.com/products/electric-heating-pad-10cm-x-5cm#description)    |
| MCP6291T-E/OT Microchip OpAmp           | Mouser      |    £0.51 |    [here](https://www.mouser.co.uk/ProductDetail/Microchip-Technology/MCP6291-E-P?qs=sGAEpiMZZMsUzhEcHltCudYpS%2fj7d0X9)     |
| MCP3426 ADC           | Mouser      |    £2.07 |    [here](https://www.mouser.co.uk/ProductDetail/Microchip-Technology/MCP3426A0-E-MS?qs=sGAEpiMZZMvTvDTV69d2QhdGLEw1nHimlJe7apZi%2fPg%3d)     |
| Decdeal Mini Brushless Water Pump DC12V 5W         | Amazon      |    £7.99 |     [here](https://www.amazon.co.uk/Decdeal-Ultra-quiet-Waterproof-Submersible-Circulating/dp/B00LEETLS8/ref=sr_1_5?keywords=small+water+pump&qid=1552762662&s=outdoors&sr=1-5)    |
| DC12V 5W plug          |Farnell| £6.42             | [here](https://cpc.farnell.com/ideal-power/15dys605-120050w-5/ac-dc-power-supply-12v-500ma-vi/dp/PW04135)|
| Water piping 9mm x 12mm          |   Amazon |  £2.99      |  [here](https://www.amazon.co.uk/Metres-Flexible-Tubing-Aquarium-Plastic/dp/B0764MWS2Q/ref=sr_1_59?keywords=9mm+water+pump+pipe&qid=1553686883&s=diy&sr=1-59)      |
| Raspberry Pi Header          |   Mouser | £1.14      | [here](https://www.mouser.co.uk/ProductDetail/Adafruit/2222?qs=sGAEpiMZZMsMyYRRhGMFNhmPBiclXg21QVJnSoTyCdM%3D)       |
| STP36NF06L Nchannel MOSFET (x3)    |   Mouser |       £3.15   |   [here](https://www.mouser.co.uk/ProductDetail/STMicroelectronics/STP36NF06L?qs=VREXnN%2FAp%252Bs1GSYBEqE5Vw==) |
| 5mm Blue LED (x16) | Farnell | £4.48 | [here](https://uk.farnell.com/optek-technology/ovlfr3c7/led-5mm-30deg-red/dp/1497975)|
| 5mm Red LED  (x40) | Farnell | £3.36 | [here](https://uk.farnell.com/vishay/tlcr5800/led-5mm-red-35cd-616nm/dp/4912445)|

Total cost: £75

Miscellaneous
* 56 Ohm Resistor (x20) 
* 100 Ohm Resistor (x16)
* 1k Ohm Resistor (x4)
* 2.2k Ohm Resistor (x2)
* 4.7k Ohm Resistor (x2)
* 10k Ohm Resistor (x6) 
* 1M Ohm Resistor (x1)
* 10uF Capacitor (x1)
* 100nF Capacitor (x4)
* 1N4148 Diode (x4)
* BA15004 Diode (x1)
* Molex connectors
* Terminal blocks
* Cables

## Selection Reasoning
The three key requirements for a plant to grow are: light, water, and heat. As such, the SmartGreenhouse system was developed to monitor and meet the requirements to keep a plant happy and healthy.
The UV light sensor and environment sensor were chosen as they are both digital sensors that can communicate with the Raspberry Pi over I2C. The Bosch BME680 is the only environment sensor in its price range with the ability to give a reading for the air quality. Additionally, the VEML6075 is the only UV light sensor available, all other digital light sensors do not measure UVA and UVB, which is required for plants to grow. A digital soil moisture sensor was not available and so a capacitive soil moisture sensor was developed as resistive soil moisture sensors are susceptible to corrosion and thus the performance degrades over time. The design of the capacitive soil moisture sensor is based on a novel sensor design proposed by N. R. Harris and A. Stonard ([see](https://www.researchgate.net/publication/329373426_A_Printed_Capacitance_Sensor_for_Soil_Moisture_Measurement)).

The soil moisture sensor uses a waterproof capacitive probe, which consists of interdigitated tracks printed on a PCB. The probe is in series with a 1M Ohm resistor connected to the input of a buffer Op-Amp to reduce the parasitic capacitance produced by the leads of the probe. The output of the Op-Amp is fed into an ADC which converts the voltage reading from the capacitive probe into a digital value that can be read by the Raspberry Pi over I2C.