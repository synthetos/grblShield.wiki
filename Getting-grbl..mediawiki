= Downloading grbl  =

At the current time 0.8c is the official stable version.
The grbl hex files and sources are available here:&nbsp;[https://github.com/grbl/grbl]<br>
Look in the readme for the hex file.

= Supported Arduinos  =

Grbl + grblShield works on Arduinos running the atmega328p chip. That means it works on the Unos, the "newer" Duemilanove's with the 328 chips (not the 168s) and most Uno variants that use the standard Uno pinout configurations. We normally use standard Arduino Unos (SMT or 28-pin DIP variety), or the Seeeduino as in the grblShield Shapeoko bundle.

Grbl does not work on the old atmega168-based Arduinos, the Arduino Megas, or the ARM-based Dues. Some work is being done on grbl to make it will work on the Leonardo's but that's also not currently supported. Here are some other boards we know won't work:

*Arduino Mega - any version<br> 
*Lilypad - non-standard IO pinout 
*Arduino Nano, Mini and Stamp - non-standard IO pinouts 
*Arduino Fio 
*Any Arduino using an&nbsp;atmega168 chip - not enough room of the current grbl loads

= Getting grbl  =

We recommend the following methods for obtaining/programming a grbl onto the Arduino hardware. While ther are other ways to flash grbl onto an Arduino, these are the ONLY methods that we have found that work reliably enough to actually support. Any questions about other methods will be referred back to this list. 

#Purchase a Pre-Loaded Arduino Uno with the lastest version of grbl loaded. 
#Purchase a Pre-Loaded ATmega328p chip with the lastest verison of the grbl firmware. 
#Use AVR Studio 4 with an external AVR Programmer to flash grbl onto your Arduino. &nbsp;

Each of these methods have their advantages / dis-advantages as described below. &nbsp;If none of the methods appeal to you to load grbl onto your Arduino you can see Contraptor's loading grbl instructions [http://www.contraptor.org/grbl-gcode-interpreter here]. &nbsp;However this is unsupported and will not be responded to if posted in the forums. 
<br>

== Method 1 - Purchase a Pre-Loaded Arduino from Synthetos.com  ==

This is the easiest method to get your grblShield up and running out of box. &nbsp;Synthetos recommends this method for users that are new to microcontroller development, the Arduino world in general or just what something to work without any problems.&nbsp; 

''You can get your pre-loaded Arduino'' [https://www.synthetos.com/webstore here]. 

'''PROS:''' 

*Cheaper than purchasing an external AVR programmer. 
*Works out of box. 
*grblShield and Arduino has been tested at Synthetos&nbsp;

'''CONS:''' 

*Unable to update grbl to future firmware releases without the purchase of an external programmer.<br>

<br>

== Method 2 - Purchase a Pre-Loaded ATmega328p from Synthetos.com &nbsp;  ==

This is not as easy as Method 1. &nbsp;However its the next best solution for individuals that do not want to have to purchase another Arduino and have experience in pulling DIP ([http://en.wikipedia.org/wiki/Dual_in-line_package dual inline pins]). 

''You can get your pre-loaded ATmega328p'' [https://www.synthetos.com/webstore here]. 

'''PROS:''' 

*Cheaper than purchasing an external AVR programmer. 
*Cheaper than buying a whole Arduino if you already have one. 
*Arduino's processor (ATmega328p) has been pre-loaded with grbl.<br>

'''CONS:''' 

*This method only works on Arduino's that do not have SMD (surface mount) ATmega328p's. &nbsp;

<br>

== Method 3 - Use AVR Studio 4 to load grbl onto your Arduino. &nbsp;  ==

This is the most "involved" way to load grbl onto your Arduino, but also the most flexible. This method requires that you have access to a Windows based machine (or a Windows VM), download AVR Studio 4 and have access to an AVRISPMKII programmer. If any of the above mentioned requirements seem unknown to you you might want to use method 1 or 2 instead. &nbsp; 

''Method 3 instructions can be found:'' [http://www.synthetos.com/wiki/index.php?title=GrblShield-Loading-Method3 here]. 

'''PROS: &nbsp;''' 

*Able to update grbl to future firmware versions as many times as needed / you like. 
*You can use any version of the Arduino UNO to load grbl onto.<br>

'''CONS: &nbsp;''' 

*Requires the use of Windows. 
*Requires registration at AVR to download AVR Studio 4. 
*Requires the purchase of an [http://www.mouser.com/Search/ProductDetail.aspx?qs=sGAEpiMZZMsaJrqdZ%252b6EWyua%252bG%2FwcOQP26MNKN%252bCIDE%3D AVRISP mkII]. ($33.75) 
*YOU have to walk through the loading steps to load grbl. 
*If you click any wrong settings in AVR Studio (fuse sections) you can brick your Arduino.'''<br>'''