# How to install Shunyaface(Face-Recognition/Detection library) on RPI

Shunya Face (Face-Recognition/Detection library) is built on top of Shunya OS.
Shunya OS is an linux-based OS that runs on your hardware, it light-weight and configurable.
Shunya OS comes pre-installed with Shunya Face (Face-Recognition/Detection library). 

### What will you need. 
1. Chosen board and its peripherals
2. microSD card Reader/Adapter and microSD card  
3. Laptop/PC 

### Install Etcher 

Etcher allows you to Flash Shunya OS on the micro-SD card.


#### For Ubuntu 16.04 

Installing Etcher is Simple, just run few commands in the terminal

1. Download [balenaEtcher](https://www.balena.io/etcher/) for Ubuntu. 
2. Run these commands 
```sh
unzip balena-etcher-electron-x.x.x-linux-xxx.zip
chmod +x balena-etcher-electron-x.x.x-linux-xxx.AppImage
./balena-etcher-electron-x.x.x-linux-xxx.AppImage
```

#### For Windows 10

Installing Etcher is Simple, download the executable file and Run.

1. Download [balenaEtcher](https://www.balena.io/etcher/) for Windows. 
2. Run balenaEtcherSetup-xxx.exe


### Flash Shunya OS  

1. Download [Shunya OS](http://releases.shunyaos.org/shunyaface-images/)
1. Right click on the downloaded zip file.
1. Click Extract here.
1. Open Etcher.
1. Click Select Image.
1. You will find the Shunya OS `.img` file in the folder that we had extracted earlier. 
1. Select `shunya-aaaa-image-xxxx.img` file.
1. Insert SD card.
1. Click on Flash. 

This will load the micro-SD card with Shunya OS.

### Booting Up with Shunya OS 
1. Insert the micro-SD card into the board. 
1. Connect peripherals like Keyboard, Mouse and HDMI monitor. 
1. Connect Power Supply. 

The board should boot up with Shunya OS.

#### Login to Shunya
Login with these credentials:

- Username : shunya
- Password : shunya 


**Congrats! You have now successfully installed shunyaface**
<!--
You have **2 options** now :

Option 1 : Run the example codes
1. Connect USB WebCam to the device. 
2. For Face Recognition example Run command 
**Note**: For Face Recognition the program requires a database of faces to be stored in the directory where the command is run. 

#### To create a blank dummy Database run command 
```sh
touch db.txt
```

#### To put your own face into the database run commands
```sh
touch db.txt 
sudo storeFace { put your name here }
```
#### Face recognition with database present in the folder
```sh
sudo recognizeFace
``` 
3. For Face Detection example Run command
```sh
sudo detectFace
```

Option 2 : --> 

`Write your own code using the Shunya face API's`
