# LED Test

cd ~
sudo pip3 install --upgrade adafruit-python-shell
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py
sudo python3 raspi-blinka.py

sudo apt install python3.11-venv
python -m venv env --system-site-packages
source env/bin/activate
pip3 install --upgrade adafruit-circuitpython-dotstar 
python led.py
python demo/voice_interact.py