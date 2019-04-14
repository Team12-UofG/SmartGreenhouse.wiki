
* **Assessment of the responsiveness of the application in the context of the task / environment.**

* **Overall latency permitted between physical event and output (control output or display of data).**

|                       | Light Sensor (ms)  | Environment Sensor (ms) | Soil Moisture Sensor (ms)  | All (ms) |
|:---------------------:|:------------------:|:-----------------------:| :------------------------: | :------: |
| Initialisation        | 3.27297            | 17.7219                 | 1.43609                    |  N/A       |
| Call to Reading       | 3.285              | 547.7                   | 0.897968                   | 0.57     |
| Call to Data Upload   |     N/A            |      N/A                |       N/A                  | 7.6        |
 
|                       | LED Panels (ms)    | Heat Mat (ms)           | Motor (ms)                 | All (ms) |
|:---------------------:|:------------------:|:-----------------------:| :------------------------: | :------: |
| Initialisation        |                    |                         |                            |          |
| Automatic Response    |                    |                         |                            |          |

* **What is the sampling rate?**
The sensors are read every 500ms. This sampling speed will appear instant to the user.
The website is updated every 10 seconds so as not to flood the server with unnecessary values.

* **Buffering of data: how many samples?**
The sensor data is sent to the web server in a buffer of size 1 kilobyte.

* **How does the buffering impact on the realtime performance and how much latency is introduced?**
Sending the data to the web server takes 7.6ms thus, the buffering adds 7.6ms of latency every 10 seconds. For the use-case of the Smart Greenhouse this is not significant, and the impact of this additional latency could be reduced by decreasing the rate at which data is sent to the web server.

* **Post-processing of data and how that introduces latencies / processor load?**
The BME680 sensor performs a small amount of post-processing to convert the 'raw' readings into actual values (such as temperature, humidity and air quality). Compared to the other sensors, this introduces a significant increase in the latency. However, as these calculations are relatively straightforward it has a negligible impact on the processor load. The VEML6075 data also requires a small calculation to be performed to convert the UVA and UVB readings into the UV Index. As this is a simple calculation, there is very little additional latency introduced.

* **What bus protocol should be used (I2C, SPI, ...) and why?**
I2C has been used to communicate with the sensors because this is a simple method of interfacing devices and large amounts of data can be transmitted at high speeds.

* **How can the load be distributed to allow a responsive application?**
Updating the web server with the sensor readings was found to produce the most significant latency and so the updates to the server are driven by timing events using a CppTimer wrapper ([link](https://github.com/berndporr/cppTimer)). This means that the updates to the server are triggered at specific timing intervals without blocking the sensor readings.