---
# BLE Devices 

| Device | Documentation | Works with noble on | Notes/issues | npm module | Sponsored/supplied by |
| ------ | ------------- | ------------------- | ------------ | ---------- | --------------------- |
| [TI SensorTag](http://www.ti.com/ww/en/wireless_connectivity/sensortag/index.shtml?INTC=SensorTag&HQS=sensortag) | [User Guide](http://processors.wiki.ti.com/index.php/SensorTag_User_Guide) | OS X, Linux | | [npm](https://npmjs.org/package/sensortag), [src](https://github.com/sandeepmistry/node-sensortag) | [@sandeepmistry](https://github.com/sandeepmistry) |
| [RoboSmart Light Bulb](http://www.indiegogo.com/projects/robosmart-light-bulb-the-intelligent-wireless-led-bulb) | [Supplied by manufacturer](mailto:support@smarthome-labs.com) | OS X, Linux | Still has undocumented services/characteristics| [npm](https://npmjs.org/package/robosmart), [src](https://github.com/sandeepmistry/node-robosmart) | [@mrose17](https://github.com/mrose17) |
| [BlueClick Bluetooth Bulb](http://www.bluebulb.com) | None (reverse engineered from app by [@sandeepmistry](https://github.com/sandeepmistry)) | Linux | Disconnects if pair key is not written to quickly, cannot write to handle without response on OS X | [npm](https://npmjs.org/package/bluetooth-bulb), [src](https://github.com/sandeepmistry/node-bluetooth-bulb) | [@mrose17](https://github.com/mrose17) |
| [blukii](http://www.blukii.com/de/) | None (reverse engineered from SDK by [@sandeepmistry](https://github.com/sandeepmistry)) | OS X, Linux | Work in progress | [src](https://github.com/sandeepmistry/node-blukii) | [@mrose17](https://github.com/mrose17) |
| [sticknfind](http://www.sticknfind.com) | None | OS X | Work in progress, cannot connect using gatttool on Linux | | [@mrose17](https://github.com/mrose17) |
| [tōd](http://www.todhq.com) | [Some open sourced](http://opentod.org) | OS X, Linux | Work in progress, automatically disconnects after timeout | [src](https://github.com/sandeepmistry/node-tod) | [@sandeepmistry](https://github.com/sandeepmistry) |


# Wish list

* TBD

# Bluetooth 4.0 USB Adapters

## Linux

| Device | USB ID | Sponsored/supplied by |
| ------ | ------ | --------------------- |
| [Monoprice USB Bluetooth™ v4.0 USB Dongle](http://www.monoprice.com/products/product.asp?c_id=103&cp_id=10308&cs_id=1030801&p_id=9386&seq=1&format=2) | 0a5c:21e8 | [@sandeepmistry](https://github.com/sandeepmistry) |
| [IOGear Bluetooth 4.0 USB Micro Adapter (GBU521)](http://www.iogear.com/product/GBU521/) | 0a5c:21e8 | [@mrose17](https://github.com/mrose17) |
| [Kinivo BTD-400 Bluetooth 4.0 USB adapter](http://www.kinivo.com/Kinivo-BTD-400-Bluetooth-4-0-Adapter/dp/B007Q45EF4) | 0a5c:21e8 | [@mrose17](https://github.com/mrose17) |