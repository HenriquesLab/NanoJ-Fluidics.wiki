### Installing the firmware ###

Once all shields are soldered and stacked onto the Arduino, [the firmware][12] needs to be installed. To do this:

1. Install the [Arduino IDE][13]
2. Download and decompress [the firmware][12]
3. Start the Arduino IDE and open .ino file provided in the above download
4. Upload the firmware using the instructions called ["Upload a program"][15] on the Arduino website.

### Sending commands ###

Once the firmware is installed, the controllers are fully installed. They can now be either controlled using the NanoJ-Fluidics Graphical User Interface, or they can be controlled directly using the serial commands described below.

* g = Get status of all pumps
* a = stop all pumps
* p = get number of pumps
* axxy = stop pump xxy
* sxxynnn = for pump xxy set speed nnn
* rxxydttttt = start pump xxy in direction d for ttttt seconds

The commands use the notation:

* d = 1 is forward , d = 2 is backwards
* xx = shield address {Min : 01 ; Max : 32}
* y = motor at the pump address {Min : 1 ; Max : 4}
* nnn = speed {Min : 000; Max : 255}
* ttttt = duration in seconds {Min : 00001; Max : 99999}


  [1]: https://www.arduino.cc/
  [2]: https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/overview
  [3]: https://store.arduino.cc/usa/arduino-uno-rev3
  [4]: https://www.adafruit.com/product/1438
  [5]: https://www.amazon.co.uk/AmazonBasics-Male-B-Male-Cable-Feet/dp/B00NH13DV2/ref=sr_1_1?ie=UTF8&qid=1510770135&sr=8-1&keywords=usb-b%20to%20usb-a
  [6]: https://www.amazon.co.uk/Aukru-1000mA-Adapter-Charger-Arduino/dp/B017YW2FKY/ref=sr_1_1?ie=UTF8&qid=1510771408&sr=8-1&keywords=9v%201a%202.1mm
  [7]: https://www.amazon.co.uk/Aukru-Male-Female-Jumper-Arduino-Raspberry/dp/B00MWMEIF2/ref=sr_1_3?ie=UTF8&qid=1510777859&sr=8-3&keywords=male%20female%20jumper%20wires
  [8]: https://www.adafruit.com/product/85
  [10]: https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/install-headers
  [11]: https://learn.adafruit.com/adafruit-motor-shield-v2-for-arduino/stacking-shields
  [12]: https://github.com/HenriquesLab/NanoJ-Fluidics/raw/master/Files/DCPumpController.rar
  [13]: https://www.arduino.cc/en/Main/Software
  [15]: https://www.arduino.cc/en/Main/Howto
  