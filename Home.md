Welcome to the raspi-voicehat-pro-wiki wiki!

[中文入口](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Overview%E2%80%90CN)

# Raspberry Pi WM8960 Audio HAT: Equip Your Raspberry Pi with a "Super-Sensitive Audio System"  
Your Raspberry Pi is already a fantastic electronic "brain"—now, add the Raspberry Pi WM8960 Audio HAT (Voice Hat), and it will instantly unlock two key capabilities: **sound localization** and **clear audio output**! It comes with dual microphones and dual 1W speaker interfaces, and leverages the high-quality WM8960 I2S codec to deliver top-tier audio performance. It is fully compatible with Raspberry Pi models from Pi Zero to Pi 5 (excluding the very first-generation "vintage" model—you can choose it with confidence, as compatibility is guaranteed)!  


## [Demo Video](【Here’s the improved version of the Raspi audio hat you’ve been looking for!】 https://www.bilibili.com/video/BV1e5eyznEhV/?share_source=copy_web&vd_source=51c54696e003099105eda7cf3b303063) 
  
<br/>
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/raspi-wm8960-audio-hat-01.jpg" width="360" height="360" alt="Raspberry Pi Audio HAT Diagram">

When the Raspberry Pi meets this professional audio HAT based on the WM8960 chip, creative development sparks fly instantly! Designed specifically for developers pursuing an exceptional voice interaction experience, this isn’t just an expansion board—it’s the core tool that makes the Raspberry Pi "sharp-eared and articulate," elevating your projects from "able to produce sound" to "capable of conversation."  

## Core Features  
- Powered by the WM8960 codec, it relies on I2S digital audio for both input and output, ensuring rock-solid audio quality.  
- Dual analog microphones with professional differential wiring (left + right channels) for clean stereo audio capture.  
- Dual 1W speaker interfaces for loud and clear sound output.  
- 3.5mm stereo headphone/line-out port for easy connection to headphones or external speakers.  
- Compatible with all Raspberry Pi models featuring a 2×20 pin header—maximum compatibility guaranteed.  
 
<br/>
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/raspi-wm8960-audio-hat-03-kit.jpg" width="360" height="360" alt="Raspberry Pi Audio HAT Kit">

## I. Three Core Advantages: Redefining the Audio Development Experience  
### 1. Differential Microphone Design: Localize Sound and Capture Every Nuance Clearly  
Say goodbye to the noisy interference of single-ended microphones. The HAT adopts a professional-grade differential microphone design, paired with the WM8960’s high-performance 24-bit Σ-Δ ADC (Analog-to-Digital Converter). In terms of key parameters:  
- Its ADC signal-to-noise ratio (A-weighted) reaches 94dB.  
- Sampling rates cover 8kHz, 11.025kHz, 12kHz, 16kHz, 22.05kHz, 24kHz, 32kHz, 44.1kHz, and 48kHz, meeting audio capture needs across various scenarios.  
- At 3.3V power supply and 48kHz sampling rate, the total harmonic distortion (THD) is as low as -82dB, ensuring accurate and pure captured audio signals.  

With dual microphones, the HAT not only accurately captures voice commands in noisy environments and detailed stereo recordings but also enables basic sound localization—helping the Raspberry Pi "hear" more accurately and in stereo. It also features an on-board microphone gain adjustment knob, allowing real-time adaptation to volume levels in different scenarios for flexible usability.  


### 2. Integrated 1W Stereo Amplifier: Clear Audio Output for a One-Stop Audio Loop  
No need for an external power amplifier module—the HAT has a built-in stereo Class-D speaker driver from the WM8960. When powered by 5V, each channel can deliver 1W of power to an 8Ω load, with an efficiency of up to 87%. Its Power Supply Rejection Ratio (PSRR) reaches 70dB@217Hz, effectively isolating power supply noise to ensure clear and stable audio output. The chip supports direct driving of 4Ω/8Ω speakers, greatly enhancing ease of use.  

From voice capture and WM8960 chip processing to real-time audio playback, a single connection to the Raspberry Pi builds a complete "listen-think-speak" loop. Developing a voice assistant or smart speaker prototype? No more tedious wiring! Additionally, a 3.5mm stereo headphone/line-out port is reserved for easy connection to headphones or speakers, meeting audio output needs in multiple scenarios.  


### 3. Plug-and-Play, Seamless Compatibility with the Raspberry Pi Ecosystem  
Tailored for Raspberry Pi models like 4B/5, it connects perfectly to the GPIO via the I2S digital audio interface and supports the official Raspberry Pi OS as well as mainstream Linux distributions. The WM8960 supports master/slave mode switching and is compatible with multiple audio formats (I2S, left-aligned, right-aligned, DSP mode), allowing flexible matching with Raspberry Pi logic.  

Comprehensive supporting resources are provided, including detailed driver installation guides and Python/C development examples (covering ADC/DAC configuration and volume control code). Even beginners can get started quickly, turning the Raspberry Pi into a professional voice interaction development platform in an instant.  


## II. Hidden "Easter Egg" Features: Unlimited Expansion  
No space on the PCB is wasted—we’ve packed in extra useful components:  
- **Physical Buttons**: Customizable functions such as mode switching and voice assistant activation, adapting to diverse interaction scenarios.  
- **Three DotStar RGB LEDs**: Perfect for lighting feedback or rainbow light effects, combining aesthetics with practicality.  
- **STEMMA QT Interface**: Plug-and-play compatibility with I2C sensors, OLED screens, etc., expanding sensory capabilities.  
- **3-Pin JST STEMMA Interface**: Easily connects to NeoPixel light strips, relays, servos, and other larger accessories to enrich your creative projects.  


## III. Unlock Countless Development Possibilities—No Limits to Creativity  
- **Smart Voice Assistants**: Combine with AI algorithms and leverage the WM8960’s low-noise recording to build a custom wake word system.  
- **High-Quality Recording Devices**: Stereo capture plus the chip’s built-in high-pass filter meets needs for podcasts and on-site recording.  
- **Portable Audio Terminals**: Integrated amplifier and microphones make it suitable for outdoor devices and smart homes; its low power consumption (2.7V-3.6V for analog, 1.71V-3.6V for digital) makes it ideal for mobile scenarios.  
- **Education and Research**: Provides a low-cost platform for voice signal processing and acoustic analysis, with experiments achievable using the chip’s ALC (Automatic Level Control) and noise gate functions.  


## IV. Easy to Use for Beginners—No Stress Getting Started  
No assembly required! Simply plug it onto the Pi’s pin header, run an installation script to configure the microphone and speaker drivers, and you’re all set. After that, the Pi will have stereo input and output capabilities—recognizing the device in software is just like using a regular speaker/microphone, making music playback and recording super simple. Want to stack other expansion boards? Install a 2×20 stacking header to extend the interfaces directly—even multi-layer expansion is hassle-free!  

From smart homes to robot interaction, from voice control to audio analysis—this WM8960 Audio HAT lets your Raspberry Pi "hear" the world and "speak" your creativity. With professional-grade audio performance, it empowers every idea to "make its voice heard"!

<div style="text-align: right; margin-top: 1em;">
  &nbsp;&nbsp;&nbsp;Next page =>> <a href="https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Pinouts">Pinouts</a>
</div>