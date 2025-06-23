This is the "weather station" of the system. It also compiles the data received wirelessly from the node units and uploads them to the remote server.

# Net Radiometer
[Apogee Instruments](https://www.apogeeinstruments.com/net-radiometer/)

**Radiometer:** device that measures electromagnetic radiation

**Net Radiometer:** Measures the difference between [downward/incoming](https://en.wikipedia.org/wiki/Solar_irradiance) and [upward/outgoing radiation](https://en.wikipedia.org/wiki/Outgoing_longwave_radiation) from Earth

* Operating Voltage: 12V
* Can measure multiple datapoints: 
    * calibrated short/longwave up/down output in Watts
    * net short/longwave in Watts
    * calibrated short/longwave up/down output in mV
    * longwave up/down Temperature
* Comes in two different models:
    * SN-500: SDI-12
        * 4 Wires
        * Uses command system
    * SN-522: Modbus
        * UART
        * 6 wires
        * Can switch between RS-232 and RS-485
        * Uses register system
    * There are guides for both serial protocols on the Apogee Website
* Current Draw: 
    * Heaters on, communication on: 63 mA
    * Heaters off, communication on: 1.5 mA
* Apogee makes cables too
    * Ruggedized M8 connectors are rated IP68, made of corrosion-resistant marine-grade stainless-steel, and designed for extended use in harsh environmental conditions. 
* Might need additional circuitry for UART
    * https://www.pishop.ca/product/serial-hat-rs232/

## Net Radiometer Mounting Fixture

* [AM-501 Rod-based Mounting Fixture](https://www.apogeeinstruments.com/am-501-rod-based-mounting-fixture/)
* Net Radiometer comes with rod
* Sensor rod can be mounted in three 90-degree positions (90, 180, 270)

# Anemometer
Wind sensor. Some can also measure wind direction.

There are five types of anemometers:
* **Cup Anemometer:** consists of three or four cups mounted on horizontal arms that rotate with the wind. The rotation speed is directly proportional to the wind speed, allowing for accurate measurement
* **Vane Anemometer:** measures both wind speed and direction. It has a vertical rod with a freely rotating vane at one end. The vane aligns itself with the wind direction, while the speed is measured using a separate sensor
* **Hot-wire Anemometer:** uses a heated wire or filament to measure wind speed. As the air flows over the wire, it cools it down, and the cooling effect is used to determine the wind speed. Hot wire anemometers are often used in research and industrial applications
* **Sonic Anemometer:** use ultrasonic sound waves to measure wind speed and direction. They consist of multiple pairs of transducers arranged in different configurations. By measuring the time it takes for sound waves to travel between transducers, wind speed and direction can be determined
* **Pitot Tube Anemometer:** measures the velocity of a fluid (air or gas) by using a small tube facing into the flow. The pressure difference between the stagnation point (facing the flow) and the static pressure is used to calculate the fluid velocity

[Information here](https://www.rikasensor.com/wind-sensor.html)

Pros and cons of each:
| **Type**       | **Pros**                                         | **Cons**                                              |
|----------------|--------------------------------------------------|-------------------------------------------------------|
| **Vane**       | Measures wind direction                          | Only provides direction, not speed                   |
|               | Simple and low power                              | Requires proper alignment                            |
|               | Durable in environmental conditions               | Mechanical wear over time                            |
| **Cup**        | Measures wind speed independently of direction   | Cannot measure wind direction                        |
|               | Simple, robust, and cost-effective                | Less accurate at low wind speeds                    |
|               | No need for alignment                             |                                                       |
| **Hot-Wire**   | Highly sensitive at low airspeeds                | Fragile and sensitive to dust/humidity              |
|               | Fast response and high resolution                 | Requires frequent calibration                        |
|               | Compact and lightweight                           | High power consumption                               |
| **Sonic**      | No moving parts (low maintenance)                | Expensive                                            |
|               | Measures speed, direction, and turbulence         | Sensitive to acoustic noise or physical obstructions |
|               | High accuracy and fast response                   | May be overkill for typical greenhouse use           |
| **Pitot Tube** | Simple, no moving parts                          | Requires ducted, steady airflow                     |
|               | Good for pressurized airflow in controlled systems| Not suitable for ambient or low-speed conditions     |
|               | Compact and low-cost                              | Needs differential pressure sensor                  |


A combination of Vane Anemometer and Cup Anemometer would be best suited for the project because:
* can handle high humidity, dust, and fluctuating temperatures better than hot-wire sensors
* responds well to directional airflow
* inexpensive and does not require frequent calibration

Sonic could also be a good option but would likely be at a much higher price.

### RK120-01C Combined Wind Speed & Direction Sensor
* [RK120-01C Combined Wind Speed & Direction Sensor](https://www.rikasensor.com/rk120-01c-combined-wind-speed-direction-sensor-1.html)
* Measures both wind speed and direction
* Combines a vane anemometer with a cup anemometer
* Range: 0-45m/s
* Resolution: 0.1m/s & 1 degree
* Supply voltage: 12-24VDC
* **Not a good option because startup wind speed is 0.5m/s**

### RK120-07 Mini Ultrasonic Anemometer
* https://www.rikasensor.com/rk120-07-ultrasonic-wind-speed-direction-sensor.html
* Ultrasonic Wind Speed Direction Sensor
* Input voltage: 12-24VDC
* Power Consumption: 0.2W
* Range: 0-45m/s
* Starting Threshold: 0.1m/s
* Resolution: 0.1m/s, 1 degrees
* USD$205/pcs

### RK120-03 Ultrasonic Wind Speed And Direction Sensor
* https://www.rikasensor.com/rk120-03-ultrasonic-wind-speed-direction-sensor.html
* Range: 0-45m/s
* Resolution: 0.01m/s, 1 degree
* Starting Threshold: 0.1m/s
* Heating power: Automatically turn on when the ambient temperature is below 0℃
* Can measure Atmospheric Pressure
    * Range: 150-1100hPa
    * Resolution: 0.1hPa
* USD$445/pcs

### RK120-08 Ultrasonic Wind Speed And Direction Sensor
* https://www.rikasensor.com/rk120-08-ultrasonic-wind-speed-direction-sensor.html
* Range: 0-60m/s
* Resolution: 0.01m/s, 1 degree
* Power Consumption: <0.2W (Heating not activated); <48W (Heating activated)
* Also has heating
* USD$1250/pcs


# Spectrometer

### StellarNet Inc GREEN-Wave

* [StellarNet Inc GREEN-Wave Low Cost Spectrometer](https://www.stellarnet.us/spectrometers/green-wave-low-cost-spectrometers/)
* [Spectrometer Python Application Driver for Windows, Linux, RasPi, Mac, etc](https://www.stellarnet.us/software/spectrometer-python-application-driver/)
* Power and communication through USB-2
* Base price: $2,300 (cheapest model they have)
    * Meant for teaching and educational labs
    * Cheapest model they have
* Several GREEN-Wave models
    * Varying in wavelength range
    * VIS (Visible Imaging Sensor) model has the broadest range (350nm-1150nm)
* UV or UVN (wide range) models you must upgrade to the BLUE-Wave series
* Current draw: < 100 mA via USB port
* Input Voltage: 5V
* SpectraWiz®
    * Special Windows driver included with purchase
    * Accurately measure wavelength emissions, reflectance, transmission, absorption, concentrations, and absolute intensities
* Python driver
    * Maybe also C# driver?
    * Provided by the company
* [Code to make it a spectrophotometer](https://github.com/acpo/PiSpec20_stellarnet/tree/main)

### StellarNet Inc Black-Wave

[Spectrometer Dropbox Drivers](https://www.dropbox.com/scl/fo/akacjn17hwu7lq4yunlks/ACOzxbTaFvOmzS_uiB9XiJc?rlkey=73pnohsi9ro4kv222khwcz5n1&st=l2dbfi4x&dl=0)


### Spectrometer Sampling Accessories
pip3 install adafruit-circuitpython-scd4x
* Need to determine what we're measuring exactly
* Probe? Integrating Spheres? Reflectance Probes? Fluorescence Probes?
* Get Teles to pick out an accessory
* Also need a Fiber Optics cable?


# CO2

[Adafruit sensor module](https://www.mouser.ca/ProductDetail/Adafruit/4867?qs=pBJMDPsKWf0ru2aWSWVb%2FA%3D%3D)

Sensor used in the capstone project that measures:

* CO2
* Temperature
* Humidity 

The CO2 measurements were not super accurate

* Need to look into alternative sensors

### Adafruit SCD-41 - True CO2 Temperature and Humidity Sensor
* https://www.adafruit.com/product/5190#description
* CO2 + Humidity Sensor + Temperature
* CO2 PPM (parts-per-million) composition of ambient air
* [Unlike the SGP30, this sensor isn't approximating it from VOC gas concentration](https://www.adafruit.com/product/3709) - it really is measuring the CO2 concentration
* Perfect for environmental sensing, scientific experiments, air quality and ventilation studies
* Range of 400~5000 ppm with an accuracy of ±(40 ppm + 5% of reading)
* $49.95


# Temperature, Humidity, Atmospheric Pressure

* Could possibly use the Adafruit sensor module
* [Temp, Humidity & Pressure Module](https://www.mouser.ca/ProductDetail/M5Stack/U001-D?qs=P%2FxahI%252BVehl72q34pXVA2w%3D%3D)
    * Two chips: SHT40+BMP280
    * The SHT40 (Humidty and Temp) sensor did not work on the sensor purchased during capstone
* Sensor must be placed under a radiation shield
    * Many different price points, get Teles to choose one that's appropriate

### Adafruit LPS28 (LPS28DFW) Pressure Sensor
* https://www.adafruit.com/product/6067
    * Absolute pressure accuracy: 0.5 hPa
    * Low pressure sensor noise: 0.32 Pa
* $12.50

### Adafruit BME688 - Temperature, Humidity, Pressure and Gas Sensor
* https://www.adafruit.com/product/5046
* humidity with ±3% accuracy, barometric pressure with ±1 hPa absolute accuracy, and temperature with ±1.0°C accuracy
* volatile organic compounds (VOC) in the air
    * detect gasses & alcohols such as Ethanol, Alcohol, and Carbon Monoxide, and perform air quality measurements
* $19.95


# Pyranometer

* [SP-610-SS Downward Looking Thermopile Pyranometer](https://www.apogeeinstruments.com/sp-610-ss-downward-looking-thermopile-pyranometer/?searchid=127895&search_query=#product-tab-information)
* Analog output
* shortwave radiation measurement in agricultural, ecological, and hydrological weather networks; measurement of global solar radiation

# Pyrgeometer

* [Apogee Pyrgeometer](https://www.apogeeinstruments.com/pyrgeometers/)
* incoming and outgoing longwave radiation measurements


# PAR Sensor

* Like a light sensor
* [Apogee Quantum (PAR) Sensors / Meters](https://www.apogeeinstruments.com/quantum/)
* More expensive one goes in global weather station
* Less expensive one goes in local nodes

## Modbus PAR

* [Apogee Apogee Instruments SQ-522 Full-spectrum Quantum SensorSQ-522-SS Modbus Digital Output Full-spectrum Quantum SensorSQ-522-SS Modbus Digital Output Full-spectrum Quantum SensorApogee Instruments SQ-522 Full-spectrum Quantum SensorApogee Instruments SQ-522 Full-spectrum Quantum Sensor with cable connectorSQ-522-SS Modbus Digital Output Full-spectrum Quantum SensorSQ-522-SS Modbus Digital Output Full-spectrum Quantum Sensor SQ-522-SS Modbus Digital Output Full-spectrum Quantum Sensor](https://www.apogeeinstruments.com/sq-522-ss-modbus-digital-output-full-spectrum-quantum-sensor/)
* Voltage Supply Input: 5.5 to 24 V
* Current Draw: Max 42 mA

## Analog PAR

* [Apogee SQ-214-SS: Amplified 4-20 Milliamp Sun Calibration Original Quantum SensorSQ-214-SS: Amplified 4-20 Milliamp Sun Calibration Original Quantum SensorSQ-214-SS: Amplified 4-20 Milliamp Sun Calibration Original Quantum SensorSQ-214-SS: Amplified 4-20 Milliamp Sun Calibration Original Quantum SensorSQ-214-SS: Amplified 4-20 Milliamp Sun Calibration Original Quantum Sensor SQ-214-SS: Amplified 4-20 Milliamp Sun Calibration Original Quantum Sensor](https://www.apogeeinstruments.com/sq-214-ss-amplified-4-20-milliamp-sun-calibration-original-quantum-sensor/)
* Signal: 4-20 mA
* Calibration: Sunlight

# Fish-eye camera?

# Wind Sensor

* [Wind Sensor Rev. C - Modern Device](https://moderndevice.com/en-ca/products/wind-sensor)
* Supply Voltage: 4-5 V
* Supply Current: 20 - 40 mA
* Signal output: 0 to VCC
* Useful wind velocities: 0-60 mph