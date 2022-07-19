Install pishrink if you haven't already:  
1. `wget https://raw.githubusercontent.com/Drewsif/PiShrink/master/pishrink.sh`  
2. `chmod +x pishrink.sh`  
3. `sudo mv pishrink.sh /usr/local/bin`  

Creating the image:
1. Forget any WiFi networks and Bluetooth devices, disable WiFi, clean up loose files and anything personal.
2. Use win32diskimager to get an image.  
3. Put the image on a USB drive then plug it into the Pi and boot with the SD you imaged.  
4. Open a terminal and navigate to the folder where the image is on your USB drive.  
5. Run `sudo pishrink.sh -s -p 'name of your image'`. Make sure you use the `-s` option. This disables filesystem expansion on first boot which is a broken feature that will corrupt the filesystem. Also make sure to use `-p` to remove any logs that might contain sensitive information.  