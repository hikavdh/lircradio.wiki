## The Workings

LircRadio consists of two Python script with separate functions. For now we forget the bash script `Commands.sh` and the run-script used for starting the service.  
lircradio.py is the manager. When started it can do a few ad-hoc things, like showing available audio-cards, but mainly it checks everything, creates and or reads a configuration, starts a channel scan, starts the ircat daemon (if lircd is found loaded), lets the other script `radioFunctions.py` checkout its environment and then sits on top of the fifo-pipe waiting for keywords coming through, translating them to commands. Most actual commands, whether ad-hoc or in reaction to keywords coming in through the fifo-pipe are for processing passed through to `radioFunctions.py`.  
There are four types of commands:
 * Hardcoded: `start`, `quit` and all numbers  
   * start is used to activate the pipe. If the daemon is started, it for some reason won't react until at least one keyword has passed through the pipe. `start` is used for this purpose. If you don't use the run-script, you should after starting, echo this to the pipe. It further doesn't do anything.
   * quit will tell the deamon to clean-up and quit. It is also used by the run-script.
   * any number, whether single or multiple digit is send to `radioFunctions.py` for changing channel according to the following rules:
     * if between 0 and the number of radio channels defined in the configuration, that channel is selected.
     * if between 800 and 1100, it's divided by 10 and taken as a radio frequency in MHz, so between 80 and 110 and with one decimal.
     * if larger then 1100, it's divided by 1000 and the resulting integer is used as a TV channel number in `ivtv-tune --device /dev/video? --frequency <int>`. This as specified om [the MythTV Fm_radio wiki page](https://www.mythtv.org/wiki/Fm_radio) The CreateMythfmMenu command below or `lircradio --create-menu` will create a corresponding fmmenu.xml menu file in ~/.ivtv. I have never really tried this deep integration. So if it doesn't work, please tell me.

 * Semi-hardcoded: The audio and radio commands and suspend/hibernate etc. They are always there, but you can change the keyword that is expected coming through the fifo-pipe. You can even assign multiple keywords to one command. The first four are as parameter send on to `Command.sh`. They others are fully handled by `radioFunctions.py`. They speak for themselves and for now they are:
    * PowerOff  
    * Reboot  
    * Hibernate  
    * Suspend  
    * PlayRadio  
    * StopRadio  
    * ToggleStartStop  
    * ChannelUp  
    * ChannelDown  
    * VolumeUp  
    * VolumeDown  
    * Mute  
    * CreateMythfmMenu

* Commands pointing to code-blocks in Commands.sh. Suspend/hibernate partially also falls in this category. A code-block looks like:
```
    "suspend")
    # The command to execute on suspend
    sudo /usr/sbin/pm-suspend
    ;;
```
* Free-form single-line commands.

Any keyword received will be compared in that order, until a match is found. So using quit or a number as keyword for a type 2 command will never get that command executed! You will find further explanation, defaults for the semi-hardcoded Commands and an example of a Free-form single-line command in the configuration file `~/.ivtc/radioFunctions.conf`. You also will find Commands.sh there.

## LIRC
Ones you have set up your keywords and if you want to use lirc to control it with your remote, you also have to setup lirc in your .lircrc file in your homedirectory. For instance like:
```
begin
	prog = mythradio
	button = KEY_POWER2
	repeat = 0
	config = suspend
end
```
prog is the lirc_id defined in `~/.ivtc/radioFunctions.conf`, button is the lirc code for your remote button and config is the keyword in `~/.ivtc/radioFunctions.conf`. Be sure to not assign the same button to both mythradio and mythtv, you can get unexpected results. I use a separate remote for lircradio.

## Controling through ssh
I use this as an alarmradio. In cron on my server/mythtv-backend I have an item that wakes-up the computer in my bedroom and sends start_radio to lircradio running there.
```
#!/bin/bash
pcName="my pc name"
pcMac="00:........."
declare -i IsAwake=`ping -q -c1 ${pcName} | grep received | cut -f4 -d' '`
if [ $IsAwake -eq 0 ]; then
	wol #{pcMac}
	IsAwake=`ping -q -c1 ${pcName} | grep received | cut -f4 -d' '`
	until [ $IsAwake -eq 1 ]; do
		IsAwake=`ping -q -c1 ${pcName} | grep received | cut -f4 -d' '`
	done
	sleep 10
fi
ssh ${pcName} "echo start_radio > /tmp/mythtv-fiforadio"
```
You must include the redirect inside the quotes or the output from ssh will be send locally to /tmp/mythtv-fiforadio. The sleep 10 is to give the remote machine time to wake up.