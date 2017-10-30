# Pycom LoPy Module with OpenChirp

The [LoPy](https://pycom.io/product/lopy/) from Pycom is a great module that mates an ESP32 processor running Python with LoRa, WiFi and BLE radios. Its super easy to quickly get going with the ability to send an receive using an onboard Python interpreter. This page describes how to setup and install a board with OpenChirp. Its worth noting that while this is an easy way to get going quickly its unclear how power efficient the ESP32 running Python is in its current form.  We are doing some testing, but its likely not as efficient as boards that are optimized specifically for power.  Below is a photo of the LoPy with a standard I/O expansion kit for connecting to GPIO.

![LoPy Image](https://github.com/OpenChirp/docs/blob/master/device-tutorial/lopy-sm.jpg)

## Setup your LoPy
1. Download the pycom software from [pycom's website ](https://docs.pycom.io/chapter/gettingstarted/installation/firmwaretool.html) to update the LoPy firmware (optional)
2. Install ATOM as described in the [LoPy Install Instructions](https://docs.pycom.io/chapter/gettingstarted/installation/pymakr.html)

## Setup the Firmware on the LoPy

**Under Construction**
This section needs to talk about cloning a LoPy demo app and setting the right parameters.  One tricky thing was reading the DevID, so talk about that...

## Get the LoPy on OpenChirp

**Under Construction**
Start off by adding a demo template device here, then they can skip to step 3 to finish it off

Skip to Step 3 in the [LoRa Device Tutorial](LoRa-Device-Tutorial) to walk through setting it up on OpenChirp.  Remember that we need the `DevID` from your node and you have to generate a `AppEUI` and `AppKey` for your devices.