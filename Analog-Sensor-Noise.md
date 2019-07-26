### Are your sensors drifting all over the place?

### Is the ArmPot driving you insane?

### Here's how to fix it!

What you will need:
* 1x ~.1 μF (micro Farad) capacitor
* 2x Male/female 3-pin headers with 0.1 in pitch
* Solder
* Soldering Iron
* More board

### How to fix it:

Your noise is probably coming from a high-current AC line running near to an analog signal line.
It can be fixed by putting a [filter capacitor](http://www.learningaboutelectronics.com/Articles/Filter-capacitor.php) in the circuit, between the line carrying the noisy signal and ground.  Below is the circuit diagram for the filter.
![Noise Rejection Circuit Diagram](https://i.imgur.com/86feT9W.png)