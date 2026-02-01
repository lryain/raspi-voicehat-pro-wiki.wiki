# 安装

参考视频：https://www.bilibili.com/video/BV1gyq3BkEcx/

## 重要提示
由于树莓派系统不断更新且频次较高，驱动对最新系统的支持总是滞后的，所以为了稳定减少bug，请尽量选择legcy系统安装测试！
目前已知的问题：
如果您使用pi zero系列，请不要使用最新的树莓派系统，尽量选择legcy的版本，否者会出现编译问题！
其它版本如出现编译问题，也可以采取同样的策略！

## 安装语音声卡驱动

请确保你已插上了 VoiceHat 扩展板，并且也已启用 I2C 支持！

运行以下命令：

```bash
sudo i2cdetect -y 1
```

如果输出结果中在 1A 地址下有对应条目，说明硬件已识别到该声卡。若你已提前安装过相关软件，该地址也可能显示为 UU。
（此处应有图片：adafruit_products_image.png）

Note: You need confirm your raspberry pi's os version, you can: uname -a to see it!

重要：确定你的树莓派系统内核版本： dmesg | grep "Linux version" 输出： [ 0.000000] Linux version 5.15.74-v8+ (dom@buildbot) (aarch64-linux-gnu-gcc-8 (Ubuntu/Linaro 8.4.0-3ubuntu1) 8.4.0, GNU ld (GNU Binutils for Ubuntu) 2.34) #1595 SMP PREEMPT Wed Oct 26 11:07:24 BST 2022

然后根据版本号，检出对应的驱动，这里的linux版本号为：5.15，那么你应该指定git分支：-b v5.15

```bash
git clone -b v5.15 https://github.com/lryain/raspi-voicehat-pro
```

完整的命令如下：

```bash
cd ~
sudo apt-get install -y git wget
git clone https://github.com/HinTak/seeed-voicecard
cd seeed-voicecard
git checkout v5.15
sudo ./install.sh
sudo reboot
```

安装完成后，你应看到类似如下的提示信息：
（此处应有图片：adafruit_products_Screenshot_2025-05-05_at_5.56.09 PM.png）

最后执行重启命令：

```bash
sudo reboot
```

## 检查声卡是否识别成功

重启后，运行以下命令列出所有声卡：

```bash
sudo aplay -l
```

在输出结果的末尾，你应能看到目标声卡的信息，记住你的声卡编号。

注意：对于树莓派 Zero、2 或 3 等型号，由于仅配备单个 HDMI 接口，声卡编号可能为“Card 2”而非“Card 3”。后续部分命令需根据实际编号调整。若你的声卡编号与上述图片不符，请记录下实际编号，后续步骤会用到。

你可以使用 alsamixer 工具调节音量：

运行 alsamixer 后，按 F6 或 s 键选择目标声卡，再通过方向键调整音量。

通常将音量调至 60% 左右即可，既能保证足够响度，又可避免失真。

## 耳机/扬声器测试

首先请确保“音频开关（Audio On/Off Switch）”已拨至 ON 位置！

将耳机插入 3.5mm 接口，或在扬声器接口连接扬声器，然后运行以下命令：

```bash
speaker-test -c2
```

此时你应能从耳机/扬声器中听到白噪音。若未听到声音，可能需要修改 -c 参数后的数字（即声卡编号），使其与你的实际声卡编号匹配。

再次提醒：若没有声音，请先确认音频开关是否已开启！

## 麦克风测试

该扩展板配备两个麦克风，接下来我们测试其功能是否正常。建议使用耳机进行此测试（而非扬声器），避免扬声器播放的声音被麦克风拾取，产生刺耳的反馈噪音。

运行以下命令：

```bash
sudo arecord -f cd -Dhw:3 | aplay -Dhw:3
```

若你的声卡编号不是“3”，请将两处 -Dhw: 后的数字替换为实际的声卡编号（例如声卡编号为 2，则改为 -Dhw:2）。

之后，你可以轻轻摩擦其中一个麦克风，或对着麦克风说话——此时应能从耳机中听到对应的回声！
（此处应有图片：adafruit_products_image.png）

测试完成后，按 Control + C 终止命令。

## 立体声录音和回放测试

```bash
cd ~
arecord -c2 -r 44100 -f S32_LE -d 6 -t wav -vv -V streo test4432.wav && aplay test4432.wav
```
对着麦克风讲话或者播放音频持续6秒，然后自动播放录音！

至此，你的音频子系统已完全测试通过！

## 安装 Python 音频库

麦克风和语音声卡均作为 Linux 系统级设备运行，因此在 Python 中使用时，操作方式与其他系统级音频设备一致。若需在 Python 中处理音频，可使用 PyAudio 库。

运行以下命令安装 PyAudio 及其依赖项：

```bash
sudo apt-get install libportaudio2 portaudio19-dev
sudo pip3 install pyaudio
```

## Python 音频功能使用示例

以下是一个基础测试脚本，可枚举系统中的音频设备，并录制一段 10 秒的音频。运行时，请选择名为“seeed-2mic-voicecard”的设备。
（此处应有图片：adafruit_products_Screen_Shot_2021-11-19_at_4.38.16_PM.png）

### 步骤 1：创建脚本文件

将以下代码复制粘贴到一个名为 audiotest.py 的文件中：

```python
import pyaudio
import wave

# 音频参数配置
FORMAT = pyaudio.paInt16       # 音频格式（16位整数）
CHANNELS = 1                   # 声道数（1 = 单声道）
BITRATE = 44100                # 音频采样率（44.1kHz，标准CD音质）
CHUNK_SIZE = 512               # 每次读取的音频数据块大小
RECORDING_LENGTH = 10          # 录制时长（单位：秒）
WAVE_OUTPUT_FILENAME = "myrecording.wav"  # 输出音频文件名

# 初始化PyAudio
audio = pyaudio.PyAudio()

# 枚举系统中的输入音频设备
info = audio.get_host_api_info_by_index(0)
numdevices = info.get('deviceCount')
for i in range(0, numdevices):
    # 筛选出支持输入的设备
    if (audio.get_device_info_by_host_api_device_index(0, i).get('maxInputChannels')) > 0:
        print(f"输入设备 ID {i} - {audio.get_device_info_by_host_api_device_index(0, i).get('name')}")

# 选择要使用的输入设备
print("请选择要使用的输入设备 ID：")
device_id = int(input())  # 输入设备ID
print(f"正在使用输入设备 ID {device_id} 进行录制...")

# 打开音频流（开始录制）
stream = audio.open(
    format=FORMAT,
    channels=CHANNELS,
    rate=BITRATE,
    input=True,
    input_device_index=device_id,
    frames_per_buffer=CHUNK_SIZE
)

recording_frames = []  # 存储录制的音频数据

# 循环读取音频数据，直到达到设定的录制时长
for i in range(int(BITRATE / CHUNK_SIZE * RECORDING_LENGTH)):
    data = stream.read(CHUNK_SIZE)
    recording_frames.append(data)

# 停止录制并释放资源
stream.stop_stream()
stream.close()
audio.terminate()

# 将录制的音频数据写入WAV文件
waveFile = wave.open(WAVE_OUTPUT_FILENAME, 'wb')
waveFile.setnchannels(CHANNELS)
waveFile.setsampwidth(audio.get_sample_size(FORMAT))
waveFile.setframerate(BITRATE)
waveFile.writeframes(b''.join(recording_frames))
waveFile.close()
```

### 步骤 2：运行脚本并测试

执行以下命令运行脚本：

```bash
sudo python3 audiotest.py
```

录制完成后，可通过以下命令播放生成的音频文件，验证录制效果：