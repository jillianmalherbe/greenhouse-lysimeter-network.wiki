# Assembly

### 1-Soldering

There are a couple components that JLC either didn't have or were not able to assemble onto the PCB. These have been ordered separately and need to be soldered individually. These include:
* Connector J2 [Digikey Link](https://www.digikey.ca/en/products/detail/sullins-connector-solutions/SBH11-PBPC-D20-ST-BK/1990068?_gl=1*emwwyw*_up*MQ..*_gs*MQ..&gclid=EAIaIQobChMIhIzWiZGFiwMVSTYIBR0zkShUEAQYASABEgLxI_D_BwE&gclsrc=aw.ds)
* Capacitor C39 [Digikey link](https://www.digikey.ca/en/products/detail/taiyo-yuden/HMK316B7105KLHT/5451930)

### 2-Power PCB

Do not connect Raspberry Pi 5 yet. 

Using a 12V power supply with barrel connector (rated for at least 3A). Plug the PCB into a wall outlet. The LED on the top right side of the PCB should turn ON. 

Using a multimeter, probe the following test points with respect to ground:
* TP2: +12V
* TP3: Ground
* TP4: +5V

Unplug PCB (Power OFF).

### 3-Connect Raspberry Pi 5

The PCB and Raspberry Pi 5 should be OFF. Connect on side of the ribbon cable to the Raspberry Pi 5 header and the other side to the PCB. Plug in the power supply to the barrel connector on the PCB. The LED on the PCB and on the Raspberry Pi 5 should turn ON.


### 4-Voltage Test

Using a multimeter, probe the following test points with respect to ground
* TP3: Ground
* TP5: +3V3 (Mislabeled as +5V on silkscreen)


# Programming Raspberry Pi 5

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


# I2C Testing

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


# MODBUS Testing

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


# 

