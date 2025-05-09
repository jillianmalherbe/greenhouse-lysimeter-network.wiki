# High-Level Block Diagram
![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/global.png)

## SDI-12 VS MODBUS
| Feature                        | SDI-12                                       | Modbus                                  |
|-------------------------------|----------------------------------------------|-----------------------------------------|
| **Type**                      | Serial, ASCII-based                          | Serial (RTU/ASCII) & TCP/IP             |
| **Speed**                     | Very low (~1200 baud)                        | Higher (typically 9600–115200 baud)     |
| **Power Consumption**         | Very low (ideal for battery-powered sensors) | Moderate                                |
| **Wiring Complexity**         | Simple 3-wire (Data, Power, Ground)          | Varies (RS-485 requires more setup)     |
| **Network Topology**         | One master, multiple sensors (up to 10+)     | Multi-master (depending on version)     |
| **Message Structure**         | Simple, fixed-length commands                | Flexible, more complex structure        |
| **Data Format**               | ASCII only                                   | Binary (RTU) or ASCII (less common)     |
| **Sensor Support**            | Designed for environmental sensors           | Broad industrial device support         |
| **Error Checking**            | Limited (checksum)                           | CRC/Checksum                            |
| **Scalability**               | Limited                                      | Highly scalable                         |
| **Ease of Integration**       | Easy for low-power environmental systems     | Broad support in industrial systems     |
| **Real-Time Capability**      | Poor (due to slow speed)                     | Good (faster polling)                   |
| **Standards & Documentation** | Open, less extensive                         | Well-documented, widely supported       |

**Main differences:**
* SDI-12 for low-power, battery-operated environmental sensors, like in remote weather stations or agricultural monitoring. Probably simpler, can be used out of the box.
* Modbus for higher speed, more robust error handling, or you're working in industrial environments with PLCs and SCADA systems. More complex because it requires managing registers.

**PLCs:** Programmable Logic Controller
* Industrial computer for automation of electromechanical processes

**SCADA:** Supervisory Control and Data Acquisition
* System for monitoring and controlling industrial processes remotely

## UART: RS485 VS RS232
* **RS-232** is a full-duplex, point-to-point interface used for shorter distances and lower data rates
* **RS-485** is a half-duplex, multi-point interface that supports longer distances and higher data rates

RS-485 seems to be better, so that's what we'll go with.

Two options:

1- Use the USB ports on the Raspberri Pi 5 and use adapters to convert to RS232 or RS485

2- Route the UART devices to the Global PCB and use a MAX232 chip to convert to RS232

### Option 1: Modbus -> USB Adapter

* https://liudresllc.com/gadget/sdi-12-usb-adapter/#buy
* Uses python code to get data from SDI-12 sensors through USB

### Option 2: Raspberry Pi UART -> RS485 Converter Circuit for PCB

* [Serial Port setup in Raspberry Pi OS Bookworm](https://www.abelectronics.co.uk/kb/article/1035/serial-port-setup-in-raspberry-pi-os)
* [RS485 Module Board](https://pinout.xyz/pinout/rs485_pi)
* [pySerial Documentation](https://pyserial.readthedocs.io/en/latest/)'

Raspberry Pi 5 has two UART controllers: 
* mini UART
    * mapped to TXD (GPIO 14) and RXD (GPIO 15)
    * accessed using the /dev/ttySO device in Linux
    * linked to the VPU (Vision Processing Unit) core frequency
        * typically programmed to be dynamic, must be fixed for UART
        * can limit the speed of the RPi, increase power consumption and heat generated, depending on the speed at which the core frequency is set
    * smaller FIFO buffer
        * problems at higher baud rates, making more likely to lose characters
    * **Not used on the Raspberry Pi 5**
* PL011 UART
    * used for Bluetooth/Wireless module
    * not linked to VPU core frequency
    * If you need to use the Bluetooth module on the Rasperry Pi, use the mini UART controller
    * **Bluetooth module on Raspberry Pi 5 has it's own separate interface**

Either module can be mapped to the GPIO port

**Modbus RTU:** uses a serial link (like RS-232 or RS-485) for communication
**Modbus TCP/IP:** uses a network (like Ethernet)

* **PyModbus:** library provides a wide range of features and supports various Modbus variants
    * [PyModbus - A Python Modbus Stack](https://pymodbus.readthedocs.io/en/latest/)
    * This is example code to run modbus RTU using python with minimalmodbus or pymodbus libraries:
        * [MODBUS RTU [RS-485]](https://github.com/ahanjaya/Modbus-RTU/tree/main)

* **MinimalModbus:** a lighter and simpler library that focuses on basic functionality
    * [MinimalModbus](https://minimalmodbus.readthedocs.io/en/stable/readme.html)

## Plan

* 1- Buy this RS485 Raspberry Pi Module: https://www.pishop.ca/product/rs485-can-hat-for-raspberry-pi/?gQT=2
* 2- Use this wiki to test: https://www.waveshare.com/wiki/RS485_CAN_HAT
    * Buy this cable to test: [M8 4POS IP68 Cable](https://www.digikey.ca/en/products/detail/phoenix-contact/1095872/10477332?gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLlhT_-7gHSzMohgJATbL9VbXN&gclid=CjwKCAjwz_bABhAGEiwAm-P8YYuOdPHIC0sq77Ej6hOtsOzr7fIb1NowJpb42zNqadA53cXzzKd7nRoCrfcQAvD_BwE&gclsrc=aw.ds)
* 3- Use their circuit in the weather-station-pcb schematic to create RS485 bus


# Power

![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/power.png)




