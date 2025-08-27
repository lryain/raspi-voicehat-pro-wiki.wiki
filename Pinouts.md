# Pinouts

<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/raspi-wm8960-audio-hat-03_01.jpg" width="480" height="300" alt="button">
<br/>
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/raspi-wm8960-audio-hat-pinout-01.jpg" width="360" height="360" alt="button">


## Power

* 5.0V - Connected to power on the audio amp
* 3.3V - Connected to the STEMMA QT / Qwiic connector
* GND - Ground for everything

## Sound

<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/sound.png" width="380" height="240" alt="sound">
<br/>
GPIO #18, GPIO#19, GPIO #20, GPIO #21 - I2S Digital Audio.
<br/>

* Speakers - The two speaker connectors are located on the bottom in the middle, labeled Right and Left.
* Microphones - The two mics are in the middle of each side, labeled L Mic and R Mic.
* Headphones/Line Out - 3.5mm headphone jack located on the bottom right. Use any headphones or Line-Out to another audio system.
* On/Off Switch - Located towards the left in the middle of the board, switches audio on and off.
<br/>
Headphones output can be to a pair of headphones, a cable to another audio system, or use a 3.5mm jack to wire to the device of your choice.
<br/>

## Button

This pin has a 10K pullup to 3.3V so when the button is pressed, you will read a LOW voltage on this pin.
<br/>

* GPIO#17 - Button
<br/>
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/button.png" width="380" height="240" alt="button">
<br/>

## APA102(DotStar) LEDs

<br/>
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/led.png" width="380" height="240" alt="led">
<br/>
Three fully color RGB addressable LEDs can provide feedback or a light show. Uses DotStar protocol (not NeoPixel) so any microcomputer can easily control the lights.
<br/>

* GPIO #5 - DotStar LED data pin.
* GPIO #6 - Dotstar LED clock pin.

## I2C & PWM Connector

SCL, SDA - I2C data for the STEMMA QT / Qwiic / Grove connector. Can also [use with Grove sensors with an adapter cable](#). Great for quickly adding sensors or accessories with plug-and-play.
<br/>

* GPIO#12 - 3-pin JST digital or analog connector. Easily connect things like [WS2812](#) or [servos](#) using this 2mm connector. [You can also use a generic JST cable to connect to a breadboard.](#)
<br/>
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/stemma.png" width="380" height="240" alt="stemma">
<br/>

[Overview](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Overview) <<= Previous page ---------------------- || ---------------------- Next page =>> [Raspberry Pi Setup](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Raspberry%E2%80%90Pi%E2%80%90Setup)