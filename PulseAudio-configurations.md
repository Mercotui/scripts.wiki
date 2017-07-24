Pulse y u do dis
## Soundblaster usb audiocard
To limit volume to human levels, and remove cutoff at low volume:
```bash
sudo vim /usr/share/pulseaudio/alsa-mixer/paths/analog-output.conf.common
```
replace:
```
[Element PCM]
switch = mute
volume = merge
override-map.1 = all 
override-map.2 = all-left,all-right
```
with:
```
[Element PCM]
switch = mute
volume = ignore
volume-limit = 0.2
override-map.1 = all
override-map.2 = all-left,all-right
```
## Internal PCI audio chip
By default this is set to SPDIF out, and no sound gets through to the speakers.
To find the card id:
```
pacmd list-cards
```
To select the correct profile:
```
pacmd set-card-profile <idx> output:analog-stereo
```
