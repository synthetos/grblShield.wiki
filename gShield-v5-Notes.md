![gShield v5 power section](http://farm8.staticflickr.com/7358/10699530743_eb69873b10_h.jpg)

##v5 Logic Power Options

The power selection section is the J11 jumper right under the left-most motor connector in the picture above. The power section has 3 positions:

* Left Position (Factory jumper position) - connects to IOREF
* Middle Position - connects to 3.3 volts
* Right Position - connects to 5 volts

###Setting Voltage Position
In most cases you will not need to change anything. R3 Unos and other Arduinos, including the Due work "out of the box". If you have an older Arduino or a clone you might need to change the jumper.

* **Left Position (Factory jumper position)** In the factory shipped position shown above the board power is provided from the IOREF pin of the Arduino. This is what you want if the Arduino has an R3 pinout:
![Arduino R3 Pinout](http://www.adafruit.com/adablog/wp-content/uploads/2012/05/ArduinoUno_R3_Pinouts_600.png)

You can tell if you have an R3 pinout if the power connector has all 10 pins. Earlier revisions (R2) have 8 pin power connectors. In this case the gShield has 2 pins hanging in mid-air. THis is OK. See "3.3v Power", below
