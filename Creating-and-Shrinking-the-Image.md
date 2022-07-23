Install pishrink if you haven't already:  
1. `wget https://raw.githubusercontent.com/Drewsif/PiShrink/master/pishrink.sh`  
2. `chmod +x pishrink.sh`  
3. `sudo mv pishrink.sh /usr/local/bin`  

Slim down image:
1. Install `trash-cli`.
2. Find unnecessary packages with `dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -n` and remove them with `sudo apt remove`.
3. Clean up with `sudo apt clean && sudo apt autoclean && sudo apt autoremove` && `sudo apt purge`.
4. Forget any WiFi networks and Bluetooth devices, disable WiFi, clean up loose files and anything personal.
5. Delete `/home/pi/1.txt` to reset intro message.
6. Delete everything in `/var/log/journal`.
7. Delete the current swapfile with `sudo swapoff -a` `sudo rm -r /var/swap`.
8. Use `sudo trash-empty` to empty the root trash and `trash-empty` without sudo to empty the user trash.
9. Turn swap back on with `sudo swapon -a`.
10. Delete bash history using `history -c` and shut down.

Creating the image:  
1. Use win32diskimager to get an image from a Windows machine.  
2. Put the image on a USB drive then plug it into the Pi and boot with the SD you imaged.  
3. Open a terminal and navigate to the folder where the image is on your USB drive.  
4. Run `sudo pishrink.sh -s -p 'name of your image'`. Make sure you use the `-s` option. This disables filesystem expansion on first boot which is a broken feature that will corrupt the filesystem. Also make sure to use `-p` to remove any logs that might contain sensitive information.  

If image turns out too large you can extract the image on a Windows machine and examine what you can get rid of with WizTree.