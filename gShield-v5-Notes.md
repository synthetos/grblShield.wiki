## Differences Between the v4 and v5
There are almost no differences between the v4 and v5 gShield. The v5 provides some additional options for selecting logic power for compatibility with a large array of Arduinos and Arduino clones. This does not affect the motor power, which is the same on all gShield versions (v1 - v5).

##v5 Logic Power Jumper Options
The v5 is compatible with R3 Unos and other R3 Arduinos, including the Arduino Due. Most Arduinos shipped in the last year or so are R3s, and look something like this:

![Arduino R3 Pinout](http://www.adafruit.com/adablog/wp-content/uploads/2012/05/ArduinoUno_R3_Pinouts_600.png)

You can tell if you have an R3 pinout if the power connector (bottom left) has all 10 pins. If this is true you don't need to change anything.

Earlier revisions (R2) have 8 pin power connectors. In this case the gShield has 2 pins hanging in mid-air. This is OK. See "3.3v Power", below. If you have an R3. If you have an older Arduino or a clone you may need to change the logic power jumper.

![gShield v5 power section](http://farm8.staticflickr.com/7358/10699530743_eb69873b10_h.jpg)

The power selection section is the J11 jumper right under the left-most motor connector in the picture above. The power section has 3 positions:

* Left Position (Factory jumper position) - connects to IOREF
* Middle Position - connects to 3.3 volts
* Right Position - connects to 5 volts


###Left Position - IOREF (Factory jumper position)
In the factory shipped position shown above the board power is provided from the IOREF pin of the Arduino. This is what you want if the Arduino has an R3 pinout


###Middle Position - 3.3 volts

###Right Position - 5 volts