---
# BLE Devices 

| Device | Documentation | Works with noble on | Notes/issues | npm module |
| ------ | ------------- | ------------------- | ------------ | ---------- |
| [TI SensorTag](http://www.ti.com/ww/en/wireless_connectivity/sensortag/index.shtml?INTC=SensorTag&HQS=sensortag) | [User Guide](http://processors.wiki.ti.com/index.php/SensorTag_User_Guide) | OS X, Linux | | [npm](https://npmjs.org/package/sensortag), [src](https://github.com/sandeepmistry/node-sensortag) |
| [RoboSmart Light Bulb](http://www.indiegogo.com/projects/robosmart-light-bulb-the-intelligent-wireless-led-bulb) | [Supplied by manufacturer](mailto:support@smarthome-labs.com) | OS X, Linux | Still has undocumented services/characteristics| [npm](https://npmjs.org/package/robosmart), [src](https://github.com/sandeepmistry/node-robosmart) |
| [BlueClick Bluetooth Bulb](http://www.bluebulb.com) | None (reverse engineered from app by [@sandeepmistry](https://github.com/sandeepmistry)) | Linux | Disconnects if pair key is not written to quickly, cannot write to handle without response on OS X | [npm](https://npmjs.org/package/bluetooth-bulb), [src](https://github.com/sandeepmistry/node-bluetooth-bulb) |
| [blukii](http://www.blukii.com/de/) | None (reverse engineered from SDK by [@sandeepmistry](https://github.com/sandeepmistry)) | OS X, Linux | Work in progress | [src](https://github.com/sandeepmistry/node-blukii) |
| [sticknfind](http://www.sticknfind.com) | None | OS X | Work in progress, cannot connect using gatttool on Linux |
| [tōd](http://www.todhq.com) | [Some open sourced](http://opentod.org) | OS X, Linux | Automatically disconnects after timeout | [npm](https://npmjs.org/package/tod), [src](https://github.com/sandeepmistry/node-tod)  |
| [mipow playbulb](http://www.playbulb.com/en/index.html) | https://github.com/Phhere/Playbulb| Linux |


# Wish list

* TBD

# Bluetooth 4.0 USB Adapters

## Windows 7 and 8.1

| Device | USB ID | Notes |
| ------ | ------ | ----- |
|[Digitus Tiny USB Adapter](http://www.digitus.info/produkte/netzwerk/bluetoothr/r-bluetoothr-40-tiny-usb-adapter-dn-30210/)|?|Chipset: CSR8510A10|
## OS X

| Device | USB ID |
| ------ | ------ |
| [Bluetooth Smart USB Dongle](http://store.punchthrough.com/collections/all/products/bluetooth-smart-usb-dongle-mac-osx-compatible) | ? |

## Linux

| Device | USB ID | Notes |
| ------ | ------ | ----- |
| [Monoprice USB Bluetooth™ v4.0 USB Dongle](http://www.monoprice.com/products/product.asp?c_id=103&cp_id=10308&cs_id=1030801&p_id=9386&seq=1&format=2) | 0a5c:21e8 |
| [IOGear Bluetooth 4.0 USB Micro Adapter (GBU521)](http://www.iogear.com/product/GBU521/) | 0a5c:21e8 |
| [Kinivo BTD-400 Bluetooth 4.0 USB adapter](http://www.kinivo.com/Kinivo-BTD-400-Bluetooth-4-0-Adapter/dp/B007Q45EF4) | 0a5c:21e8 |
[Kensington USB Bluetooth™ v4.0 USB Dongle](http://www.kensington.com/kensington/fr/be/p/1505/K33956EU/adaptateur-usb-bluetooth%C2%AE%C2%A04-0.aspx)| 0a5c:21e8 |
|[Plugable USB-BT4LE Bluetooth 4.0 USB Adapter](http://plugable.com/products/usb-bt4le)|0a5c:21e8|
|[König Bluetooth4.0 USB2.0 /100m /Micro](http://www.konigelectronic.com/en_us/computer/networking/550426279)|0a12:0001| 
|[Trust Bluetooth 4.0 Adapter](http://www.trust.com/en/all-products/18187-bluetooth-40-adapter) or [LogiLink BT0015 USB bluetooth V4.0 EDR Class1 Micro](http://www.amazon.de/gp/product/B0096Y2HFW/) and some more.|0a12:0001|Cambridge Silicon Radio, Ltd Bluetooth Dongle (HCI mode)|

NOBLE Project
INSTALLATION and SETUP
PC scans Beacons
Content
General: ................................................................................................................................................... 1
Hardware components and Drivers ........................................................................................................ 2
BLE dongle CSR8510A10...................................................................................................................... 2
BLE Beacons......................................................................................................................................... 3
Smartphone with BLE .......................................................................................................................... 4
Software Components............................................................................................................................. 5
ZADIG tool ........................................................................................................................................... 6
Python 2.7 ........................................................................................................................................... 8
NODE.js................................................................................................................................................ 9
Node-gyp ........................................................................................................................................... 10
Bluetooth-HCI-Socket ........................................................................................................................ 11
Visual Studio 2013 ............................................................................................................................. 13
Node-modules folder ........................................................................................................................ 15
NOBLE ................................................................................................................................................ 16
Author.................................................................................................................................................... 18
References............................................................................................................................................. 19
1
General:
This document describes all necessary software components and how to set up them for scanning
and detecting Bluetooth Low Energy (BLE) Beacons with a Windows PC.
The PC with a plugged-in BLE USB dongle scans for BLE Beacons and receives their RSSI values!
The distance (in m) from the dongle to the mobile BLE Beacons is calculated out of the averaged RSSI
values.
This project is based on the Github project Noble.

2
Hardware components and Drivers
 Computer with a USB interface
 BLE USB dongle with chipset CSR8510A10, BCM920702, BCM920702A0 or Asus BT-400.
 BLE Beacon with one of the common standards (iBeacon, Eddystone or AltBeacon)
 Alternative to BLE Beacon: smartphone with BLE which runs a Beacon Transmitter App
BLE dongle CSR8510A10
The following picture shows the CSR8510A10 chipset-based dongle by Digitus.
The specifications of this BLE dongle are as listed below:
 Bluetooth Specification 4.0
 Class 2  range up to 10 m
 Low power consumption
 Communicates with all Bluetooth devices also with other standards than 4.0
More information are available on:
http://www.digitus.info/produkte/netzwerk/bluetoothr/r-bluetoothr-40-tiny-usb-adapter-dn-30210/

3
BLE Beacons
There are different BLE Beacons with the following standards on top of the BLE protocol listed below.
 Apple iBeacon
 Google Eddystone Beacon
 AltBeacon
The following picture illustrates a few BLE Beacons.
Source: http://blog.bluetooth.com/wordpress/wp-content/uploads/2014/11/Aislelabs.jpg
You should regard following features of a Beacon as listed below.
 Size and form
 Battery life (replaceable, configurable)
 Cost
 Availability of API’s and SDK’s for operating systems

4
Smartphone with BLE
If you don’t have a BLE Beacon, you can still test the tracking system. Therefore you need a
smartphone with BLE and a Beacon Transmitter app such as
 Android
Source: https://play.google.com/store/apps/details?id=com.radiusnetworks.locate&hl=de
 IOS
Source: https://itunes.apple.com/de/app/locate-beacon/id738709014?mt=8
5
Software Components
The whole software system is supported for Windows 7, Windows 8 and 8.1, Windows 10 and very
probably also for Windows XP and Vista.
Download all following software from the given links:
 Python 2.7
 https://www.python.org/download/releases/2.7/
 Node.js
 https://nodejs.org/en/download/
 ZADIG tool
 http://zadig.akeo.ie/
 MS Visual Studio Express 2013
 https://www.microsoft.com/de-de/download/details.aspx?id=44914
In the following the following chapters are listed. Each chapter describes one part of the whole iBLET
system.
 ZADIG tool
 Python 2.7
 NODE.js
 Node-gyp
 Bluetooth-HCI-Socket
 Microsoft Visual Studio 2013
 NOBLE
6
ZADIG tool
In this chapter there is a description on how you can install the WinUSB driver.
The BLE USB dongle is plugged in to the USB interface. In default, the Windows operating system
recognizes it as a Bluetooth device. After installing the WinUSB driver with ZADIG tool on to the
dongle, the operating system sees it as a USB device.
 
If you don’t run it as administrator, ZADIG tool will not install the driver! In the following there is a
description of how you can install the WinUSB driver onto the BLE dongle.
Run Zadig tool as administrator. After launching choose “List All Devices” in the Options menu as
shown in the following screenshot.
Choose the Bluetooth Low Energy dongle in the list.
Choose the WinUSB driver and click onto the “Replace Driver” button and finish the driver
installation.
7
Pay attention on the following scenario:
There are 2 BLE dongles (D1 and D2) and 2 computers (PC1 and PC2). You plugged D1 into PC1 and
installed the WinUSB driver as described above.
1. If you plug D1 into PC2, the dongle will be seen as a Bluetooth device and not as a USB
device! Therefore you should install the WinUSB driver once again on PC2.
2. If you plug in D2 in PC1, it will be identified as a USB device although D2 hasn’t been plugged
in any of the computers before!

8
Python 2.7
Install Python release 2.7.10.
After installation add “python.exe” with complete path to your environment variables.

9
NODE.js
After downloading, launch the setup file and always press “Next”.
After the installation, add node.js is automatically had been added to your environment variables. So
you can run node.js commands via your Windows CMD or Powershell.
Test a node.js command e.g “node -v”.

10
Node-gyp
Launch CMD or Powershell and type the following node.js command to install node-gyp:
cmd$: npm install –g node-gyp
A successful installation gives an output as shown in the next screenshot.
11
Bluetooth-HCI-Socket
Run following node.js command in CMD:
cmd$: npm install bluetooth-hci-socket
The following error will be output!
12
This error occurs if there is no Visual Studio 2013 installed on your PC! So download the free Express
version and install it!
13
Visual Studio 2013
You don’t need any optional features.
After the Visual Studio 2013 installation, type the command:
cmd$: npm install bluetooth-hci-socket
And now there should not be any error (there are a few warnings only).
The output should be as shown in the next screenshots:
14
15
Node-modules folder
There are 2 new directories and all node.js applications are stored in the “node-modules” folder.
 “C:\Users\YourUserAccount\.node-gyp\”
 “C:\Users\YourUserAccount\node_modules\”
This is the content of the directory “node_modules” as shown below:

16
NOBLE
For detecting BLE Beacons Noble has to be installed as follows:
cmd$: npm install noble
There are only a few warnings as shown in the next screenshot.
After successful installation, there will be the “noble” folder with following content as shown below.

17
In the “noble” folder now you can implement your own system which e.g. can be based on the
following files in the “noble\examples” folder.
 “enter-exit.js” or
 “advertisement-discovery.js”
Noble is implemented in JavaScript, so you have to code in JavaScript too but this is not a big deal.
JavaScript is easy to learn and there are tons of tutorial online.
As an example, look at the following screenshot which is the output of the code “advertisement-
discovery.js”. Therefore open CMD and type:
cmd$: cd C:\Users\YourAccount\node_modules\noble\examples
cmd$: node advertisement-discovery.js
In the output there are information about the detected BLE Beacon such as:
 UID
 RSSI value
 Etc.
18


19
References
NODE.js
https://nodejs.org/en/
NOBLE
https://github.com/sandeepmistry/noble
Python 2.7
https://www.python.org/download/releases/2.7/
ZADIG Tool
http://zadig.akeo.ie/