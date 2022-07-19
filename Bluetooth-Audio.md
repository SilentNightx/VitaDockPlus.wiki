VitaDock+ needs A2DP support to play Bluetooth audio from the Vita through HDMI.

Many scripts to add Bluetooth playback to raspberry Pis are outdated or only support playback from your phone. To get Bluetooth from the Vita working we need bluez-alsa-utils which was removed from Bullseye official repos. Luckily it's being added back to bookworm so to get it we just need to change our apt sources.

Install:
`sudo nano /etc/apt/sources.list`

Change
`deb http://raspbian.raspberrypi.org.raspbian/ bullseye main contrib non-free rpi`  
to  
`deb http://raspbian.raspberrypi.org.raspbian/ bookworm main contrib non-free rpi`  

`sudo apt update`

`sudo apt install bluez-alsa-utils -y`

`sudo nano /etc/apt/sources.list`

Change back to the way it was

`sudo apt update`

`sudo reboot now`