# 0. Project Objectives:

1. Design and build the central meteorological station to collect “global” parameters and communicate with peripheral “local” multiple units. 
- This system is the central brain with Rasp Pi. 
- Powered by normal plug-in, able to be energy demanding.
- It will connect the
    - Net radiometer: https://www.apogeeinstruments.com/net-radiometer/
    - Anemometer (wind): Ultrasonic is ideal (need to research one)
    - Spectroradiometer: https://www.stellarnet.us/software/spectrometer-python-application-driver/
    - CO2 sensor (maybe upgrade from our last one)
    - Temperature + humidity + atmospheric pressure under a radiation shield. 
    - Many weather instruments require and SDI-12 connection. However, raspberry Pi does not interface with this type (from what I understand). 
- Find a way to connect multiple SDI-12 ports. OR MODBUS???
    - Here is a USB adapter I found: https://liudresllc.com/gadget/sdi-12-usb-adapter/#buy

2. Design and build the peripheral lysimeter units to collect “local” variables and ensure it communicates with the central meteorological station. 
- This system needs an independent wireless PCB to connect its sensors and communicate with the central Rasp Pi.
- It needs solar panels and a rechargeable battery, energy conservation is crucial.
- The solar panel/ battery should be rigged way above the canopy on the support beams above, and a wire connecting down to each unit. It could be a 
  central charging station for 5 units or individual panels/ battery per unit.
- Adjust the sensors
    - Redesign container (replace PCB housing with new PCB space)
    - Load point sensor, confirm the one we have or test the new proposed system.
    - No CO2 sensor needed (moved to central weather station)
    - An extendable infrared sensor placed ~10-30cm above the canopy, looking down, depends on FOV.
    - Air temperature + humidity inside the canopy
    - Root zone temperature (remove soil moisture capacitor)
    - Light sensor at canopy height: these are quite expensive for a uniform 400-700nm response. 
- Valve, replace, trap door type? Servo motor?
- PH and EC sensor if feasible 


### Wireless task
- The communication system Genoptic has proposed is: https://www.digikey.ca/en/product-highlight/n/nordic-semi/nordic-ble-mesh
    - We will need to discuss this.

# 2. Local Variable Collection
#### Solar panels and rechargeable battery
-Options: Integrated solar and battery per unit (preferred) or mounted panels above the canopy 

# 3. Resources
[Wireless Sensor Network for Agriculture and Smart Greenhouse](https://www.instructables.com/Wireless-Sensor-Network-for-Agriculture-and-Smart-/)

# 4. Notes

## Using Nordic nRF52832 for Bluetooth Mesh Network

To use system both indoors and outdoors, LoRa "Long Range" is the best option. Need to find module that's legal in Canada/North America.

Raspberry Pi 5 will be master controller.

Need to find microcontroller to be slave controller.

Modules that GenOptic said they're using:

[Nordic Semiconductors Bluetooth Low-Power Modules](https://www.digikey.ca/en/product-highlight/n/nordic-semi/nordic-ble-mesh)

[Nordic Semiconductors Github](https://github.com/NordicSemiconductor)

Nordic nRF52832 should be capable enough for the local modules.

[Nordic nRF52832](https://docs.nordicsemi.com/category/nRF52832-category)

This chip has a development board that is currently available on Digikey. There is a lot of documentation for getting started in the link above.

SDK: Software Development Kit

PDK: Process Design Kit: a set of files used within the semiconductor industry to model a fabrication process for the design tools used to design an integrated circuit.

[Tutorial:  Developing Bluetooth mesh products: Introduction](https://www.youtube.com/watch?v=Jt2ui22fBjM&t=947s&ab_channel=NordicSemiconductor)

[Using Raspberry Pi 3 On-Board Bluetooth for Communication](https://www.electronicwings.com/raspberry-pi/using-raspberry-pi-3-on-board-bluetooth-for-communication)

[nRF52832-Beacon-Mesh Matteo's Github](https://github.com/MatteoOrlandini/nRF52832-Beacon-Mesh/tree/master)

# Global High-Level Design

![High-Level Global Block Diagram](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/global.png)



