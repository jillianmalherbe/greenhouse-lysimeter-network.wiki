# Good to Go

**3.3V rail**
Reading just below at 3.287V

# Needs Fixing 

**Solar LiPo Charger**

https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4755/13231325?gad_source=1&gad_campaignid=20282404290&gbraid=0AAAAADrbLljAStqYAR__qw5EpvSTINO3K&gclid=Cj0KCQjwm93DBhD_ARIsADR_DjGPEhbaogfMMvT2O3Muh06TCzAN5vnjPrR0Az3hWM2T5K3Q7l0H674aAgrAEALw_wcB&gclsrc=aw.ds

Output is not regulated exactly to 3.7V, but is rather between 3V and 4.4V. Check the converters to ensure they find in that margin. 

**5V rail**
TP5 is reading at 4.3V (same as the 3.7V rail TP2)

**7V rail**
TP4 is reading at 0.5V and U4 is very hot, move away from the batteries

**Missing Capacitors**
C54, C42, C36?, C20, C23

look into the thermistor to order, add an off switch to charging batteries and the power supply to the rest of the circuit. 
