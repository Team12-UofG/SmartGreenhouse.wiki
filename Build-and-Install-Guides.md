## Build Instructions
**Greenhouse**  
1. Remove all greenhouse components from packaging. 
1. Slide the smaller side panels into the edge of the larger panels. 
1. Attach the hinged roof panels on to inside of the greenhouse. 
1. Peel off the plastic coating from both sides of the window panes. 
1. Move the greenhouse onto the tray and place in the desired position e.g. on a windowsill, on a patio/deck.

**Planter**  
1. Take the transparent planter, your desired soil, and plants, bulbs or seeds. 
1. Pour soil into the planter until it is approximately 3/4 full. 
1. Plant the plants, bulbs or seeds according to instructions regarding spacing and depth. 
1. If required, water the plants. 
1. Place the planter within the greenhouse, onto the tray.
<p align="center">
  <br><br>
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/IMG_8984.JPG" width="400">
</p>
<p align="center">
<i> Assembled greenhouse and planter with Marigold sprouts.</i>
</p>

**Watering System**  
1. Place the water tank alongside the greenhouse on a flat surface. 
1. Stick the motor to the bottom internal face of the tank, such that the output pipe (facing upwards) aligns with the hole in the lid. 
1. Attach the pipe to the outlet pipe, feed through the lid and into the greenhouse. 
1. Secure to the wall using the moveable suction cups. 
1. Feed round the inside walls of the planter and ensure the drip holes faces onto the soil bed. 
1. Fill the water tank to above the motor, only once set up is complete.
<p align="center">
  <br><br>
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/WaterTank.jpg" height="225">
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/WateringPipe1.JPG" width="260">
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/Wateringpipe2.JPG" width="260">
</p>
<p align="center">
<i> Watering system: tank and piping positioning.</i>
</p>

**LED Panels**  
1. Gently moisten the suction cups on the back of the panels i.e. breathe warm breath towards them.
1. Place one panel onto each of the hinged roof panels. 
1. Apply firm pressure onto the panels to ensure the suction cups press flatly onto the roof. 
<p align="center">
  <br><br>
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/LEDunder.JPG" width="300">
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/LEDsuction.JPG" width="300">
</p>
<p align="center">
<i> LED panels: attachment and positioning.</i>
</p>

**Heat Mat**  
1. Either:
    * Dig a thin trench in the soil where you want the heat mat to sit or place underneath the soil during planting.
1. Place the heat mat.  
<p align="center">
  <br><br>
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/HeatMat.JPG" width="500">
</p>
<p align="center">
<i> Heat mat: trench and positioning.</i>
</p>

**Soil Moisture Sensor**  
1. Place the soil moisture sensor box and probe within the greenhouse.
1. Feed the connection wires through the rear slits of the greenhouse.
1. Attach the sensor box between the greenhouse wall and planter using the suction cup. 
1. Insert the probe into the soil so it is completely surrounded by soil. 
<p align="center">
  <br><br>
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/SoilMoisture.jpg" height="400">
</p>
<p align="center">
<i> Soil moisture sensor box and probe: attachment and positioning.</i>
</p>

**Light Sensor & Environment sensor**  
1. Place the sensor box into the greenhouse. 
1. Feed the connection wires through the rear slits of the greenhouse.
1. Position such that the light sensor (exposed) faces towards sunlight without obstacles.
1. Use the suction cup to attach the the greenhouse wall. 
<p align="center">
  <br><br>
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/EnvironmentLight.jpg" height="400">
</p>
<p align="center">
<i> Environment and UV light sensor box: attachment and positioning.</i>
</p>

**Connecting The Components**
1. Ensure all cables and connections have been fed out of the greenhouse structure.
1. Use the Raspberry Pi header to plug in the component cables to the appropriate pins depending on the connector size. 
1. If using with a screen, mouse, keyboard or ethernet cable, attach these cables to the designated ports. 
<p align="center">
  <br><br>
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/CableHoles.jpg" height="400">
  <img src="https://github.com/Team12-UofG/SmartGreenhouse/blob/media/PiHeaderJPG.jpg" height="400">
</p>
<p align="center">
<i> Cable holes and connections to Raspberry Pi header.</i>
</p>



## Installation Instructions
### On your own Raspberry Pi
1. Download the binaries from the SmartGreenhouse GitHub release page [here](https://github.com/Team12-UofG/SmartGreenhouse/releases).
1. Compile the code using the g++ compiler and the relevant linker flags
 for example:
````g++ -o demo demo.cpp bme680.cpp -lwiringPi -lmysqlclient -lrt````

### On the Team12 Smart Greenhouse Raspberry Pi
The Smart Greenhouse automated system will automatically boot-up once the user has logged in to the Raspberry Pi.



## Accessing SmartGreenhouse Webpage
1. Search for and connect to the hidden WiFi network `rank510iot`, password is available on request.
2. Open webpage, http://192.168.1.186/index.html