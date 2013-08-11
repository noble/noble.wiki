## What you need

* A BLE equipped computer
  * Mac
     * OS X 10.7 or greater
     * with a BLE adapter built in or a [compatible USB Bluetooth 4.0 adapter](Compatible-devices#bluetooth-40-usb-adapters)
  * Linux (includes [Raspberry Pi](http://www.raspberrypi.org))
     * [BlueZ](http://www.bluez.org) 4.101
     * [Compatible USB Bluetooth 4.0 adapter](Compatible-devices#bluetooth-40-usb-adapters)
* A BLE peripheral (see [here](Compatible-devices#ble-devices) for a list of tested devices)

## Setup Prerequisites

### node.js ###

 [Download](http://nodejs.org/download/) and install.

### Linux Specific

If you don't have BlueZ 4.101 installed:

 1. Install build dependencies: ```sudo apt-get install libglib2.0-dev libdbus-1-dev libusb-dev libudev-dev libical-dev libreadline-dev```
 1. Fetch source archive:```wget https://www.kernel.org/pub/linux/bluetooth/bluez-4.101.tar.bz2```
 1. Extract source archive: ```tar xvjf bluez-4.101.tar.bz2```
 1. Change directory: ```cd bluez-4.101```
 1. Configure: ```./configure --disable-systemd```
 1. Build: ```make```
 1. Install: ```sudo make install```

## Installing

```npm install noble```

## Usage

### Include/import

    var noble = require('noble');

### Waiting for adapter state

    noble.on('stateChange', function(state) {
      // possible state values: "unknown", "resetting", "unsupported", "unauthorized", "poweredOff", "poweredOn"

      // ...
    });

### Starting/stopping scanning on adapter state change, and discover event

    noble.on('stateChange', function(state) {
      if (state === 'poweredOn`) {
        noble.startScanning();
      } else {
        noble.stopScanning();
      }
    });

    noble.on('discover', function(peripheral) {
        console.log('Found device with local name: ' + peripheral.advertisement.localName);
        console.log('advertising the following service uuid\'s: ' + peripheral.advertisement.serviceUuids);
        console.log();
    });
  
__Options on ```startScanning```__

    var serviceUuids = ['<service uuid>', ...]; // only scan for devices advertising these service UUID's (default or empty array => any peripherals
    var allowDuplicates = true; // allow duplicate peripheral to be returned (default false)  

    noble.startScanning(serviceUuids, allowDuplicates);

