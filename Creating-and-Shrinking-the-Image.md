Slim down image:
1. Find unnecessary packages with `dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -n` and remove them with `sudo apt remove`.
2. Clean up with `sudo apt clean && sudo apt autoclean && sudo apt autoremove` && `sudo apt purge`.
3. Delete everything in `/root/.local/share/Trash/files`, `/root/.local/share/Trash/info`, `/home/pi/.local/share/Trash/files`,`/home/pi/.local/share/Trash/info`, and `/var/log/journal`.
4. Sometimes root trash looks like it was deleted when it wasn't. Just to make sure use `sudo apt install trash-cli` and `sudo trash-empty`. You can also verify the normal trash is removed by running `trash-empty` without sudo.

Install pishrink if you haven't already:  
1. `wget https://raw.githubusercontent.com/Drewsif/PiShrink/master/pishrink.sh`  
2. `chmod +x pishrink.sh`  
3. `sudo mv pishrink.sh /usr/local/bin`  

Creating the image:
1. Forget any WiFi networks and Bluetooth devices, disable WiFi, clean up loose files and anything personal.
2. Delete the current swapfile with `sudo swapoff -a` `sudo rm -r /var/swap` `sudo swapon -a`.
3. Delete `/home/pi/1.txt` to reset intro message.
3. Delete bash history using `history -c` and shut down.
4. Use win32diskimager to get an image from a Windows machine.  
5. Put the image on a USB drive then plug it into the Pi and boot with the SD you imaged.  
6. Open a terminal and navigate to the folder where the image is on your USB drive.  
7. Run `sudo pishrink.sh -s -p 'name of your image'`. Make sure you use the `-s` option. This disables filesystem expansion on first boot which is a broken feature that will corrupt the filesystem. Also make sure to use `-p` to remove any logs that might contain sensitive information.  