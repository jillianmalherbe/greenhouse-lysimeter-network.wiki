# 1 - Assembly 😈 

### 1.1 - Soldering

There are a couple components that JLC either didn't have or were not able to assemble onto the PCB. These have been ordered separately and need to be soldered individually. These include:
* Connector J2 [Digikey Link](https://www.digikey.ca/en/products/detail/sullins-connector-solutions/SBH11-PBPC-D20-ST-BK/1990068?_gl=1*emwwyw*_up*MQ..*_gs*MQ..&gclid=EAIaIQobChMIhIzWiZGFiwMVSTYIBR0zkShUEAQYASABEgLxI_D_BwE&gclsrc=aw.ds)
* Capacitor C39 [Digikey link](https://www.digikey.ca/en/products/detail/taiyo-yuden/HMK316B7105KLHT/5451930)

### 1.2 - Power PCB

Do not connect Raspberry Pi 5 yet. 

Using a 12V power supply with barrel connector (rated for at least 3A). Plug the PCB into a wall outlet. The LED on the top right side of the PCB should turn ON. 

Using a multimeter, probe the following test points with respect to ground:
* TP2: +12V
* TP3: Ground
* TP4: +5V

Unplug PCB (Power OFF).

### 1.3 - Connect Raspberry Pi 5

The PCB and Raspberry Pi 5 should be OFF. Connect on side of the ribbon cable to the Raspberry Pi 5 header and the other side to the PCB. Plug in the power supply to the barrel connector on the PCB. The LED on the PCB and on the Raspberry Pi 5 should turn ON.


### 1.4 - Voltage Test

Using a multimeter, probe the following test points with respect to ground
* TP3: Ground
* TP5: +3V3 (Mislabeled as +5V on silkscreen)


# 2 - Programming Raspberry Pi 5 😎 

Plug in monitor, mouse and keyboard. 

Log into Raspberry Pi 5:
* Username: leaf
* Host: leaf
* No Password

Open terminal and clone repository if it's not already there:
```
# If not installed yet:
git clone https://github.com/jillianmalherbe/greenhouse-lysimeter-network.git

# If needs updating:
git fetch
git pull
```

Activate Virtual Environment. This is already on the Raspberry Pi 5 we're using but if another one is used in the future, a virtual environment would need to be created and the requirements in rpi5/requirements.txt would need to be installed.

```
source venv/bin/activate
pip install -r requirements.txt
```


With the Raspberry Pi 5, we can run scripts to get data from:
* I2C sensors
* MODBUS sensors
* Analog Sensors

We need to test all of these interfaces with at least one sensor from each type.


## 2.1 - I2C Testing

Connect and I2C sensor to one of the four, five-pin I2C connectors on the PCB (J8, J9, J10 or J11) No need to crimp, you can just use a breadboard and some jumpers for this test. Use one or both of these two sensors:
* Adafruit LPS28 - measures pressure and temperature
* Adafruit SCD41 - measures CO2, humidity and temperature

Look at the Altium PCB File to determine the pinout for the connectors. Once wired, try to run one of the test scripts.

```
python3 rpi5/drivers/lps28.py             # LPS28 Sensor
python3 rpi5/drivers/scd4x_simpletest.py  # SCD41 Sensor
python3 rpi5/drivers/main.py              # Both
```
If data is outputted to the terminal, the I2C interface is functional! ✅ 

I2C bus tested on V1, works perfect

## 2.2 - MODBUS Testing

Connect one of the two Apogee Modbus devices to one of the Modbus Connectors on the PCB (J13, J14, J15 or J16). The leads from the devices should be able to plug into a breadboard and you can use jumpers to connect them to the PCB connectors.

[SQ-522-SS Modbus Digital Output Full-spectrum Quantum Sensor](https://www.apogeeinstruments.com/sq-522-ss-modbus-digital-output-full-spectrum-quantum-sensor/)

![](https://github.com/jillianmalherbe/greenhouse-lysimeter-network/blob/main/images/quantum_PAR_wiring.PNG)

* White Lead -> RS495_A
* Black Lead -> GND
* Green Lead -> GND
* Blue Lead -> RS485_B
* Red Lead -> 12V (on power supply)
* Clear Lead -> Disconnected

Grounds connecting to PCB should also be connected to ground on Power Supply.

Power ON Power Supply to 12V. Stop current at 0.1A

Run the following test script:
```
python3 rpi5/drivers/modbus/read_quantum_par.py
```

If data is outputted to the terminal, the MODBUS interface is functional! ✅ 

### Troubleshooting

If /dev/AMA0 is not showing up when this command is run:
```
ls -l /dev/ttyA*
```
You might need to do these steps:

Firmare Update
```
sudo apt update
sudo apt full-upgrade
sudo rpi-update # This is for firmware, use with caution and only if apt full-upgrade doesn't solve it. It pulls unstable firmware.
sudo reboot
```
Add this line to the end of the config file
```
sudo nano /boot/firmware/config.txt
dtoverlay=uart0-pi5
```

Configure Serial Port
```
sudo raspi-config
```
Click "No" and then 'Yes' and then reboot.

## 2.3 - Analog Sensor Interface

[Adafruit Tutorial](https://learn.adafruit.com/mcp3008-spi-adc/python-circuitpython)

```
# activate virtual environment
pip install adafruit-circuitpython-mcp3xxx
```
Configure SPI Interface
```
sudo raspi-config
```
Run Script
```
python3 mcp3008.py
```
This works with the V1 board ✅ 

# 3 - nRF52832 Bluetooth Chip Testing 🤓 

## 3.1 - Setup

Go through Exercise 1 of Nordic Dev Academy: [Exercise 1 – Installing nRF Connect SDK and VS Code](https://academy.nordicsemi.com/courses/nrf-connect-sdk-fundamentals/lessons/lesson-1-nrf-connect-sdk-introduction/topic/exercise-1-1/)

You'll need to install VSCode and the nRF SDK (Software Development Kit). 

If you do this successfully, when you plug in the dev board to your computer through USB, the device will appear in the SDK "Devices" and it will show the board's serial number.

## 3.2 - Programming nrf52832 on PCB

The chip's on the PCBs do not have a USB interface so we're using a debug header (P1) also labelled 'Programming".

We need to use this J-LINK probe: [Segger J-LINK Probe](https://www.digikey.ca/en/products/detail/segger-microcontroller-systems/8-08-91/7387472). This allow you to program the chip the same way you would for the dev boards. Connect the ribbon cable on the probe to the PCB (making sure that the polarity is correct). Connect the other side of the probe to a USB-C to USB-A and connect to your laptop. The device should appear in the SDK's "Devices" but this time, the ID will not be a serial number.

Code for the chip's are stored in "Applications". To open an application from the repository, click the '+' next to applications and navigate to where the repository "greenhouse-lysimeter-network" was cloned.

```
greenhouse-lysimerter-network/nrf52832/drivers/sensor_client_network
```

Click the application you wish to flash (opened from the repository). Click "Build" and wait until it is finished. Choose the device you would like to flash, click "flash". Wait

If you're able to flash the application onto the chip, that's already a great sign. 😺 

"sensor_client_network" application requests data from other devices in the mesh network and output's it to the serial interface which is connected to the Raspberry Pi. The Raspberry Pi can parse this input. We just need to make sure that the Raspberry Pi is actually receiving the data.

## 3.3 - Testing Serial Communication with Raspberry Pi 5

On the Raspberry Pi 5, open the terminal and activate the virtual environment "venv". Run this line:

```
picocom -b 115200 /dev/ttyACM0
```

I'm pretty sure this is the right serial port. Leave it

Flash the nrf52832 chip again. You should see some sort of output on the Raspberry Pi terminal.

If there's an output, it means we can communicate between the Raspberry Pi 5 and the nrf52832 chip. 

Tested on V1 and it works!

## 3.4 - Testing Bluetooth on the chip

Download "nRF Mesh" app from the Android or IOS Appstore. Create a network and click, "Provision Device".

When flashing the nrf52832 chip, make sure to click the little icon that says "erase all and flash".

On the app, you should see a device called "Mesh Sensor Observer".

This means that the bluetooth (and printed antenna) on the chip and PCB is functional! 😄 

Tested on V1 and this also works! The device can be provisioned.





