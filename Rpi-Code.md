# Spectrometer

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
