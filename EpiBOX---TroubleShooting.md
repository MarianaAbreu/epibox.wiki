Welcome to EpiBOX! 

In this wiki we will adress the common steps towards a functional epibox system. 

EpiBOX is composed of three elements as illustrated in [Figure 1](https://www.frontiersin.org/articles/10.3389/fninf.2022.837278/full#F1): EpiBOX Core, PyEpiBOX and the EpiBOX App
<img src=(https://www.frontiersin.org/files/Articles/837278/fninf-16-837278-HTML-r1/image_m/fninf-16-837278-g001.jpg)>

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