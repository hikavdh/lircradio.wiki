## Radio and Audio

For playing radio, ivtv-radio and pyalsaaudio are used. This means it's mainly targeted at analog ivtv-cards, but ivtv-radio also works with other analog cards. Only audio is handled different. Unlike video a radio-device doesn't produce output itself, it is only used for tuning etc. The ivtv-driver creates a device `/dev/video24` that produces raw audio. Just like with video, when ivtv-radio is running you simply can pipe this device to a player, recorder or file. Other analog cards are already connected to an alsa-device, either through the pci-bus or physically with a cable. The last one is simple, you set the right input in alsa and the sound comes out. The other is a bit more complicated, you have to set up alsa to send input from one device to another. For now only ivtv cards are implemented. The others will follow. I do not have the hardware to test digital-cards, I have a HDhomerun, maybe later if I have, I'll add digital support or I might add streaming from the homerun.  
When running `lircradio --configure` available tv/radio and alsa cards are detected. If more are found, some guessing is involved.  
If any ivtv-card is found, the first one is selected. In the configuration you get:
```
radio_cardtype = 0
radio_device = /dev/radio0
radio_out = /dev/video24
video_device = /dev/video0
```
or if it is not the first tv-card:
```
radio_cardtype = 0
radio_device = /dev/radio1
radio_out = /dev/video25
video_device = /dev/video1
```
Else if the tv-cards has a corresponding alsa-device (with the same basic pci-id) that device is selected for radio-out and radio_cardtype becomes 1:
```
radio_cardtype = 1
radio_device = /dev/radio0
radio_out = saa7134-alsa
video_device = /dev/video0
```
If no corresponding alsa-device is found, radio_cardtype = 2 and radio_out is ignored, so is set to None.

## Alsa

