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
| [Onyx beacon](http://www.onyxbeacon.com/) | None (extended the "enter-exit.js" example)| Windows 7 and 8.1|The beacon configuration is a little bit strange|

# Wish list

* Silicon Labs Thunderboard Sense sensor
* TBD

# Bluetooth 4.0 USB Adapters

## Windows 7 and 8.1

| Device | USB ID | Notes |
| ------ | ------ | ----- |
|[Digitus Tiny USB Adapter](http://www.digitus.info/produkte/netzwerk/bluetoothr/r-bluetoothr-40-tiny-usb-adapter-dn-30210/)|?|Chipset: CSR8510A10|
|[LogiLink BT0015 USB bluetooth V4.0 EDR Class1 Micro](http://www.amazon.de/gp/product/B0096Y2HFW/)|0a12:0001|Cambridge Silicon Radio, Ltd Bluetooth Dongle (HCI mode)|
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
| [Raspberry Pi 3 OnBoard BT](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) | B827EB | Linux Only -  Works w/Jessie Lite stock Bluez |
