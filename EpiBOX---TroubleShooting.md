Welcome to EpiBOX! 

In this wiki we will adress the common steps towards a functional epibox system. 

# TroubleShooting Raspberry Pi

# 
This is to guarantee that RPi services required to run EpiBOX are well established.

1. An image of epibox core: "epibox.img.gz" should be inside the raspberry SD card. If so, run overwrite. 

2. Confirm epibox package version installed in the virtual environment. 
* source /home/pi/.virtualenvs/envepibox/bin/activate
* pip show epibox
** Version is 1.1.8? If not go to T1

# T1
1. Confirm Ethernet's connectivity to the RaspberryPi. 
