/home/pi/.config/autostart/Vita loads autostart.sh  
/etc/xdg/autostart/1stboot.profile loads 1stboot.sh  
init.d deletes old Vita UDEV rules then autostart.sh replaces them with ones from the home directory and reloads so they can be easily edited  
vita.service in /etc/systemd/user linked to /etc/systemd/system is triggered when UDEV rules fire, it loads run.sh  