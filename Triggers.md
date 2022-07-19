The majority of VitaDock+ functionality comes from the scripts in the /home/pi folder but these triggers are needed tell the OS to load them when required.

`/home/pi/.config/autostart/Vita` loads `autostart.sh` at boot  

`/etc/xdg/autostart/1stboot.desktop` loads `1stboot.sh` at boot  

UDEV rules are in `/etc/udev/rules.d/`. They are the triggers for plugging in and removing USB devices.  

`vita.service` and `switch.service` in `/etc/systemd/user` are symlinked to `/etc/systemd/system` and they are triggered when the UDEV rules fire. They load `run.sh` or `runswitch.sh`
