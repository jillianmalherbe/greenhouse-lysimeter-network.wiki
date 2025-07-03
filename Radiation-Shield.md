# Resources

* [Design and implementation of 3-D printed radiation shields for environmental sensors](https://www.sciencedirect.com/science/article/pii/S2468067222000128)
* [Apogee Aspirated Radiation Shielf](https://www.apogeeinstruments.com/aspirated-radiation-shield/)

# Fan

### 80x80 mm

* [Fan used in other aspirated radiation shields](https://www.digikey.ca/en/products/detail/mechatronics-fan-group/F8025X12B-FHR-EM/5424762?gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLljqdu2hpCfEpDET5e49ElxO4&gclid=CjwKCAjwx8nCBhAwEiwA_z__03P59FIdxVsqPUM1xP6EHmjQjidq_WrCsgGqNNlP5uSy3xwzedrj7BoChYoQAvD_BwE&gclsrc=aw.ds)
* This one consumes much less current: [FAN AXIAL 80X25MM 12VDC WIRE](https://www.digikey.ca/en/products/detail/mechatronics-fan-group/F8025S12B2-FHR-TTL/8119989?gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLljqdu2hpCfEpDET5e49ElxO4&gclid=CjwKCAjwx8nCBhAwEiwA_z__0-R2LhQFlmk68u8NgbgPo750AoWSJb7qnbMx0A1n_YU1gjvibIGpwhoCy5MQAvD_BwE&gclsrc=aw.ds)

### 40x40 mm
* [FAN AXIAL 40X10MM 12VDC WIRE](https://www.digikey.ca/en/products/detail/sunon-fans/HA40101V4-1000U-A99/6198728?gad_source=1&gad_campaignid=20291741917&gbraid=0AAAAADrbLlgkFct4MLmU258T5UEmThpVG&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpKbJmFSkt_NnlGF7n4Wnqks4JFUtqLk1YyhytBtb8Hcx5wHIPMZD2QaAk8vEALw_wcB&gclsrc=aw.ds)
* [FAN AXIAL 40X20MM BALL 5VDC WIRE](https://www.digikey.ca/en/products/detail/qualtek/FAD1-04020BBLW11/2600063?gad_source=1&gad_campaignid=17336435733&gbraid=0AAAAADrbLlgGey05aOZDfVQuk6vbi9vuU&gclid=Cj0KCQjwjdTCBhCLARIsAEu8bpLPGu1nfQyQDiz10fyVxRZXCARhPchc-sx15KeqbgX6VGBadm-dyysaAupZEALw_wcB&gclsrc=aw.ds)

# Structure

Option 1:
![](https://cdn11.bigcommerce.com/s-0oei9zu/images/stencil/1024x1024/products/115/4131/aspirated-shield-2-website__17280.1705531139.jpg?c=2)
![](https://cdn11.bigcommerce.com/s-0oei9zu/images/stencil/1024x1024/products/115/4132/TS-100-AT-001-website__76160.1705531155.jpg?c=2)

Option 2:

[3D Printed Aspirated Radiation Shield](https://www.meteocercal.info/forum/thread-1944.html)

![](https://meteocercal.info/forum/images/01forum_img/Radiation_Shield/RadiationShield_10.jpg)
![](https://meteocercal.info/forum/images/01forum_img/Radiation_Shield/RS_final.jpg)

Will be going with Option 2 because the 3D printed pieces are available open source.

# Material

Source recommends ASA, PETG or ABS for UV protection and mechanical strength.

## Option 1: PETG HF

[Bambu Lab Filament: PETG HF](https://bambulab.com/en-ca/filament/petg-hf)

$25.99/kg

Pros:
* Much higher printing speed
* Entry-friendly
* Budget-friendly
* Water & UV Resistant
* Oil & Grease Resistant

Cons:
* Drying out before use

## Option 2: PET-CF

[Bambu Lab FIlament: PET CF](https://bambulab.com/en-ca/filament/pet-cf)

**Only comes in black**

Pros:
* Water resistant
* Heat resistant
* Oil & grease resistant
* UV resistant
* Wear resistant
* Exceptional in strength & stiffness
* Dimensional stability

Cons:
* Easy to clog
* Brittleness
* Drying out before use

## Option 3: ASA

[Bambu Lab Filament: ASA](https://bambulab.com/en-ca/filament/asa)

$38.99

Pros:
* Water resistant
* Heat resistant
* UV resistant
* Impact resistant
* Wear resistant

Cons:
* Easy to warp
* Pungent fumes

# Parts

List of the 3D printed parts:
* The top plate: 1 unit
* The middle plates: 5 units (if needed can be more)
* The base to fix the sensor mounting piece: 1 unit
* The wall (or pipe) mounting piece: 1 unit
* The sensor mounting piece: 1 unit
* The sensor protection chamber: 1 unit
* The box for additional electronics (optional): 1 unit
* The bottom cover for the optional box: 1 unit

List of other hardware parts:
* Three M4 rods with 12cm (size is for an assembling with 5 middle plates. Increase 2cm by each additional middle plate)
    * M4 = 0.1575 (inches) = 5/32
* Three M4 nuts
* Three washers suitable for M4 size

# Printing

* Everything prints fine with 0.3mm resolution, without supports.
* 30 to 40% infill for the wall mounting piece.


# Assembly

* There's a limit to how long an I2C cable can be. This limit is around 1m
* If we want the cable to be longer, need bus extenders (not required for this system)


