## Software Design

**Time allocation to hardware, software and debugging**  
Once the hardware had been selected and was in development, work began on the website to give user control and system updates on the status of the SmartGreenhouse. Once the hardware was developed drivers for the three sensors were written and sourced so that the main code could be developed. Issues in the main code were tracked on GitHub and tests were developed for each of the sensors and for the response system to ensure that the hardware functioned correctly. Individual branches were made for each sensor, which was merged into the master branch once testing of the sensors was complete. A branch was then made to test all three of the sensors together, before being merged into the master branch. Finally, after uploading the website files, which were developed in tandem to the sensors, the entire system was tested and finally merged into the master branch.  
_View our Gantt Chart [here.](https://github.com/Team12-UofG/SmartGreenhouse/wiki/Team-of-Developers "here.")_


**Version control**  
Git and GitHub have been used as the version control software for this project. Git has allowed the team to work on their own branches to produce new features for the Smart Greenhouse, which are only merged into the master branch following extensive testing. GitHub has enabled the team to share code and make use of tools such as the issue tracker, milestones and enabled us to share our work with the wider community. Milestones were created so that the team could see how developments in software would produce the final system that we had aimed to complete. Once the final system had been produced, a release was made to package and provide our software to user's. This release signifies the starting point in the SmartGreenhouse system. 

**Software structure and reliability**  
The drivers for the soil moisture sensor and UV sensor are object-orientated. However, due to the complexity of the environment sensor and time limitations it was not possible to produce an object-orientated driver for this sensor. Unit tests were developed for each of the three sensors checking the I2C connection, initialisation, and the data returned. If the sensors are giving sensible readings (based on the conditions in the lab), then the tests are passed successfully. Additional tests were developed to print the readings from the sensors so that the user could check manually that the values were acceptable. A further test was written to turn all of the outputs in the response system on and off in turn to check that response system is functioning properly.

Updates of the sensor readings to the web server are event-drive, that is the updates only occur every ten seconds whilst the sensors themselves are read far more frequently, every 500ms.

**Low level implementation**  
The system runs in the user space as the processes do not require large amounts of memory or access to the kernel.
