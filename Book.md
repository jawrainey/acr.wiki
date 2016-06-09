Book is a physical artefact which has embedded technology inside it. This wiki covers the requirements and design of the book which should help you to reproduce it. Follow [this](https://www.youtube.com/watch?v=oW9cYSuNRoU) tutorial to hollow out a book.

The embedded technology in the book is controlled by [RaspBerry Pi Zero](https://www.raspberrypi.org/products/pi-zero/). Following sections give a detailed description of each function.


# Controls
The functions on the Pi are controlled using tactile buttons connected to [GPIO pins](https://github.com/jawrainey/acr/blob/master/client/client.py#L23-L27).

# Power
For powering the Pi and other components, we used [10,000mAh](https://www.amazon.co.uk/gp/product/B00LRK8JDC/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1) portable battery. You can probably get a way with a smaller battery.

# Microphone
Because Raspberry Pi Zero does not have a line in plug, we had do use an [USB microphone](https://www.amazon.co.uk/gp/product/B016UI2AQ2/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1). This required us to attach a small USB hub to the Pi Zero.

# Speakers
In order to get audio working on Pi Zero we used a [Phat Dac](https://shop.pimoroni.com/products/phat-dac). Because of the size constraints we could use ready made speaker and went with used a small [8 ohm speaker](https://www.adafruit.com/products/1891) + [mono amplifier](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp).

# Notifications
Notifications were done using addressable RGB lead strip which could be programmed. We used [WS2801](https://www.amazon.co.uk/ws2801-digital-strings-Addressable-non-waterproof/dp/B00C3ZTC0E/ref=sr_1_4?ie=UTF8&qid=1465442898&sr=8-4&keywords=ws2801) chip ones, but WS2812 or WS2811 would work as well.



