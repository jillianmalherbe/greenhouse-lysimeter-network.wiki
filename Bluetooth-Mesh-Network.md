## Nordic nRF52832 for Bluetooth Mesh Network

* To use system both indoors and outdoors, LoRa "Long Range" is the best option. Bluetooth can be used for network
    * Need to find microcontroller to be slave controller.
* Chips that GenOptic said they're using:
    * [Nordic Semiconductors Bluetooth Low-Power Modules](https://www.digikey.ca/en/product-highlight/n/nordic-semi/nordic-ble-mesh)
    * [Nordic Semiconductors Github](https://github.com/NordicSemiconductor)
* Nordic nRF52832 should be capable enough for the local modules.
    * [Nordic nRF52832](https://docs.nordicsemi.com/category/nRF52832-category)
    * This chip has a development board that is currently available on Digikey. There is a lot of documentation for getting started in the link above.

**SDK:** Software Development Kit

**PDK:** Process Design Kit: a set of files used within the semiconductor industry to model a fabrication process for the design tools used to design an integrated circuit.

## BLE Networks
**BLE:** Bluetooth Low Energy

[How to Craft a Raspberry Pi 5 BLE Central Device](https://www.designnews.com/electronics/how-to-craft-a-raspberry-pi-5-ble-central-device)

[Bluetooth Interface on Raspberry Pi](https://www.sunfounder.com/blogs/news/mastering-raspberry-pi-bluetooth-a-comprehensive-guide-to-setup-use-cases-and-troubleshooting?srsltid=AfmBOop9wqDl3eFwYpcm9O8ATDB2_JBee90ZtnbbnGRW6NWxTxTcRTxC)

### Resources
* [Tutorial:  Developing Bluetooth mesh products: Introduction](https://www.youtube.com/watch?v=Jt2ui22fBjM&t=947s&ab_channel=NordicSemiconductor)
* [Using Raspberry Pi 3 On-Board Bluetooth for Communication](https://www.electronicwings.com/raspberry-pi/using-raspberry-pi-3-on-board-bluetooth-for-communication)
* [nRF52832-Beacon-Mesh Matteo's Github](https://github.com/MatteoOrlandini/nRF52832-Beacon-Mesh/tree/master)
* [nRF52-DK GetStarted](https://www.nordicsemi.com/Products/Development-hardware/nRF52-DK/GetStarted)
* [Nordic DevAcademy](https://academy.nordicsemi.com/courses/nrf-connect-sdk-fundamentals/lessons/lesson-1-nrf-connect-sdk-introduction/topic/exercise-1-1/)

### Keywords

* **DFU**: Device Firmware Updates
* **ATT:** Attribute Protocal
* **GATT:** Generic Attribute Profile

# Bluetooth Mesh Network Configuration
![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/bluetooth_mesh_configuration.png)

[Bluetooth Mesh Overview](https://docs.nordicsemi.com/bundle/ncs-latest/page/nrf/protocols/bt/bt_mesh/overview/index.html)

* **sensor_client**: collecting all the sensor data from nodes
* **sensor_server**: collecting data from sensors and sending it to mesh (server_client)
* Raspberryi Pi 5 does not possess a Bluetooth mesh stack so a proxy node is needed
* **Proxy node:** allows legacy Bluetooth LE devices to participate in the mesh network by establishing a GATT connection to a mesh device that has the proxy feature enabled (Proxy node)



