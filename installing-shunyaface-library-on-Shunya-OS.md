# How to install Shunyaface(Face-Recognition/Detection library) on Shunya OS

## Pre-requisites

You need Shunya OS installed on your favorite Development device. 

For instructions on "How to install Shunya OS on my favorite device"
1. Goto [Install Shunya OS on my favorite device](http://shunyaos.org/beta-release/)
2. Select your favorite device.
3. Follow Steps given in the Documentation link for your board (Flashing the image section).    

## Install Face-Recognition/Detection library using Package Manager
 
Boot into Shunya OS and connect to the internet using the command:

```shell
$ sudo nmtui
```

**Navigate in nmtui using the arrow keys.**

| **Step 1** | **Step 2** | **Step 3** |
| ------ | ------ | ------ |
| Select Activate CN press enter | Choose your wifi press enter | Enter password press enter|
| <img src="https://github.com/shunyaos/shunyaface/blob/master/wiki_images/nmtui1.png" width="180"> |<img src="https://github.com/shunyaos/shunyaface/blob/master/wiki_images/nmtui2.png" width="180">|<img src="https://github.com/shunyaos/shunyaface/blob/master/wiki_images/nmtui3.png" width="180"> |

Once you activate the connection you can now install the **face-recognition/detection package(library)** using the commands given below: 

```shell
$ sudo opkg update
$ sudo opkg install shunyaface
```
**Congrats! You have now successfully installed shunyaface**

You have **2 options** now :

Option 1 : Run the example [code](https://github.com/shunyaos/shunyaface/wiki/How-to-use-face-detect-api) 

Option 2 : Write your own using the [api's](https://github.com/shunyaos/shunyaface/wiki/face-detection-and-recognition-api's-list-and-description)
