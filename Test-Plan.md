# Block Diagram


# Global Test Checklist

![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/global_pcb.png)

* Test Sensors individually with breadboard
    * Modbus - Net Radiometer
    * Modbus - PAR Sensor x2
    * Analog Wind Sensor
    * Analog PAR Sensor x2
    * Fan
    * SCD41 CO2 & Humidity Sensor
    * LPS28 Pressure & Temperature Sensor
* PCB - Power
    * Plug in power port and LED should turn ON
    * Probe test points
        * Verify 5V and 12V DC values are within tolerance
    * Plug in Raspberry Pi 5
        * Verify that Rpi5 turns ON
        * Probe 3V3 Testpoint
* PCB - MCU & Antenna
    * Program chip through Debug IN Connector
    * Provision the node to the mesh network, configure and subscribe to sensors group
* PCB - Modbus
    * Connect Modbus Sensor
    * Verify that data transfer works the same as the RS485 hat
* PCB - Analog
    * Test MCP3008 ADC 
    * Connect PAR Sensor, read data from channel0
    * Connect Wind Sensor, read data from channel2
* PCB - I2C
    * Connect SCD41 or LPS28 sensor
    * Read data from device



