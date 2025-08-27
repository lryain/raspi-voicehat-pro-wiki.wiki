# Pinouts: Your Guide to the Raspi VoiceHAT Pro Connections  

Below are key diagrams to help you visualize the HAT’s layout and pin functions—start here to get familiar with where everything lives!  

<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/raspi-wm8960-audio-hat-03_01.jpg" width="480" height="300" alt="Raspi VoiceHAT Pro Board Overview">  
<br/>  
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/raspi-wm8960-audio-hat-pinout-01.jpg" width="360" height="360" alt="Raspi VoiceHAT Pro Pinout Diagram">  


## 1. Power Connections: Keep Things Powered Up  
Every component on the HAT relies on these power pins—here’s what you need to know:  
- **5.0V**: Feeds power to the audio amplifier (critical for speaker output).  
- **3.3V**: Powers the STEMMA QT / Qwiic connector (for compatible sensors/accessories).  
- **GND**: The common ground for *all* parts of the HAT—ensures stable electrical flow.  


## 2. Sound Features: Microphones, Speakers, and More  
This HAT is built for audio—here’s how the sound-related parts work, plus the GPIO pins that control them:  

<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/sound.png" width="380" height="240" alt="Sound Component Diagram">  
<br/>  

### Key Sound GPIOs  
These pins use the **I2S digital audio protocol** (high-quality, low-latency audio):  
- GPIO #18  
- GPIO #19  
- GPIO #20  
- GPIO #21  

### Physical Audio Ports & Controls  
- **Speakers**: Two connectors on the *bottom middle* of the board (labeled “Right” and “Left”)—plug in compatible speakers here.  
- **Microphones**: Two mics, one on the middle of each side of the board (labeled “L Mic” and “R Mic”)—for stereo audio input.  
- **Headphones/Line Out**: A 3.5mm jack on the *bottom right*—use it for headphones, or connect to another audio system (like a speaker setup) via a 3.5mm cable.  
- **On/Off Switch**: Near the *middle left* of the board—toggles audio output on or off (simple way to mute without coding).  


## 3. Button: A Simple Trigger  
The HAT includes a physical button with a built-in 10K pullup resistor (wired to 3.3V). Here’s the breakdown:  
- When the button is **not pressed**: The pin reads a *HIGH* voltage.  
- When the button is **pressed**: The pin reads a *LOW* voltage (since it connects to ground).  

### Button GPIO  
- GPIO #17  

<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/button.png" width="380" height="240" alt="Button Connection Diagram">  
<br/>  


## 4. APA102 (DotStar) LEDs: Add Color Feedback  
Three full-color RGB LEDs are built into the HAT—perfect for status lights, animations, or fun visual effects. Important note: They use the **DotStar protocol** (not NeoPixel), so they’re easy to control with most microcomputers.  

<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/led.png" width="380" height="240" alt="DotStar LED Diagram">  
<br/>  

### LED GPIOs  
- GPIO #5: DotStar LED **data pin** (sends color/animation instructions).  
- GPIO #6: DotStar LED **clock pin** (synchronizes data transfer).  


## 5. I2C & PWM Connector: Expand Your Setup  
This section covers the HAT’s expansion ports—great for adding sensors, servos, or other accessories without messy wiring.  

<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/stemma.png" width="380" height="240" alt="STEMMA QT / PWM Connector Diagram">  
<br/>  

### I2C for Plug-and-Play Accessories  
- **SCL / SDA Pins**: These power the STEMMA QT / Qwiic / Grove connector—use it with compatible sensors (like temperature/humidity modules) or accessories. No soldering needed!  
  - Pro tip: If you have Grove sensors, use an adapter cable to connect them here.  

### PWM for Servos & WS2812 LEDs  
- **GPIO #12**: Controls the 3-pin JST connector (2mm size). Use this to connect:  
  - Servos (for motion projects).  
  - WS2812 LEDs (another popular RGB LED type).  
  - You can also use a generic JST cable to wire this connector to a breadboard for custom projects.

[Overview](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Overview) <<= Previous page ---------------------- || ---------------------- Next page =>> [Raspberry Pi Setup](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Raspberry%E2%80%90Pi%E2%80%90Setup)