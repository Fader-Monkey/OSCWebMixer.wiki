# Welcome to the OSCWebMixerPi wiki!

this is a fork of the main application. The reason for this is to install the application on a Raspberry Pi and have it run headless.

the application is the same so all the configuration guides line up, but there are added instructions for configuring the Pi.

First off here is the hardware used.
* Raspberry Pi v4 4Gig ram
* 32gig Samsung micro SD, (any 32 gig or larger SD card that works with a pi will also work)
* gigabit network switch (if you are using a waves network switch this can be added to the same switch)



## Setting up the Pi 
1: Download this [Image File](https://github.com/Fader-Monkey/OSCWebMixer/tags)  

2: Unzip the file

3: Flash to Micro SD card (apple pi baker or balena etcher.)

4:SSH in: `ssh pi@192.168.1.150`

Password: digico

5: change config file. `sudo nano config/default.json`

Change what you need (eg number of auxes, if the auxes are stereo, what channels to ignore. etc)

6: exit the text editor. ->  CRTL+x / Yes

7:copy config file over to secondary config folder. `sudo cp config/ OSCWebMixer-main/ -r`

8: Stop the startup service `sudo systemctl stop oscwebmixer.service`

9:enable service to start on boot. `sudo systemctl enable oscwebmixer.service`

10:Reboot. `Sudo reboot`

11:to test if it is running ssh back in, and run this command to see the status of the application. `sudo systemctl status oscwebmixer.service` 


 
