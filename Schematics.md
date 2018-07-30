# The list of parts used:
* Raspberry Pi 3 Model B+ with Raspbian Operating system ([RASPBIAN STRETCH with desktop](https://www.raspberrypi.org/downloads/raspbian/)), rel. 2018-06-27
* and three thingies from the "Basic Learning Kit for Raspberry Pi" (such as [this one](https://www.amazon.com/Basic-Learning-Raspberry-Beginner-Starter/dp/B0161JWS94)):
* * an Analog to Digital Converter [PCF8591 YL-40 AD DA](https://brainfyre.wordpress.com/2012/10/25/pcf8591-yl-40-ad-da-module-review/)
* * a Temperature sensor [LM35DZ](http://cdn-reichelt.de/documents/datenblatt/A200/DS_LM_35.pdf)
* * an active buzzer (no idea what kind of model it is, seems [generic enough](https://www.14core.com/wiring-the-passive-active-buzzer-with-raspberry-pi/))
* and some other minor stuff: an NPN transistor (I used [BC546B](https://www.onsemi.com/pub/Collateral/BC546-D.PDF) just because it was lying around) with a 22 kOhm resistor attached to its Gate; a 220 ohm resistor to attach an LED; and a [Breadboard](https://thepihut.com/blogs/raspberry-pi-tutorials/27968772-turning-on-an-led-with-your-raspberry-pis-gpio-pins) to bind them all.

# Connections
Here's a [Fritzing](fritzing.org) diagram of the connected parts:
![Fritzing diagram](https://github.com/ausrius/raspberry_temperature_alarm/blob/master/temperature_alarm_bb.jpg)

All you need now is to [install the Software](https://github.com/ausrius/raspberry_temperature_alarm/wiki/Software) and run it.
