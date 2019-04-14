
* **Assessment of the responsiveness of the application in the context of the task / environment.**

* **Overall latency permitted between physical event and output (control output or display of data).**

|                       | Light Sensor (ms)  | Environment Sensor (ms) | Soil Moisture Sensor (ms)  | All (ms) |
|:---------------------:|:------------------:|:-----------------------:| :------------------------: | :------: |
| Initialisation        | 3.27297            | 17.7219                 | 1.43609                    |          |
| Call to Reading       | 3.285              | 547.7                   | 0.897968                   | 0.57     |
| Call to Data Upload   |                    |                         |                            |          |

|                       | LED Panels (ms)    | Heat Mat (ms)           | Motor (ms)                 | All (ms) |
|:---------------------:|:------------------:|:-----------------------:| :------------------------: | :------: |
| Initialise Response   |                    |                         |                            |          |
| Automatic Response    |                    |                         |                            |          |

* **What is the sampling rate?**
The sensors are read every 500ms. This sampling speed will appear instant to the user.
The website is updated every 10 seconds so as not to flood the server with unnecessary values.
* **Buffering of data: how many samples?**

* **How does the buffering impact on the realtime performance and how much latency is introduced?**

* **Postprocessing of data and how that introduces latencies / processor load?**

* **How many channels?**

* **What bus protocol should be used (I2C, SPI, ...) and why?**

* **Low level implementation: kernel or userspace and why?**

* **Data flow from hardware to GUI to output with data formats, latencies, processing and conversions.**

* **How many threads are needed and/or how can the load be distributed to allow a responsive application?**

* **How to implement the GUI? Permitted refresh rate and latency resulted from it.**

* **Measurement of success of the application in the context of the problem given and evaluation of it.**

