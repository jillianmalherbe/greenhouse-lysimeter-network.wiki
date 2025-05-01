# Project Objectives:

1. Design and build the central meteorological station to collect “global” parameters and communicate with peripheral “local” multiple units. 
- This system is the central brain with Rasp Pi. 
- Powered by normal plug-in, able to be energy demanding.
- It will connect the
    - Net radiometer: https://www.apogeeinstruments.com/net-radiometer/
    - Anemometer (wind): Ultrasonic is ideal (need to research one)
    - Spectroradiometer: https://www.stellarnet.us/software/spectrometer-python-application-driver/
    - CO2 sensor (maybe upgrade from our last one)
    - Temperature + humidity + atmospheric pressure under a radiation shield. 
    - Many weather instruments require and SDI-12 connection. However, raspberry Pi does not interface with this type (from what I understand). 
- Find a way to connect multiple SDI-12 ports. OR MODBUS???
    - Here is a USB adapter I found: https://liudresllc.com/gadget/sdi-12-usb-adapter/#buy

### Wireless task
- The communication system Genoptic has proposed is: https://www.digikey.ca/en/product-highlight/n/nordic-semi/nordic-ble-mesh
    - We will need to discuss this.



