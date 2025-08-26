# Initial Setup

I tried setting this up on a couple devices including a Macbook and a Raspberry Pi 5 before trying it on a Windows laptop where it finally worked. The tutorial on the Nordic website are for a windows machine. This could possibly work on a more capable Linux computer.

### Macbook Air:

* Within VSCode, the nRF Toolchain and SDK didn't install properly, samples weren't available
* I was not able to build a new application

### Raspberry Pi Linux:
* Not recommended to use VSCode on Raspberry Pi
* Limited in resources

A USB A to micro-USB is used to power and flash the nrf52832 development board. The pins on the chip can be assessed through the headers on the dev board.

![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/dev_board_setup.jpg)

### Key words:

* **DK:** Development Kit (The Development Board)
* **SDK:** Software Development Kit
   * We install an extension in VSCode "nRF Connect SDK" and from this we can install the SDK which lets us program the chip
* **SoC:** System on Chip
* **SiP:** System in a Package
* **GPIO:** General-Purpose Input/Output 
* **API:** Application Programming Interface
    * Refers to any software with a distinct function
    * Interface can be thought of as a contract of service between two applications
    * This contract defines how the two communicate with each other using requests and responses.
* ISR: Interrupt Service Routine

# Tutorial

Follow this tutorial (Lesson 1) which walks you through installing all the required software.
[Nordic DevAcademy Tutorial](https://academy.nordicsemi.com/courses/nrf-connect-sdk-fundamentals/lessons/lesson-1-nrf-connect-sdk-introduction/)

Make sure when installing the Segger Software, to check the box in the installation window to have the J-Link USB driver.

If the device isn't being recognized by the Windows laptop, follow these steps:
[Incorrect J-Link USB driver installed](https://kb.segger.com/Incorrect_J-Link_USB_driver_installed)

If you try to connect a new dev board to your laptop to flash, it may not appear in connected devices. This happened and the fix was to reinstall the Segger driver for all users (make sure to check the USD driver box when going through the installation). The device should appear now in connected devices in the nRF SDK in VS Code. [Segger driver link](https://www.segger.com/downloads/jlink/)

[Github Tutorial examples (ncs-fund)](https://github.com/NordicDeveloperAcademy/ncs-fund)

## Development Flow:

* 1 - Create and Application
* 2 - Create a build configuration
* 3 - Open Device tree to see:
    * Context File (.dts): where all peripherals are defined
    * Nodes: things that control GPIOS, LEDs ect...
* 4 - In nRF Connect:
    * Make sure your application is selected
    * In Actions, press build and the flash
    * Open terminal to see it complete flash

## Tutorial Examples

Tutorial brings your through several examples. The solution for each example are in the Nordic Github (ncs-fund):

* L1_E2: Shows how to make LEDs on dev board flicker at different intervals
* L2_E1: When Button 1 is pushed down, LED1 turn ON
* L2_E2: Using interrupts, when Button1 is pressed, LED is toggled

[nRF52 DK Hardware](https://docs.nordicsemi.com/bundle/ug_nrf52832_dk/page/UG/dk/intro.html)

# Sensor Drivers

## Pressure and Temperature Sensor - LPS28DFW

* https://www.adafruit.com/product/6067
* Working!
* Works at 5V and 3V3
* Datasheet useful for getting register addresses
* Initially, sensor was outputting 0 for all values
    * Came to the conclusion that "continuous-mode" does not work on this sensor
    * **Continuous mode:** The sensor automatically and repeatedly samples data at a fixed rate. Internally collects and averages samples.
    * **One-shot:** The sensor stays idle until you trigger a measurement manually. You must set the ONE_SHOT bit each time you want a measurement.
* Current code utilizes one-shot for taking measurements

## Leaf IR Sensor - MLX90614

* Code stored in nrf52832/drivers/sensor-drivers
* Need to create new sensor name for each sensor to identify address in overlay file
* No bluetooth in this application, just sensor code
* SDA = P0.26
* SCL = P0.27
* [Adafruit Library used as reference](https://github.com/adafruit/Adafruit-MLX90614-Library/tree/master)
* [M5Stack MLX90614](https://ca.robotshop.com/fr/products/m5stack-unite-capteur-temperature-ncir?srsltid=AfmBOorRxJ5OCYeYvcyTq0PTTCKVvlvZlzr8y2I596FYl7QfVy12ijM1a9w&gQT=2)

## SAADC Sensor Inputs

* [Nordic Dev Academy Tutorial](https://academy.nordicsemi.com/courses/nrf-connect-sdk-intermediate/lessons/lesson-6-analog-to-digital-converter-adc/topic/exercise-1-interfacing-with-adc-using-zephyr-api/)

## I2C Temperature and Humidity Sensor

* [Link to product](https://www.mouser.ca/ProductDetail/DFRobot/SEN0546?qs=Jm2GQyTW%2FbiSGx3%252BkXPsbg%3D%3D&mgh=1&utm_id=17633666059&utm_source=google&utm_medium=cpc&utm_marketing_tactic=amercorp&gad_source=1&gad_campaignid=17632709511&gbraid=0AAAAADn_wf2UfqhSI2jkyOiEAfoEhM7tE&gclid=Cj0KCQjwxJvBBhDuARIsAGUgNfgHWkcFI5Oc8iZr2_OYJj8IsrClMizjVBwNQ6ssGB4wVAo9yqgqp4QaAsDnEALw_wcB)
* [Sensor Wiki](https://wiki.dfrobot.com/SKU_SEN0546_I2C_Temperature_and_Humidity_Sensor_Stainless_Steel_Shell)

# Bluetooth

[Nordic DevAcademy Bluetooth Low Energy Fundamentals](https://academy.nordicsemi.com/courses/bluetooth-low-energy-fundamentals/lessons/lesson-1-bluetooth-low-energy-introduction/)

* "peripheral_lbs" works with Raspberry Pi
    * Can read button status and control led from Rpi terminal
* "ble_pressure_temp_lps28"
    * Trying to send sensor data to Rpi via bluetooth services
    
## Application descriptions

* **pressure_temp_lps28:** Outputs the temperature and pressure values measured by the lps28 sensor to the serial terminal.
* **ble_temperature_temp_lps28:** Outputs the temperature and pressure values measured by the lps28 sensor to the terminal of the Raspberry Pi 5. The nrf52832 puts the values in a GATT which are used for classic bluetooth connections. The Rpi reads the GATT and outputs it to it's terminal.
* **sensor_server:** sample taken from nrf-sdk github. Simulates having five elements in one application using "model_handler.c". The one in the repo is unchanged from the sample. The statues and value of all elements can be seen in the NRF Mesh app once the node has been provisioned
* **sensor_server_attemps:** Trying to send lps28 sensor data via the mesh server. Got chatgpt tp generate some files. The application can build but when flashed, the board outputs errors and doesn't boot (hooks.c:139). Something to do with using the sensor code before you're allowed to.
* **l7_e1_sol:** In the NRF Intermediate Tutorial. Example of building a driver for a sensor that can be called into main. Kinda complicated.
* **sensor_stub:** Also taken from nrf-sdk samples. Shows how sensor values should be given to the mesh network. Not an example, just an outline.

### Debugging Notes

These two lines in prj.conf caused a boot error on the chip:
```
CONFIG_NEWLIB_LIBC=y
CONFIG_NEWLIB_LIBC_FLOAT_PRINTF=y
```
Just take them out.

