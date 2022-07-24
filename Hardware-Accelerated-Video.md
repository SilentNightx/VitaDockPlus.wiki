Bullseye introduced the KMS video driver with hardware acceleration as standard on all Pis. This is helpful for VitaDock+ as we no longer need startup scripts to change the driver depending on the hardware. The drawback to this is that on old Pis video performance is worse than it used to be. The legacy driver is still available but it seems partially broken on some Pis.

Currently Pis use v4l2m2m for hardware acceleration. Pis previously used OMX for encoding and MMAL for decoding. OMX support appears to have been removed in Bullseye but MMAL still remains.

Raspberry Pi hardware accelerated video player options have historically included omxplayer, vlc, mplayer, ffplay, and mpv.

Omxplayer has been removed from official repos, vlc is slower than other players and UVC playback was broken when I tried it, mplayer has very low latency but it has bad tearing issues, and although ffplay is the fastest and is included in official repos now it does colors poorly and is no longer needed for maintaining compatibility with old hardware (ffplay is still the player for Pi 1 and Pi Zero 1 in the Current VitaDock+ image).

Therefore VitaDock+ now uses mpv for video streaming which is a good all rounder.

Install:  
`sudo apt install mpv -y`

VitaDock+ starts mpv using `/home/pi/run.sh` for Vita or `/home/pi/runswitch.sh` for Switch.

For more performance run `sudo raspi-config` go to Advanced and disable the compositor.