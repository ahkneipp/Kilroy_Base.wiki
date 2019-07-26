### Are your sensors drifting all over the place?

### Is the ArmPot driving you insane?

### Here's how to fix it!

What you will need:
* 1x ~.1 μF (micro Farad) [capacitor](https://www.digikey.com/product-detail/en/vishay-bc-components/D103Z25Z5VF63L6R/BC5115-ND/2832593)
* 2x [Male](https://www.digikey.com/product-detail/en/wurth-electronics-inc/61300311121/732-5316-ND/4846825)/[female](https://www.digikey.com/product-detail/en/harwin-inc/M20-7820346/952-1784-ND/3727753) 3-pin headers with 0.1 in pitch
* Solder
* Soldering Iron
* More board

### How to fix it:

Your noise is probably coming from a high-current AC line running near to an analog signal line.
It can be fixed by putting a [filter capacitor](http://www.learningaboutelectronics.com/Articles/Filter-capacitor.php) in the circuit, between the line carrying the noisy signal and ground.  Below is the circuit diagram for the filter.
![Noise Rejection Circuit Diagram](https://i.imgur.com/86feT9W.png)