The Lego pumps are controlled by an [Arduino][1] controller expanded with [Adafruit Motor Shields][2].

* Arduino are Open-Source hardware microcontrollers designed to be low-cost and user friendly to assemble.
* Shields are extensions that can be installed on Arduino's to add functionality. The Adafruit Motor Shield is designed to provide easy control of up to 4 DC motors, like those of the lego pump.

Several shields can be stacked together to keep expanding the capabilities of the Arduino. So, to control 8 pumps, 2 shields can be stacked on top of an Arduino.

The Arduino itself does not require any modification, but the Adafruit motor shield will require some minor soldering.

### Required equipment ###
1. Soldering iron
2. Solder
3. Scissors, clippers or any cutting device
4. Fine-tip Phillips head screwdriver

### Required material ###
1. An [Arduino Uno][3].
2. An [Adafruit Motor Shield][4] (with pre-soldered terminal blocks) for every 4 Lego pump.*
3. An [USB-B to USB-A cable][5].
5. A [9V, 1A power supply with a 2.1mm centre positive barrel jack][6] 
6. Male to female [jumper wires][7]. The longer the better.
7. Optional: If installing more than one shield (i.e., controlling more than 4 pumps), a set of [Shield Stacking Headers][8] is required for each additional shield.

_*Please note: If the motor shields do not come the terminal blocks pre-soldered, you will have to follow the instructions in the [Adafruit page][9] titled "Installing Terminal Blocks and more"._

#### Extra shopping ####

Since this list includes items that can be bought from Amazon, this is as good a place as any to remind you to also buy:
1. A [bag of rubber bands][10] to hold the syringes in place.
2. An [Adafruit peristaltic pump][11].

### Installation ###

Please follow the instructions on our [hardware][12] page, then follow the instructions on the [firmware][13] page.


  [1]: https://www.arduino.cc/
  [2]: https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/overview
  [3]: https://store.arduino.cc/usa/arduino-uno-rev3
  [4]: https://www.adafruit.com/product/1438
  [5]: https://www.amazon.co.uk/AmazonBasics-Male-B-Male-Cable-Feet/dp/B00NH13DV2/ref=sr_1_1?ie=UTF8&qid=1510770135&sr=8-1&keywords=usb-b%20to%20usb-a
  [6]: https://www.amazon.co.uk/Aukru-1000mA-Adapter-Charger-Arduino/dp/B017YW2FKY/ref=sr_1_1?ie=UTF8&qid=1510771408&sr=8-1&keywords=9v%201a%202.1mm
  [7]: https://www.amazon.co.uk/sourcingmap%C2%AE-Female-Jumper-Ribbon-Breadboard/dp/B01LZDZBAG/ref=sr_1_1?s=electronics&ie=UTF8&qid=1510842904&sr=1-1&keywords=50cm+male+female+jumper+wire
  [8]: https://www.adafruit.com/product/85
  [9]: https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/install-headers#installing-terminal-blocks-and-more
  [10]: https://www.amazon.co.uk/Pieces-Rubber-Storage-Office-Supplies/dp/B071XL9KLP/ref=sr_1_1_sspa?s=officeproduct&ie=UTF8&qid=1510951776&sr=1-1-spons&keywords=rubber%20bands&psc=1
  [11]: https://www.adafruit.com/product/1150
  [12]: Electronics-Hardware
  [13]: Electronics-Firmware
  