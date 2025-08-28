# Spectrometer

[Spectrometer Python Drivers](https://www.dropbox.com/scl/fo/akacjn17hwu7lq4yunlks/ACOzxbTaFvOmzS_uiB9XiJc?rlkey=73pnohsi9ro4kv222khwcz5n1&e=1&st=l2dbfi4x&dl=0)

To run demo script
```
cd greenhouse-lysimeter-network
. venv/bin/activate
cd rpi5/drivers/Python_StellarNet_Driver_2-6

# install required packages
pip install numpy
pip install pyusb
sudo apt install python3-usb

# Run demo code
sudo python stellarnet_demo.py
```

To plot 
```
sudo apt install matplotlib
sudo python stellarnet_plot_spectrum.py
```
Should get a png like this:
![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/spectrometer_plot.png)

With this data, we can use another function to get the irradiance data and get this plot:
![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/irradiance_plot.png)

# Raspberry Pi 5 Pinout
![](https://cdn.shopify.com/s/files/1/0195/1344/2404/files/7_5_5c4a976d-c917-4049-ba8f-85bb33d52568_1024x1024.png?v=1721153056)
![](https://www.hackatronic.com/wp-content/uploads/2024/03/Raspberry-Pi-5-Pinout--1210x642.jpg)

# CO2 + Temperature + Humidity

```
. venv/bin/activate
pip3 install adafruit-circuitpython-scd4x
python3 scd4x_simpletest.py
```

Should print this out:
```
CO2: 467 ppm
Temperature: 20.2 *C
Humidity: 45.8 %
```

## Verifying Output of Humidity Sensor

I placed the HOBO Humdity/Temp Sensor in the same area as the Adafruit sensors. At the same second these were the outputs

Output of HOBO Sensor:
```
Temperature: 24.17
RH (%): 68.701
```

Output of Adafruit SCD41:
```
CO2: 548 ppm
Temperature: 23.7
Humidity: 68.9%
```

Output of Adafruit LPS28:
```
Pressure: 1005.8 hPa
Temperature: 23.9
```



# Load point cell

[Load Cell Amplifier HX711 Breakout Hookup Guide](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide/all)

Very specific versions of RPi.GPIO are needed to run the load_cell code.

To copy the packages of a virtual environment
```
pip freeze > requirements.txt
```
To install the requirements in your virtual environment
```
source venv/bin/activate
pip install -r requirements.txt
```


# Bluetooth
It's best not to use the GUI on the Raspberry Pi for bluetooth. Just use terminal commands
```
# Install Bluetooth Packages
sudo apt-install bluetooth bluez blueman

# Enable and start bluetooth service
sudo systemctl enable bluetooth
sudo systemctl start bluetooth

bluetoothctl
```

### Inside the the bluetoothctl interface, you can use the following commands:
* power on: Turn on the Bluetooth adapter.
* scan on: Start scanning for nearby Bluetooth devices.
* scan off: Stop scanning.
* devices: List available devices.
* pair [MAC Address]: Pair with a device using its MAC address.
* trust [MAC Address]: Trust a paired device.
* connect [MAC Address]: Connect to a paired device.
* disconnect [MAC Address]: Disconnect from a connected device.

### Steps for bluetooth connection between nRF52832 & Rpi
* **Step 1:** Flash bluetooth code on nrRF52832 to advertise bluetooth
* **Step 2:** Run code on Rpi to connect and get data from the nRF52832 
    * bluetooth_test.py: Connect to device using target name
    * button_led_test.py: Get data from lbs service

### Notes
* Was having difficulty connecting to the nRF52832 if any level of security was implemented

# UART CSV LOG
```
pip install picocom

# Read serial output from nrf52832
picocom -b115200 /dev/ttyACM0

# To exit picocom
Ctrl-A Ctrl-X
```

# CO2 and Pressure Sensor

```
pip3 install adafruit-circuitpython-lps28
```

# Radiometer

Radiometer device address is the default '1'.

```
python3 read_radiometer.py
```
Output
```
Calibrated Shortwave Up: 5.47 Watts
Calibrated Shortwave Down: -0.13 Watts
Calibrated Longwave Up: 440.64 Watts
Calibrated Longwave Down: 438.88 Watts
Shortwave Net: 5.60 Watts
Longwave Net: 1.76 Watts
Total Net Radiation: 7.38 Watts
ALbedo: -0.02 Watts
Shortwave Up: 0.22 mV
Shortwave Down: -0.00 mV
Longwave Up: 0.20 mV
Longwave Down: -0.01 mV
Longwave Up Temperature: 23.30 degrees
Longwave Down Temperature: 23.30 degrees
```

# Quantum PAR (Modbus)

Quantum PAR Device Address set to '5'.

```
python3 read_quantum_par.py
```

```
(venv) leaf@leaf:~/greenhouse-lysimeter-network/rpi5/drivers/modbus $ python3 read_quantum_par.py 

--- Reading data from SN-522 at /dev/ttyAMA0, Address 1 ---
Calibrated Output: 15.53 u-mol m^-2 s^-1
Detector: 0.19 mV
Immersed Output: 19.41 u-mol m^-2 s^-1
Solar Output: -2127312468312064.00 u-mol m^-2 s^-1
------------------------------------
Device Address: 1.0
Model: '522.0'
Serial Number: 1835.0
Multiplier: 82.96060180664062
Offset: 0.0
Immersion Factor: 1.25
Solar Multiplier: -2127312468312064.0
Running Average: 1.0
Heater Status: 1.0
Serial port closed.
```

# ADC (MCP3008)
```
python3 mcp3008.py
```

## Refurbished PAR Sensor

Outputs up to 12V in the light.

The ADC when powered at 3V3, can only measure up to 3V3. If powered at 5V, can measure up to 5V.

I put a 150K resistor in series with the analog output, this decreased the max output of 12V to 0.771V.

