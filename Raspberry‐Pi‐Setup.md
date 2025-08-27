# Raspberry Pi Setup: A Friendly Walkthrough  
Great news—you’ve got all your components ready to go! Now let’s walk through setting up your Raspberry Pi with the HAT.  

First, we’ll assume you already have Raspberry Pi OS installed and ready to use. Let’s dive in!  


## Step 1: Update & Upgrade Your System  
First things first—let’s make sure your Pi’s software is up-to-date. Open the **Terminal** (you can find it in the main menu under “Accessories”) and run these two commands one after another:  

```bash
sudo apt update
sudo apt-get -y upgrade
```  

Next, let’s update Python’s setup tools to avoid any future issues:  

```bash


[Raspberry Pi Setup](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Raspberry%E2%80%90Pi%E2%80%90Setup) <<= Previous page ---------------------- || ---------------------- Next page =>> [Installing](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Installing)
sudo apt install --upgrade python3-setuptools
```  

Here’s what this step should look like in your terminal (for reference):
<br/>
<img src="https://github.com/lryain/raspi-voicehat-pro-wiki/blob/main/assets/v1.2.1/raspi-voicehat-python-depens-install.png" alt="Installing Python dependencies in Raspberry Pi Terminal">  


## Step 2: Set Up a Python Virtual Environment  
If you’re using **Raspberry Pi OS Bookworm (or a newer version)**, you’ll need to use a Python virtual environment to install modules. This keeps your project’s dependencies organized and avoids conflicts with other software.  

### Step 2.1: Install the Virtual Environment Tool  
First, install the package needed to create virtual environments:  

```bash
sudo apt install python3.11-venv
```  

### Step 2.2: Create Your Virtual Environment  
Run this command to make a virtual environment named `env` (you can name it something else if you want—just replace `env` with your preferred name):  

```bash
python -m venv env --system-site-packages
```  

The `--system-site-packages` flag lets the virtual environment use some core system-wide Python packages (helpful for compatibility with Pi hardware).  

### Step 2.3: Activate the Virtual Environment  
Finally, turn on the virtual environment with this command:  

```bash
source env/bin/activate
```  

You’ll know it’s active if you see `(env)` at the start of your terminal prompt (like this: `(env) pi@raspberrypi:~ $`).  


And that’s it! You now have a fully updated Raspberry Pi with a clean, organized Python environment—ready to work with your HAT.

[Pinouts](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Pinouts) <<= Previous page ---------------------- || ---------------------- Next page =>> [Installing](https://github.com/lryain/raspi-voicehat-pro-wiki/wiki/Installing)