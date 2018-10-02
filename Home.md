# Welcome to the Linux-Brightness-Control wiki!
 
Cannot change brightness? or brightness control not working?<br >
Please See simple steps below to fix your problem.

## Prerequisites and Installation
**1. Check if you are intel, if yes, perform below**
* `ls /sys/class/backlight/`
* `sudo touch /usr/share/X11/xorg.conf.d/20-intel.conf`
* `sudo gedit /usr/share/X11/xorg.conf.d/20-intel.conf`
>       Section Device
>       Identifier  "card0"
>       Driver      "intel"
>       Option      "Backlight"  "intel_backlight"
>       BusID       "PCI:0:2:0"
>       EndSection`
* `sudo reboot`<br >

**2. Download the python script "Brightness"**<br >
**3. Run the following commands in the command prompt** 
* `sudo apt-get install xbacklight`
* `sudo apt-get install python3-tk` 
* `chmod +x brightness-control`

**4. Change the settings of nautilus to ask each time on executable (see Reference #1 below)**<br >
**5. Double click on the "brightness-control" python program to control brightness!**

### References
1. https://askubuntu.com/questions/761365/how-to-run-a-python-program-directly
2. https://www.youtube.com/watch?v=JadLzxetiqY
3. https://askubuntu.com/questions/815874/importerror-no-named-tkinter-please-install-the-python3-tk-package
4. https://stackoverflow.com/questions/14508727/how-to-get-value-out-from-the-tkinter-slider-scale 
5. https://ubuntuforums.org/showthread.php?t=2264907