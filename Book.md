Book is a physical artefact which has embedded technology inside it. This wiki covers the requirements and design of the book which should help you to reproduce it. Follow [this](https://www.youtube.com/watch?v=oW9cYSuNRoU) tutorial to hollow out a book.

The embedded technology in the book is controlled by [RaspBerry Pi Zero](https://www.raspberrypi.org/products/pi-zero/). Following sections give a detailed description of each function.


# Controls
The functions on the Pi are controlled using Tactile buttons connected to [GPIO pins]((https://github.com/jawrainey/acr/blob/master/client/client.py#L173-L201))