Welcome to the greenhouse-lysimeter-network wiki!

This project was designed to collect environmental and plant data for the strawberry plants in the Bioscience Greenhouse. There are global variables and local variables. The local variables are collecting the data at each plant "node" and the global variables are collected to measure the environment in the entire greenhouse.

Here is information on all of the sensors selected for the Global Weather Station: [Global Weather Station - Sensor Research](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/Global-Weather-Station-%E2%80%90-Sensor-Research)

Here's a brief description of our system design:
![alt](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/global_pcb.png?raw=true)

The global weather station (central station) uses a Raspberry Pi as the main computer. The Raspberry Pi collects data from its interfaces. 
* The Raspberry Pi does not have analog pins, so an ADC was selected that uses the Pis SPI interface
* The Apogee Sensors communicate through Modbus (RS485) which is a type of UART so a RS485 transceiver was required
* The Global PCB also has a Nordic nRF52832 bluetooth low-energy chip which is used to collect data from all of the local plant nodes

There is already a lot of code written for Raspberry Pi and nrf52832 and info for these can be found here:
* [Programming Rpi](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/Programming-Rpi)
* [Programming nrf52832](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/Programming-nrf52832)

For the nrf52832 code, there are many applications in the repository from various testing. The important ones are:
* **sensor_client_network**: Meant to be flashed on the global PCB. Requests and collects data from the local nodes.
* sensor_server_lps28: Meant to be flashed on the local PCBs. Collects data from the local sensors (so far only the pressure sensor lps28) and sends it to the bluetooth server.
* sensor_drivers: Doesn't have the code for bluetooth but does have some drivers for the Leaf IR sensor (MLX90614) and has code to get readings from the analog pins. These need to be integrated with the sensor_server application

I recommend doing the Nordic DevAcademy Courses. Start with the Fundamentals course and then the Bluetooth one. [Nordic DevAcademy](https://academy.nordicsemi.com/courses/nrf-connect-sdk-fundamentals/lessons/lesson-1-nrf-connect-sdk-introduction/topic/exercise-1-1/)


This is a directory to the important stuff:



