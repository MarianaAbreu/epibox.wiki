Welcome to EpiBOX! 

In this wiki we will adress the common steps towards a functional epibox system. 

EpiBOX is composed of three elements as illustrated in [Figure 1](https://www.frontiersin.org/articles/10.3389/fninf.2022.837278/full#F1): EpiBOX Core, PyEpiBOX and the EpiBOX App.

<img src=(https://www.frontiersin.org/files/Articles/837278/fninf-16-837278-HTML-r1/image_m/fninf-16-837278-g001.jpg)>

## EpiBox Core
EpiBOX Core is responsible for the wireless access point and the MQTT broker. Without it, there was no connection between the RPi and the device or between the RPi and the smartphone. Moreover, EpiBOX Core is also responsible for the automatic launch of PyEpiBOX.
It can be installed through an image.
Newest version: 

## PyEpiBOX

PyEpiBOX is a python package that contains the acquisition software. Integration with the biosignal acquisition system is provided through a Python API. Having compatibility and extensibility as design requirements, to adapt the platform to other open-access biosignal acquisition devices, only minor adaptations are required in PyEpiBOX (i.e., substituting API commands). 
Newest version: <[https://pypi.org/project/epibox/](EpiBOX 1.1.11)>

## EpiBOX App
The EpiBOX App was developed using the Dart language under a high-level programming framework called Flutter and is designed to maximize intuitive use and flexibility. The main screen has four interchangeable tabs, that enable the user to freely explore the functionalities (e.g., checking configurations during an ongoing acquisition). Nevertheless, EpiBOX App also prevents the user from skipping steps or mistakenly performing actions out of order.
Earliest version: 

