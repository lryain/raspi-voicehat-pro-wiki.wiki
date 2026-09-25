# Installation

## Audio setup

First, make sure I2C support is enabled on your Pi — see the previous page (Blinka setup) for instructions.

## Install the Voice HAT driver and software

Make sure the Voice HAT is plugged into the Pi and I2C is enabled.

Run:

```bash
sudo i2cdetect -y 1
```

If the output shows an entry at address `0x1a`, the hardware has been detected. If related software was already installed previously, the address may appear as `UU`.

(placeholder image: adafruit_products_image.png)

Note: You should confirm your Raspberry Pi OS/kernel version first. You can run:

```bash
uname -a
```

Important: Check your kernel version with dmesg. For example:

```bash
dmesg | grep "Linux version"
# Example output:
# [    0.000000] Linux version 5.15.74-v8+ (dom@buildbot) ... #1595 SMP PREEMPT Wed Oct 26 11:07:24 BST 2022
```

Use your kernel version to pick the matching driver branch. In the example above the kernel major version is `5.15`, so check out the corresponding git branch `-b v5.15`.

Clone the driver repo (example):

```bash
cd ~
sudo apt-get install -y git wget
git clone https://github.com/lryain/raspi-voicehat-pro
cd raspi-voicehat-pro
# switch to a branch that matches your kernel, e.g. v5.15
git checkout v5.15
sudo ./install.sh
sudo reboot
```

After installation you should see messages similar to the screenshot below.

(placeholder image: adafruit_products_Screenshot_2025-05-05_at_5.56.09_PM.png)

Finally, reboot the Pi:

```bash
sudo reboot
```

## Verify the sound card was detected

After reboot, list all sound cards with:

```bash
sudo aplay -l
```

In the output you should see the target sound card listed at the end — note the card number (Card X / device number).

Note:
- On some Raspberry Pi models such as Zero, 2 or 3 (which have a single HDMI), the card index may be `Card 2` instead of `Card 3`. Adjust subsequent commands to use your actual card number.
- If your card index differs from the screenshots, write down the actual index; you will need it in later steps.

### Adjusting volume with alsamixer

You can use `alsamixer` to set the capture/playback levels. Run `alsamixer`, press `F6` (or `s`) to select the target sound card, and use the arrow keys to adjust volume.

A typical setting is around 60% volume — loud enough without distortion.

## Headphone / speaker test

First, make sure the **Audio On/Off switch** on the HAT is set to **ON**.

Plug headphones into the 3.5 mm jack or connect speakers to the speaker outputs. Then run:

```bash
speaker-test -c2
```

You should hear white noise from the headphones/speakers. If you hear no sound, you may need to change the `-c` parameter (or specify the device) to match your card number.

Reminder: if there is no sound, first check the hardware audio switch is ON.

## Microphone test

The HAT has two microphones. To test them, we recommend using headphones (not speakers) to avoid feedback.

Run the loopback test with the appropriate hardware device index (replace `3` with your card number if different):

```bash
sudo arecord -f cd -D hw:3 | aplay -D hw:3
```

If your card index is not `3`, replace both `-D hw:3` occurrences with your actual card index (for example `-D hw:2`).

Now gently rub one microphone or speak near it — you should hear the live input through the headphones.

(placeholder image: adafruit_products_image.png)

Stop the test with `Ctrl+C`.

## Stereo record & playback test

Run the following one-liner to record a short stereo file and play it back:

```bash
cd ~
arecord -c2 -r 44100 -f S32_LE -d 6 -t wav -vv -V stereo test4432.wav && aplay test4432.wav
```

If you hear the recorded audio, your audio subsystem is working correctly.

## Install Python audio libraries

The microphones and voice card appear as Linux system devices and can be used from Python like any other audio device. To process audio in Python, you can use `PyAudio`.

Install the required packages:

```bash
sudo apt-get install libportaudio2 portaudio19-dev
sudo pip3 install pyaudio
```

## Python audio example

Below is a simple test script that lists input devices and records a 10-second clip. When running, choose the device named `seeed-2mic-voicecard` (or the equivalent name on your system).

Create a file named `audiotest.py` and paste the following code:

```python
import pyaudio
import wave

# Audio parameters
FORMAT = pyaudio.paInt16       # 16-bit PCM
CHANNELS = 1                   # mono
BITRATE = 44100                # sample rate
CHUNK_SIZE = 512               # frames per buffer
RECORDING_LENGTH = 10          # seconds
WAVE_OUTPUT_FILENAME = "myrecording.wav"

# Initialize PyAudio
audio = pyaudio.PyAudio()

# List available input devices
info = audio.get_host_api_info_by_index(0)
numdevices = info.get('deviceCount')
for i in range(0, numdevices):
    if (audio.get_device_info_by_host_api_device_index(0, i).get('maxInputChannels')) > 0:
        print(f"Input device ID {i} - {audio.get_device_info_by_host_api_device_index(0, i).get('name')}")

# Select an input device
print("Please enter the input device ID to use:")
device_id = int(input())
print(f"Recording using input device ID {device_id}...")

# Open stream and record
stream = audio.open(
    format=FORMAT,
    channels=CHANNELS,
    rate=BITRATE,
    input=True,
    input_device_index=device_id,
    frames_per_buffer=CHUNK_SIZE
)

frames = []
for _ in range(int(BITRATE / CHUNK_SIZE * RECORDING_LENGTH)):
    data = stream.read(CHUNK_SIZE)
    frames.append(data)

# Stop and close stream
stream.stop_stream()
stream.close()
audio.terminate()

# Save to WAV
waveFile = wave.open(WAVE_OUTPUT_FILENAME, 'wb')
waveFile.setnchannels(CHANNELS)
waveFile.setsampwidth(audio.get_sample_size(FORMAT))
waveFile.setframerate(BITRATE)
waveFile.writeframes(b''.join(frames))
waveFile.close()
```

### Run the script

Execute:

```bash
sudo python3 audiotest.py
```

After recording finishes, play back the generated WAV file with your preferred player (e.g. `aplay myrecording.wav`) to verify the recording.
