Welcome to EpiBOX! 

In this wiki we will adress the common steps towards a functional epibox system. PyEpiBox is one of three functional parts of EpiBOX. 

# TroubleShooting Raspberry Pi

# EpiBOX Image 
This is to guarantee that RPi services required to run EpiBOX are well established.
EpiBOX Image is used to setup Epibox Core as a wireless access point, as an MQTT Broker

1. An image of epibox core: "epibox.img.gz" should be inside the raspberry SD card. If so, run overwrite. 

2. Confirm epibox package version installed in the virtual environment. 
* source /home/pi/.virtualenvs/envepibox/bin/activate
* pip show epibox
** Version is 1.1.8? If not go to T1

# T1
1. Confirm Ethernet's connectivity to the RaspberryPi. 

"RangeError (index): Invalid value: Not Inclusive range 0..16: 17" - This problem occurs when no storage folder was yet defined.