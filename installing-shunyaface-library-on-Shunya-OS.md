# How to install Shunyaface(Face-Recognition/Detection library) on Shunya OS

## Pre-requisites

You need Shunya OS installed on your favorite Development device. 

For instructions on "How to install Shunya OS on my favorite device"
1. Goto [Install Shunya OS on my favorite device](http://releases.shunyaos.org/)
2. Select your favorite device.
3. Follow Steps given in the `Flashing Shunya OS` section.    

## Install Face-Recognition/Detection library using Package Manager
 
Boot into Shunya OS and connect to the internet using the command:

```shell
$ sudo nmtui
```

Once you activate the connection you can now install the face-recognition/detection package(library) using the commands given below: 

```shell
$ sudo opkg update
$ sudo opkg install shunyaface
```