The PCB is designed to have a set of mirrored pins for _flipping_ it. Useful if you have a camera or a directional antenna. Also, since you could connect more sensors, you can have those looking in any direction:

![image](https://user-images.githubusercontent.com/1091420/220392466-2423b496-cf47-4725-9156-30f054ed3915.png)

For controlling the power (ESP32 and NRF) check the following solder pads (by default the ESP32 is powered by 5V and the NRF by 3.3V):

![image](https://user-images.githubusercontent.com/1091420/220392643-cbfcf55d-b43a-46e8-8577-6fc2b0642dcd.png)

There is prototyping sections for 3 pin sensors. Since this sensors can have any pin ordering, be careful when plugging them on the right position:

![image](https://user-images.githubusercontent.com/1091420/220393104-cf95a437-c0b5-416b-9683-f42ba3f72614.png)

## Version 2

The same concepts apply on the version 2 with the exception that there is no prototyping area and each module is connected to their corresponding opposite side:

<img src='https://github.com/eried/flipperzero-mayhem/assets/1091420/0b4ae731-540d-4474-943d-3bd4dc491c87' width='450'>

# Complete pinout

For a complete description of the pins, check the first steps on [how to make your DIY version](https://github.com/eried/flipperzero-mayhem/wiki/DIY-module) of the board.