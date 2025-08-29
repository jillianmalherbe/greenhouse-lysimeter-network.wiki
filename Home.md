Welcome to the greenhouse-lysimeter-network wiki! 🎉 😸 

Here's a little directory for the wiki and some brief notes. Good luck with the project!

# Sensors

This project was designed to collect environmental and plant data for the strawberry plants in the Bioscience Greenhouse. There are global variables and local variables. The local variables are collecting the data at each plant "node" and the global variables are collected to measure the environment in the entire greenhouse.

Here is information on all of the sensors selected for the Global Weather Station: [Global Weather Station - Sensor Research](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/Global-Weather-Station-%E2%80%90-Sensor-Research)

# High Level Design

[High Level Design](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/High%E2%80%90Level-Design)
Here's a brief description of our system design:

![alt](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/global_pcb.png?raw=true)

The global weather station (central station) uses a Raspberry Pi as the main computer. The Raspberry Pi collects data from its interfaces. 
* The Raspberry Pi does not have analog pins, so an ADC was selected that uses the Pis SPI interface
* The Apogee Sensors communicate through Modbus (RS485) which is a type of UART so a RS485 transceiver was required
* The Global PCB also has a Nordic nRF52832 bluetooth low-energy chip which is used to collect data from all of the local plant nodes. The local PCBs are equipped with the same microcontroller chip (nrf52832).

There is already a lot of code written for Raspberry Pi and nrf52832 and info for these can be found here:
* [Programming Rpi](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/Programming-Rpi)
* [Programming nrf52832](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/Programming-nrf52832)


## Nordic Bluetooth Chip (nrf52832)

For the nrf52832 code, there are many applications in the repository from various testing. The important ones are:
* **sensor_client_network**: Meant to be flashed on the global PCB. Requests and collects data from the local nodes.
* **sensor_server_lps28**: Meant to be flashed on the local PCBs. Collects data from the local sensors (so far only the pressure sensor lps28) and sends it to the bluetooth server.
* **sensor_drivers**: Doesn't have the code for bluetooth but does have some drivers for the Leaf IR sensor (MLX90614) and has code to get readings from the analog pins. These need to be integrated with the sensor_server application

I recommend doing the Nordic DevAcademy Courses. Start with the Fundamentals course and then the Bluetooth one. [Nordic DevAcademy](https://academy.nordicsemi.com/courses/nrf-connect-sdk-fundamentals/lessons/lesson-1-nrf-connect-sdk-introduction/topic/exercise-1-1/)

# PCBs

Two PCBs were designed and copies of these can be found in this repository along with the Capstone PCB [lysimeter-pcb](https://github.com/jillianmalherbe/lysimeter-pcb). Typically these projects are shared in the Alitum Cloud and not updated on github. 

Notes and documentation for both PCBs (Global PCB and Local PCB) and be found here: [PCB Design](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/PCB-Design)

A test plan was written and executed for the first version of the Global PCB: [Global Weather Station User Manual](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/Global-Weather-Station-User-Manual)

The main things that need to be corrected for the second revision are:
* Buck Converter:
    * The chip selected for U3 was supposed to be the fixed 5V output ones. Even then, it can only supply up to 1A which might not be enough for the Raspberry Pi.
    * Perhaps a 5V 5W converter should be used
* Raspberry Pi 5 shuts off when ribbon cable is plugged into PCB.
    * I checked, there's no shorts but I think the capacitors on the 3V3 are discharging upon connection. When I put a resistor in between and connect the Rpi to the PCB, it's fine and does not turn off. More investigation needed
* The only thing that does not work yet is the RS485 transceiver. I can get data from the Apogee devices using the RS486 CAN Hat but not using the circuit on the PCB which is supposed to be the same. More investigation needed. Notes about that in [High Level Design](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/High%E2%80%90Level-Design)
* The footprint for the capacitor C39 needs to be changed to a normal 1206 package instead of the low-density one

Additional more specific test notes can be found here: [PCB Testing](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/PCB-Testing)

Resources on PCB/Connector Assembly can be found here: [PCB-Assembly](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/wiki/PCB-Assembly)

![alt](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/pcb_test.jpg?raw=true)

This was written by Jillian Malherbe 

Feel free to contact me at jillmalherbe4@gmail.com if you have any questions.



