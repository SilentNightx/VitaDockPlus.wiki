Descriptions of scripts

Main scripts:  
1stboot.sh - Displays the first boot message `intro.txt` if `1.txt` doesn't exist in `/home/pi/` and then creates `1.txt`.  
autorun.sh - The commands in this script run when the Desktop starts loading.  
run.sh - Contains commands that are run when a Vita is plugged in.  
runswitch.sh - Contains commands that are run when a Switch is plugged in.  
d.sh - Contains commands that are run when a Vita is unplugged.  
dswitch.sh - Contains commands that are run when a Switch is unplugged.  
screensaveron.sh - Enables the screensaver.  
screensaveroff.sh - Disables the screensaver.  

Configuration scripts:  
res.sh - Sets the contents of `vitadock.conf` to `res`.  
fps.sh - Sets the contents of `vitadock.conf` to `fps`.  
pc.sh - Sets the contents of `vitadock.conf` to `pc`.  
sharpscale.sh - Sets the contents of `vitadock.conf` to `sharp`.  
switchbt.sh - Switches to dongle bluetooth.  
switchbtti.sh - Switches to internal bluetooth.  
boot_txt_d.sh - Disables boot messages.  
boot_txt_e.sh - Enables boot messages.  
format.sh - Deletes `1.txt` and reboots.  

Unused scripts:  
lowlatency.sh - Disables desktop environment and reboots.  
disablelowlatency.sh - Enables desktop environment and reboots.  
msg1.sh - Shows waiting for connection banner.  

The majority of VitaDock+ functionality comes from the scripts in the /home/pi folder but these triggers are needed tell the OS to load them when required.

`/home/pi/.config/autostart/Vita` loads `autorun.sh` at boot  

`/etc/xdg/autostart/1stboot.desktop` loads `1stboot.sh` at boot  

UDEV rules are in `/etc/udev/rules.d/`. They are the triggers for plugging in and removing USB devices.  

`vita.service` and `switch.service` in `/etc/systemd/user` are symlinked to `/etc/systemd/system` and they are triggered when the UDEV rules fire. They load `run.sh` or `runswitch.sh`
