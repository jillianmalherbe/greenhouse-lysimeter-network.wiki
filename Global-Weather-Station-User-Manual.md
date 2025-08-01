# Assembly

### 1-Soldering

There are a couple components that JLC either didn't have or were not able to assemble onto the PCB. These have been ordered separately and need to be soldered individually. These include:
* Connector J2 [Digikey Link](https://www.digikey.ca/en/products/detail/sullins-connector-solutions/SBH11-PBPC-D20-ST-BK/1990068?_gl=1*emwwyw*_up*MQ..*_gs*MQ..&gclid=EAIaIQobChMIhIzWiZGFiwMVSTYIBR0zkShUEAQYASABEgLxI_D_BwE&gclsrc=aw.ds)
* Capacitor C39 [Digikey link](https://www.digikey.ca/en/products/detail/taiyo-yuden/HMK316B7105KLHT/5451930)

### 2-Power PCB

Do not connect Raspberry Pi 5 yet. 

Using a 12V power supply with barrel connector (rated for at least 3A). Plug the PCB into a wall outlet. The LED on the top right side of the PCB should turn ON. Unplug PCB (Power OFF).

Using a multimeter, probe the following test points with respect to ground:
* TP2: +12V
* TP3: Ground
* TP4: +5V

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

With the Raspberry Pi 5, we can run scripts to get data from:
* I2C sensors
* MODBUS sensors
* Analog Sensors

We need to test all of these.



