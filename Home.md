# How to Install lumi.oled lib on pure DietPi OS 

1. Burn Dietpi to emmc
2. Connect with uart with login and password: dietpi:dietpi
run: `sudo -i`, and complete the installation flow
3. Setup network with command: `sudo dietpi-config`:
   - enable wifi.
   - DHCP mode.
   - networks and populate password.

Apply setting, and to be sure that boad was connected 
  to the wifi and ip address is available like that: `192.168.1.13`

4. Enable openssh server to support SFTP: `dietpi-software`:
   - then change `Dropbear` to `OpenSSH`. 
   - Install selected software.
   - Apply settings.


5. Install packages:
   - install python3 and deps: `apt install python3 python3-pip python3-pil libjpeg-dev zlib1g-dev libfreetype6-dev liblcms2-dev libopenjp2-7 libtiff5 -y`
   - install gcc: `apt install python3-dev gcc-aarch64-linux-gnu unzip -y`
   - install i2ctools: `apt install i2c-tools -y`
   - install luma.oled lib: `sudo -H pip3 install luma.oled`


6. exit from root mode: `exit`
7. go to home folder: `cd ~`
8. unzip menuOled: `unzip menueOled.zip && cd menueOled`
8.5 Install mqtt cleint: `pip3 install paho-mqtt`
9. Show menu via comand: `sudo python3 ./showMenue.py`

### How to run sample app
`sudo python3 ~/menueOled/showMenue.py`

## i2c
Show list of available i2c bus: `ls /dev/i2c*`

When display is connected, the device with address `0x3c` should be available: `sudo i2cdetect -y 3`

## Troubleshooting
- Use the following link to find docs for [lumi.oled](https://luma-oled.readthedocs.io/en/latest/software.html)

