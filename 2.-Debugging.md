When adding features or trying to fix bugs the following will help:

`sudo journalctl -n 1000` will show what the system is doing.

Running `sudo journalctl -f -u vita` and then plugging the Vita in shows what is going on when the Vita is plugged in. Can be used for the Switch service as well.

To debug mpv you need to remove `--really-quiet` from `/home/pi/run.sh`. You can then plug the Vita in, press q to close the player and manually open the player in the terminal emulator using `./run.sh`. Alternatively you can use `--log-file /home/pi/mpv.txt` to log to file.