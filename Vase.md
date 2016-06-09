The vase mainly consists a cylinder glass vase and vertical lift.
The embedded technology in the Vase is controlled by [RaspBerry Pi 2](https://www.raspberrypi.org/products/pi-zero/). Following sections give a description of each part.


# Controls
The functions on the Pi are controlled using tactile buttons connected to [GPIO pins](https://github.com/jawrainey/acr/blob/master/client/client.py#L23-L27).

# Power
For powering the Pi and other components, we used a 12V 3A external power supply and chip for getting it down to 5 volts. We went with 12V one, because we needed to power the stepper motor.

# Motor control
We used Nema 17 stepper motor and 8 mm lead screw with nut for the vertical lift. Platform was fixed my laser cutting a track.

![Nema17](https://images-na.ssl-images-amazon.com/images/I/719XXg6TWsL._SL1050_.jpg)
For running our stepper motor we used an [Easy Driver](http://www.schmalzhaus.com/EasyDriver/) controller.

# Microphone
Because Raspberry Pi 2 does not have a line in plug, we had do use an [USB microphone](https://www.amazon.co.uk/gp/product/B016UI2AQ2/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1).

# Speakers
We used the same speakers in the vase as in the book - 2 small [8 ohm speakers](https://www.adafruit.com/products/1891) + [stereo amplifier](https://www.adafruit.com/product/987).

# Notifications
Notifications were done using addressable RGB lead strip which could be programmed. We used [WS2801](https://www.amazon.co.uk/ws2801-digital-strings-Addressable-non-waterproof/dp/B00C3ZTC0E/ref=sr_1_4?ie=UTF8&qid=1465442898&sr=8-4&keywords=ws2801) chip ones, but WS2812 or WS2811 would work as well.


