# Resources

* [Documentation for nRF52832](https://docs.nordicsemi.com/category/nRF52832-category)
* [nRF52 DK Hardware](https://docs.nordicsemi.com/bundle/ug_nrf52832_dk/page/UG/dk/intro.html)
* [nrf52832 Product Specification](https://docs.nordicsemi.com/bundle/ps_nrf52832/page/nrf52832_ps.html)
* [Altium Student Course](https://education.altium.com/)
* [Getting Started With nRF52 MCU in a PCB](https://resources.altium.com/p/getting-started-nrf52-mcu-pcb)
* [nRF52 DK Downloads](https://www.nordicsemi.com/Products/Development-hardware/nRF52-DK/Download#infotabs)

# Keyword

* **PDK**: Project Development Kit
* **DFM**: Design For Manufacturing
* **SMD**: Surface Mount Device
* **SMT**: Surface Mount Technology
* **EMI**: Electromagnetic Interference
* **EMC**: Electromagnetic Compatibility
* **hi-pot test**: High Potential Test (opposite of continuity check)

### Research

* **JTAG**: Joint Test Action Group
    * JTAG is a protocol and hardware interface standard used for testing, programming, and debugging microcontrollers and FPGAs.
    * It defines a standard pinout and communication method (TDI, TDO, TMS, TCK)
* **J-Link**:
    * J-Link is a family of hardware debug probes made by SEGGER.
    * A J-Link probe implements JTAG (and SWD) to connect to a target microcontroller.
* J-Link is the tool, JTAG is the method

## MCU

nrf52832 vs nrf52840
| Feature                  | nRF52832                          | nRF52840                                 |
|--------------------------|-----------------------------------|------------------------------------------|
| **Native USB**           | ❌ No USB PHY/controller          | ✅ Full-speed USB 2.0 PHY & controller   |
| **Flash / RAM**          | 512 KB / 64 KB                    | 1 MB / 256 KB                            |
| **BLE PHY**              | 1 Mbps + Coded PHY (S8/S2)        | 1 Mbps + Coded PHY + 2 Mbps LE 2M        |
| **Crypto accel.**        | AES-128 only                      | AES-128, SHA-256, ECC, RNG               |
| **Max GPIO**             | ~32                               | ~48                                      |
| **External QSPI support**| ❌ No                             | ✅ Yes                                   |
| **Package & BOM cost**   | Lower cost, smaller footprint     | Higher cost, larger package              |
| **Power consumption**    | Slightly lower                    | Slightly higher (but same order of mA)   |

Main difference is that nRF52832:
* does not have a USB interface
* has less flash and ram
* has less available GPIOs

I think this is ok and the nrf52832 is a good choice for MCU.

# Global Weather Station PCB

## Block Diagram 
![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/global_pcb.png)

For information about Raspberry Pi UART, Chatgpt "RS485 with Raspberry Pi" under "Greenhouse"
* Raspberry Pi 5 has up to five UARTs
* To parse nrf52832 output and do RS485 communication with Modbus devices, simply use one UART for each purpose
* UART0 is enabled by default but the others can be enabled manually

### Questions
* Other than the Spectrometer, all other sensors are powered through the PCB?

## RS485 Interface
Rpi5 does not support RS485, need a transceiver to do Modbus protocal.

* [RS485 CAN HAT for Raspberry Pi](https://www.pishop.ca/product/rs485-can-hat-for-raspberry-pi/?gQT=2)
* [RS485_CAN_HAT_Schematic](https://files.waveshare.com/upload/1/1d/RS485_CAN_HAT_Schematic.pdf)
* [Texas Instruments: The RS-485 Design Guide](https://www.ti.com/lit/an/slla272d/slla272d.pdf)

### DB-9 Wiring
| DB-9 Pin | Signal         | Connect To                         | Notes                                      |
|:--------:|:---------------|:-----------------------------------|:-------------------------------------------|
| 1        | FG (Frame GND) | Cable shield / chassis ground      | Optional; tie to connector shell if used   |
| 2        | B (Data –)     | SP3485 “B” (– differential line)   | RS-485 negative line                       |
| 3        | A (Data +)     | SP3485 “A” (+ differential line)   | RS-485 positive line                       |
| 4        | 12 V           | 12 V Net                           |                                  |
| 5        | GND            | Common 0 V (Pi GND & 12 V GND)      | Shared reference for RS-485 and power      |
| 6        | NC             | —                                  | No connection                              |
| 7        | NC             | —                                  | No connection                              |
| 8        | NC             | —                                  | No connection                              |
| 9        | NC             | —                                  | No connection                              |

The last node on the RS485 bus needs to be terminated with a matching 120 ohm resistor (same that is found at the transceiver) between A and B lines.

### Modbus Connectors

There's a few options for RS485 connectors. The Modbus devices have M8 6 pin female connectors.
* 1- DB-9 Connectors
    * [CONN D-SUB RCPT 9POS VERT SOLDER](https://www.digikey.ca/en/products/detail/w-rth-elektronik/61800925123/10484678?gad_source=1&gad_campaignid=21020832419&gbraid=0AAAAADrbLljy49cuV6h4CL9QtVP6RpmV-&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpJAuUtLPv9Gjpf9CZ55K9PfucMFtgJB2mtnOgN2rycXgdlEqyoJFFMaAn3JEALw_wcB&gclsrc=aw.ds)
    * Kinda bulky
* 2 - M8 6-pin PCB Connector
    * [M8 PANEL 90 PCB CONN](https://www.digikey.ca/en/products/detail/amphenol-ltw/M8AS-06PMMR-SF8001/7618863?gad_source=1&gad_campaignid=21020832419&gbraid=0AAAAADrbLljy49cuV6h4CL9QtVP6RpmV-&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpK9RZq59ICJso1vrtBmRLWWMYUVPrBpqx26CNkhfd-mvSiWcbAl_LwaApQxEALw_wcB&gclsrc=aw.ds)
    * Expensive (~$14/connector)
* 3 - RJ45 Connector
    * [CONN MOD JACK 8P8C R/A UNSHLD](https://www.digikey.ca/en/products/detail/te-connectivity-amp-connectors/1-1734264-1/5263528?gad_source=1&gad_campaignid=21020832419&gbraid=0AAAAADrbLljy49cuV6h4CL9QtVP6RpmV-&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpKvNzH_46wKSQsqHtl4mSjUselHyLX15XrkXZ8eHwjAZLeJSl2HeWwaAjE9EALw_wcB&gclsrc=aw.ds)
    * Typically used for ethernet - might be confusing
* 4 - Board Terminal Block
    * [5.08 MM TERMINAL BLOCK, HORIZONT](https://www.digikey.ca/en/products/detail/w-rth-elektronik/691213510002/11477374?gad_source=1&gad_campaignid=21020832419&gbraid=0AAAAADrbLljy49cuV6h4CL9QtVP6RpmV-&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpJAyEPwXxi3hpTD9STZXcB0sQkfS0W9qwoGwZGZfQvzl-PGxw4GUxAaAg8REALw_wcB&gclsrc=aw.ds)
    * Easy to connect to

To reduce confusion, choosing female DB-9 connector for the PCB and a male DB-9 connector for the Modbus cable.
* PCB Connector: [9 Position D-Sub Receptacle, Female Sockets Connector](https://www.digikey.ca/en/products/detail/w-rth-elektronik/618009211821/10484665?gad_source=1&gad_campaignid=20222764947&gbraid=0AAAAADrbLlhQiBGrM0Oi8I7aa3x6PM9pm&gclid=CjwKCAjw9uPCBhATEiwABHN9KyKUczhm7HBmz8laILcBdXhxxEIDUt1P9nNGGJTg37b1fYEdnngCIBoC8g8QAvD_BwE&gclsrc=aw.ds)
* Cable Terminal: [CONN D-SUB PLUG 9POS SOLDER CUP](https://www.digikey.ca/en/products/detail/amphenol-conec/301A10019X/3534020?gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLljFIrqHvsGfBDZNNFWHv-0xS&gclid=CjwKCAjw9uPCBhATEiwABHN9K_ngqj_RWh_VU1MdIGMc0n8OGzXmYd9mZn2MnVPqrykc37W-68LUIxoCVAEQAvD_BwE&gclsrc=aw.ds)

## I2C Sensor Connectors

Use the same connectors that were included on the capstone PCBs
* [JST Connector Header 5 pin](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/B5B-XH-A/1530483)
* [JST Connector Receptacle 5-pin](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/XHP-5/1125486)
* [Crimps 22-28 AWG](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/SXH-001T-P0-6/527370)

5 pins in case an interrupt pin is needed. I don't think we'll be using the 5th pin for our current sensors, should this be included in our design? 5 pins is also good to differentiate between analog and I2C connectors.

Could also use smaller 4-pin connectors for the I2C sensors on the global station. 
* [Connector Header Through Hole 4 position 0.059" (1.50mm)](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/B4B-ZR/926566?gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLljFIrqHvsGfBDZNNFWHv-0xS&gclid=CjwKCAjw9uPCBhATEiwABHN9KyPhADwitKndFXfdltU2LhYaYyZW3FIcR18rb3trwkDvCRskMmW13hoCONkQAvD_BwE&gclsrc=aw.ds)

![](https://mm.digikey.com/Volume0/opasdata/d220001/derivates/1/003/274/842/B4B-ZR_sml.jpg)

## Analog Sensor Connectors
Use the same connectors as the I2C connectors but only 3 pins required.

* The PAR Sensors need 7-24V
* Wind Sensor needs 4-5V
* Need two different connectors so that the wind sensor doesn't fry.

[CONN HEADER VERT 3POS 2.5MM](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/B3B-XH-A/1651046?gad_source=1&gad_campaignid=21020832419&gbraid=0AAAAADrbLljy49cuV6h4CL9QtVP6RpmV-&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpL5fgE2t2ItxoRrN9l49vGWTeUIoXVBxjaKQy8gu5pXUOW-49fT0zUaAthoEALw_wcB&gclsrc=aw.ds)

New idea: The wind sensors operate at 5V and the analog PAR sensors at 12V. What if we choose a 4-pin JST connector, add the 5V and 12V net to each connector. On the receptacles, only populate the pin with the voltage that is needed - no chance of frying 5V sensors unless receptacle crimping is incorrectly done.

[CONN HEADER VERT 4POS 2.5MM](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/B4B-XH-A/1651047?gad_source=1&gad_campaignid=20222764947&gbraid=0AAAAADrbLlhQiBGrM0Oi8I7aa3x6PM9pm&gclid=CjwKCAjw9uPCBhATEiwABHN9K8NGeJjnKbMh9qyBBy3oPIAehOP8ecy8mpDwsm_a8zUPFgbCLC5UBRoCueUQAvD_BwE&gclsrc=aw.ds)
[CONN RCPT HSG 4POS 2.50MM](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/XHP-4/683353?_gl=1*1md5gky*_up*MQ..*_gs*MQ..&gclid=CjwKCAjw9uPCBhATEiwABHN9K8NGeJjnKbMh9qyBBy3oPIAehOP8ecy8mpDwsm_a8zUPFgbCLC5UBRoCueUQAvD_BwE&gclsrc=aw.ds&gbraid=0AAAAADrbLlhQiBGrM0Oi8I7aa3x6PM9pm)

![](https://mm.digikey.com/Volume0/opasdata/d220001/derivates/1/003/327/990/B4B-XH-A%28LF%29%28SN%29_sml.jpg)

## Fan Connector
Also use JST XH line but only 2 pins.

[CONN HEADER VERT 2POS 2.5MM](https://www.digikey.ca/en/products/detail/jst-sales-america-inc/B2B-XH-A/1651045?gad_source=1&gad_campaignid=21020832419&gbraid=0AAAAADrbLljy49cuV6h4CL9QtVP6RpmV-&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpIKR6fK1hCKjFNEiBkLsd7VRJDlVq_TrG1aAW3KtXEte6lw6kQ3reIaArafEALw_wcB&gclsrc=aw.ds)

## ADC
The Raspberry Pi 5 does not have analog input pins, therefore, an ADC IC is required on the PCB for the analog output sensor like the wind sensor and Analog PAR sensors.

Two options:
* 1 - MCP3008 (SPI, 8 channels, 10-bit)
    * [IC ADC 10BIT SAR 16SOIC](https://www.digikey.ca/en/products/detail/microchip-technology/MCP3008T-I-SL/5148847?gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLlgGey05aOZDfVQuk6vbi9vuU&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpKfGGUHW9WcQjnBd1YTjIiicANHeWJ73j04Ab1kl64bYpd_7utAJLEaAr9zEALw_wcB&gclsrc=aw.ds)
* 2 - ADS1x15 series (I2C, 4 channels, 12-16 bit
    * [IC ADC 12BIT SIGMA-DELTA 10VSSOP](https://www.digikey.ca/en/products/detail/texas-instruments/ADS1015IDGSR/5222640?gad_source=1&gad_campaignid=17336435742&gbraid=0AAAAADrbLlh-WxxoTiO2bbDTneaRsmdDI&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpIdG3_NzNJPI4C6GBigTKyaunu05eejamYIfuf68KXE9eWROAWeYPUaAileEALw_wcB&gclsrc=aw.ds)

It might be nice to have more than 4 channels for future sensor additions. We already have three inputs.

### Converting analog current output to voltage for the ADC

Analog PAR sensor output specifications:
* Imin = 4mA
* Imax = 20mA
* Vmax = ImaxR <= Vref

If Vref = 5V:

R = 5V/20mA = 250 ohms
 
If shunt resistor voltage is very small (<100 mV), use op-amp to amplify the shunt voltage. I don't think this is required for this configuration.

### Circuit Protection for SPI bus
It's good practice to put small series resistors (22-47 ohms) close to Pi's header pins for:
* 1 - Signal integrity at higher SPI clock rates (≥ 10 MHz): the resistor tames fast edges to reduce ringing/overshoot.
* 2 - Protection: it limits fault currents if you accidentally connect the bus to another voltage domain or short the pin.

For added protection:
* No pull-ups needed.
* Series resistors: 33 Ω on SCLK and MOSI.
* MISO & CE0: leave direct unless you see ringing or bus-float issues; then add 33 Ω and/or a 10 kΩ pull-up on MISO.


## Buck Converter

* [IC REG BUCK 5V 2A 8SOIC](https://www.digikey.ca/en/products/detail/texas-instruments/TPS5405DR/3478039?gad_source=1&gad_campaignid=17336435742&gbraid=0AAAAADrbLlh-WxxoTiO2bbDTneaRsmdDI&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpL1kkLzDYn_Gqqrzdj8DuxVu2HRIS2-seahnjewZi_Q5glBLw2AAl4aAuM3EALw_wcB&gclsrc=aw.ds)
* Voltage - Input (Min): 6.5V
* Voltage - Input (Max): 28V
* Voltage - Output (Min/Fixed): 5V
* Current - Output: 2A

The datasheet was referenced to choose the capacitor and inductor values. I chose the same values that were calculated in the example (12V input, 1A output).

* [IC REG BUCK ADJ 3A TO263-5](https://www.digikey.ca/en/products/detail/microchip-technology/LM2576WU/1027691?gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLljFIrqHvsGfBDZNNFWHv-0xS&gclid=CjwKCAjw9uPCBhATEiwABHN9K0gvbb6proIUwI12bADb_gNFcrXiNQ3wOOr44onWghzsMchdcwfDVxoCAWgQAvD_BwE&gclsrc=aw.ds)
* Also outputs 5V
* Can output up to 3A
* [Website where they show circuit with 100uH inductor](https://components101.com/ics/lm2576-buck-converter-pinout-equivalent-datasheet)

![](https://components101.com/sites/default/files/inline-images/LM2576-Application-Circuit.png)

# Local Node PCB

## Block Diagram
![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/local_pcb.png)

Pyronometer and Pyrgeometer go on every treatment group but connectors for these will be included on every local pcb. IR and wind sensors go on every local node.

## Programming Connector/Probe

Might need to buy this in order to test if SWD pins an work to program the board instead of the MicroUSB-B connector. This way the board can receive power from another source - might be simpler because power is received from the battery/solar pannels. [J-Link EDU Mini](https://www.segger.com/products/debug-probes/j-link/models/j-link-edu-mini/)

More information on these Segger debug probes: [SWD and SWO (also called SWV) Compatibility](https://www.segger.com/products/debug-probes/j-link/technology/interface-description/#swd-and-swo-also-called-swv-compatibility)

The nRF52 DK has a built in J-Link Debugger but we should not have to put one on every custom PCB. Therefore, an external debugger is required to program the chips through J-Link using SWD pins. 

The nrf52832 does not have a native USB interface. The nrf52840 does. The choice between the two depends on if we want a usb interface on every chip or if the SWD debugger is good enough.

[Adafruit Resource: SEGGER J-Link EDU Mini - JTAG/SWD Debugger](https://www.adafruit.com/product/3571?srsltid=AfmBOopWnuK5DJlZLilsyO9k3lko9sK4qvubV1LQ5bgFUdq8qPvztuIa)

## Real Time Clock (RTC)

Local nodes will send the data live to the client node (weather station) and the client will timestamp it. Also no need for external memory on the local nodes since data is being sent in real time.

## PAR - Refurbished Quantum Sensor

* Apogee Number: E804-SQ-214
* [Quantum Sensor Manual](https://www.apogeeinstruments.com/content/SQ-214-224-manual.pdf)

![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/par_wiring.PNG)

* Two versions: One with three ground pins, one with two
    * Four pin connector should suffice

## Wind Sensor
* https://moderndevice.com/en-ca/products/wind-sensor
* 5 pins total
* 3 signal pins
    * Output voltage
    * Raw Voltage (before amplified)
    * Temperature Output
* Power: 5V

## Root Temperature Sensor

* [Amphenol Thermoresistor](https://www.mouser.ca/ProductDetail/Amphenol-Advanced-Sensors/JS8746B-0.15?qs=unwgFEO1A6tT7mR6QsGZKA%3D%3D)
* Output will be less than 0.5V
* Likely too noisy of an output (45–135 mV steps)
* Need Amplifier [MCP602-I/SN](https://www.digikey.ca/en/products/detail/microchip-technology/MCP602-I-SN/305933?gad_source=1&gad_campaignid=20291741917&gbraid=0AAAAADrbLliecwKw-BPVh25j93Mfs-ZnP&gclid=Cj0KCQjwkILEBhDeARIsAL--pjwwm5QUvOGgp2B_Vq2PF3cQpl17TwpemF_Hf00SkcWhSObxp3JUp-gaAlL2EALw_wcB&gclsrc=aw.ds)

# Op-Amp Calculations
![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/op_amp.PNG)

Want the gain to be:

Gain = 3-0.1 / 135mV - 45mV = 32.2

Choose resistor (R3):

Gain = 1 + R1/R2

Choose: R1 = 30kohm, R2 = 1kohm

Gain = 21 ---> Output between 0.97 V and 2.9 V


## Pyranometer

* Differential Output
* [SP-610-SS Downward-Looking Thermopile Pyranometer](https://www.apogeeinstruments.com/sp-610-ss-downward-looking-thermopile-pyranometer/#product-tab-information)
* Self-powered
* Output Range dependent on serial number (either between 0-70mV and 0-300mV)
* Need amplifier [MCP602-I/SN](https://www.digikey.ca/en/products/detail/microchip-technology/MCP602-I-SN/305933?_gl=1*2rht92*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwkILEBhDeARIsAL--pjwwm5QUvOGgp2B_Vq2PF3cQpl17TwpemF_Hf00SkcWhSObxp3JUp-gaAlL2EALw_wcB&gclsrc=aw.ds&gbraid=0AAAAADrbLliecwKw-BPVh25j93Mfs-ZnP) or high-resolution ADC [MCP3424-E/SL](https://www.digikey.ca/en/products/detail/microchip-technology/MCP3424-E-SL/1680890)


## Pyrgeometer

![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/pyrgeometer_wiring.PNG)

* [SL-610-SS: Pyrgeometer Downward-Looking](https://www.apogeeinstruments.com/sl-610-ss-pyrgeometer-downward-looking/)
* Excitation Voltage of 2.5V is recommended.  Will use 3V3 since it's what's available on the PCB


# What to do about low voltage Analog Signals

- PAR
    - 4-20mA output signal
    - change output resistor value to increase voltage output
    - If I choose 165ohm sensor, output range will be between 0.66 V – 3.3 V
    - No amplifier needed
- Wind
    - Voltage between 0-5V depending on wind speed
- Root Temp
    - Thermoresistor will be 10kohm at 25 degrees Celcius
    - Choose 10kohm output resistor to get full range of temps
- Pyranometer
    - Output: 0-70mV
    - Datasheet recommend input range of 0-80mV
    - Might need comparator for this, differential signal
- Pyrgeometer
    - Two differential pair outputs:
         - thermopile
         - thermistor

**Differential ADCs:**
     - Need 2
     - Pyranometer & Pyrgeometer Thermopile
     - [ADS1115IDGSR](https://www.digikey.ca/en/products/detail/texas-instruments/ADS1115IDGSR/5142969?gad_source=1&gad_campaignid=17336435742&gbraid=0AAAAADrbLlhbu0faNHg5C4TbN96e1uLhO&gclid=CjwKCAjw1ozEBhAdEiwAn9qbzZptMRxeX7xNMxhYUCtFRR6zoMxboT3i7aRjxgdzq6tml16XpOSgshoCQyYQAvD_BwE&gclsrc=aw.ds)
     - Can use Adafruit breakout board as reference: [Adafruit EVAL BOARD ADS1015 12-BIT ADC](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/1083/4990763?gad_source=1&gad_campaignid=20282404290&gbraid=0AAAAADrbLljJ8tTk6bqrvxgcB9ryTROoW&gclid=CjwKCAjwo4rCBhAbEiwAxhJlCf8kN_QmM31WfdPz26RECf6lKtoGQ3T-H5WaYMzRMl8nnBpAkFu5mxoCpsIQAvD_BwE&gclsrc=aw.ds)

**Amplifier:**
    - One for root temp
    - One for Pyrgeometer Thermistor


## I2C Sensors

## Leaf IR Sensor

* [M5Stack Unité de capteur de température NCIR](https://ca.robotshop.com/fr/products/m5stack-unite-capteur-temperature-ncir?srsltid=AfmBOorRxJ5OCYeYvcyTq0PTTCKVvlvZlzr8y2I596FYl7QfVy12ijM1a9w&gQT=2)
* Power: 5V

## Load Cell + Amplifier

* [Sparkfun Tutorial](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide/all)
* [Sparkfun LOAD CELL 5KG STRAIGHT BAR TAL22](https://www.digikey.ca/en/products/detail/sparkfun-electronics/14729/9555603?gad_source=1&gad_campaignid=20282404290&gbraid=0AAAAADrbLliDkTVxZ5fOOw_sQ2DoOhlfF&gclid=CjwKCAjwl_XBBhAUEiwAWK2hzj5gBSAM-TF7_shVt5zwknNcAGQg-Aw6r2RyCcFUTkxsr7JbUsIMaxoCtPwQAvD_BwE&gclsrc=aw.ds)
* Not I2C

## Solar Battery Charger

Using external breakout board for this purpose

[BATT CHRGR SOLAR 3.7V 4.2V 1.5A](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4755/13231325?gad_source=1&gad_campaignid=20282404290&gbraid=0AAAAADrbLljAStqYAR__qw5EpvSTINO3K&gclid=Cj0KCQjwm93DBhD_ARIsADR_DjGPEhbaogfMMvT2O3Muh06TCzAN5vnjPrR0Az3hWM2T5K3Q7l0H674aAgrAEALw_wcB&gclsrc=aw.ds)

![](https://mm.digikey.com/Volume0/opasdata/d220001/medias/images/4845/MFG_1528_4755.jpg)



# PCB Traces and Vias

## Power and GND

* Polygons are used for power and GND planes
* Three polygons: 12V, 5V and 3V3
* GND polygons match power polygons but connect at one place in the Raspberry Pi header

## Copper Traces

* [JPE: PCB design: Typical layout characteristics](https://www.jpe-innovations.com/precision-point/pcb-design-typical-layout-characteristics/)
* Digital: PCB traces were chosen to be 2mm because this is the minimum recommended by the source and also the width of the pads on the microcontroller.
    * 0.5mm width recommended by source
    * Bigger traces (~0.3mm) will be used when possible to reduce line resistance.
* Analog: 0.5mm minimum width for analog signals recommended by source. 0.8mm recommended

## Via Size

* [Vias 101 Part 1](https://resources.altium.com/p/vias-101-part-1#:~:text=Large%3A%200.7%20mm,pad%2C%200.2%20mm)
* Medium: 0.6 mm pad, 0.25 mm drill

# Troubleshooting

### Not seeing connection lines (rats-nest)

Un-hide any masked nets in the Nets panel

Open the PCB panel and switch to the Nets view.

If any nets show a closed‐eye icon, click the top “Nets” header eyeball to un-hide them all

### Nets not appearing in the pcb editor

Check your Net Identifier Scope
If you are using Ports but still getting generic nets, you probably have scope set so Ports aren’t naming nets globally.

Project → Project Options → Options → Net Identifier Scope

Set to “Net Labels and Ports Global” (or “Hierarchy: Ports on Sheet Symbols” if you’re using strict hierarchical sheets).

Re-compile, then update the PCB.

Re-run ECO and verify

Compile the schematic (Project → Compile).

Back in PCB, Design → Update PCB Document → Execute ECO.

You should now see your human-readable names instead of NetJ5_x.
