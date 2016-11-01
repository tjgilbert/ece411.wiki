**Goal:** Maximize power transfer while minimizing losses as heat.
* Transformers are ~40-50% efficent when driven by a square waver, and 70-90% efficent for a sine wave.
  * Taking a square wave output from the uC (upto 460kHz) through an op amp and filter out the highter order harmonics.
  * D-A converter
  * seperate osc.

Microcontrollers or op amps cannot source the current needed to drive the coil

**Type of driving circuitry:**
* MOSFET drivers: High input impedance, easy to drive. More affected by Miller effect at higher frequencies.

* Bipolar drivers:
  * Class A: Losses are up to 60%

  * Class AB:Better efficency

  * Bridge: Would give ±12V

We chose a 6.3uH coil for the Tx and 11.3uH coil for the Rx. These were chosen because...



Transmitter coil:

http://www.mouser.com/pdfDocs/Wurth-Going-Wireless-with-Magnetic-Shielding.pdf