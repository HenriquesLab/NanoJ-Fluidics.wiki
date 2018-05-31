# Peristaltic pumps to remove liquid #

We use the [Adafruit 12V peristaltic pump][pump] to remove liquid from the sample chamber. These are cost-effective and simple to adapt to our system.

## Electrical wiring to the controller ##

You might notice that the pumps are rated for 12V but the common power supply we recommend is 9V (since this is the rating of the lego motors). This is fine, it only means it will pump a bit slower (and more quietly). They are very fast for our purposes anyway.

To connect the pumps to a motor shield, simple solder a red cable to the positive lead of the pump and a black cable to the neutral lead. You can then connect the pump to the arduino as described in the [electronics section][wiring].

_In progress: picture of which connections are the positive and the negative will be provided soon_

## Fluidic connection to the sample chamber ##

_In progress: picture of which ports are the input and output to be added soon._

We use the [large internal diameter tubing][tubing] to connect the pump to both the chamber and to the liquid waste (usually just a glass beaker). It just so happens that the external diameter of the tubing fits snugly inside the silicone tubing of the peristaltic pump itself. To make it easier to insert the fluidic tubing to the silicone tubing, we cut the fluidic tubing so it is slightly beveled. You can then simply insert the fluidic tubing directly to the pump. The input tubing (the one that removes liquid from the sample) can be [threaded to the sample lid][threading] as with any other fluidic connection. The output tubing (the one that send the liquid to the waste) can be taped to the inside of a beaker or it can just be made long enough that it sits at the bottom of the beaker.

**Tip: You should label which port is the input and which port is the output on the pump. This will make it easier to reconnect the pump in future experiments.**

_In progress: picture of the pump with tubing going to the sample chamber and the waste to be added soon._

[pump]: https://www.adafruit.com/product/1150
[wiring]: Electronics-Hardware#installing-cables-on-the-shields
[tubing]: Labware-Home#tubing
[threading]: Labware-Home#fluidic-connections