# ADC

[Autodesk Instructables Tutorial: ADC MCP3008 (Raspberry Pi)](https://www.instructables.com/ADC-MCP3008-Raspberry-Pi/)

# 12V -> 5V Buck Converter

* The wrong chip for U3 was soldered on during assembly.
    * This chip was soldered on: [LM2576WU-TR](https://www.digikey.ca/en/products/detail/microchip-technology/LM2576WU-TR/1027692)
    * When it should be this: [LM2575-5.0WU-TR](https://www.digikey.ca/en/products/detail/microchip-technology/LM2575-5.0WU-TR/16679461?gclsrc=aw.ds&gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLlif6Wunp1rRkT-N4orNwqU9v&gclid=CjwKCAjwtrXFBhBiEiwAEKen18ryN84usJTpig6gMAYV2VW0eX5-A104v_CUqZBvZjU0y2qKm4DJDBoCinAQAvD_BwE)
* One requires resistors on the feedback pin to adjust the voltage to 5V, the other has a fixed voltage of 5V.
* If this PCB is ordered again, we simply need to choose the correct chip.
* As a work-around, I clipped the feedback pin on U3 and attached two resistors.
    * Should be R2=3kohm, R1=1kohm
    * I only had R2=3.3kohm, R1 = 1.2kohm. This brings the voltage to 4.7V

vout = 1.23(1+R2/R1)

* AT R2=3.9kohm, R1=1.2kohm, V=5.26V
* At R2=18kohm, R1=5.6kohm, V=5.2V

This buck converter can only supply 1A at 5V. A new chip needs to be selected in the second revision.

# Bluetooth Chip (nrf52832)

* Can be programmed and shows up as a device to be provisioned in the app.
* The probe plugs in upside down - with the square indicator on the bottom closest to the PROGRAMMING silkscreen.

* Can send data to Raspberry Pi


# Connecting the Raspberry Pi

* Raspberry Pi turns off when 3V3 is plugged in because of the discharged capacitors
    * I added a 46ohm resistor and it did not turn off 
* If the 5V and 3V3 rails are wired to the Pi before it's plugged in, it can boot properly


# RS485 Transceiver

Works with RS485 CAN HAT. Even when connected through GPIOs

When connected to the PCB through MODBUS connectors, does not work.SP3485EN-L

# Global PCB Edits for V2

### Wind Sensor

* Wind Sensor has three outputs ranging from 0-VCC (VCC=5V)
    * V1 only has one output going to the ADC
* ADC is being powered at 

### Capacitor C39

* Footprint is low density but should be mid density