When setting up a LoRa client device, you need to do five main steps:
1. Setup the firmware on the specific device and get the LoRa `DevID` (specific to device, see below)
2. Create a description for the device in OpenChirp (described in [Device Tutorial](Devices))
3. Add the LoraWAN service in OpenChirp and input the `DevID`
4. Add a TimeSeries datastore service
5. Add a decoder service ([Byte Translator](ByteTranslator) or [Easybits](Easybits))

### Step 1: Load firmware onto your device

The most important aspect of the firmware on your device will be retrieving its `DevID` and setting an appropriate `AppEUI` and `AppKey`.  The `DevID` is used to tell the network to look for your device.  The `AppEUI` and `AppKey` are used for the network to correctly authenticate to your device.  In OpenChirp you can set your own `AppEUI` and `AppKey` when linking in your device.  The `DevID` comes from the device itself.

A typical `AppEUI` is a 16 digit hex number like `0000000000000000` and typical `AppKey` is a 24 digit random hex string like `11B0282A189465B0B4D2D8C7FA38548C`.  Both can be shared across all of your devices, but the `DevID` is unique for each device.

Though the firmware is specific to your device, here are some common devices with examples that work with OpenChirp:
 * [PyCom LoPy](Pycom-LoPy)
 * [LoRaBUG](LoRaBUG)
 * [MultiTech Mdot](Mdot)

### Step 2: Create a device in OpenChirp
Creating a LoRa client device is the same as creating any other OpenChirp device.  Please follow the [Device Tutorial](Devices).

### Step 3: Adding the LoraWAN service
Once you have a device in hand with its `DevID` and you have created an OpenChirp Device with a known end point, you need to add the LoRaWAN service. 

Go to your device and click on the "Services" tab at the top.  Enter the parameters as shown below:
![LoRaWAN Service Parameters](https://github.com/OpenChirp/docs/blob/master/device-tutorial/lorawan-service-an.png)

Once your device has joined the network, you can refresh your browser and see the updated status as shown below:

![LoRaWAN success](https://github.com/OpenChirp/docs/blob/master/device-tutorial/lorawan-success.png)

### Step 4: Adding a Timeseries Datastore

At this point, you can also add the `TimeSeries Datastore` service (no parameters required) and see if your base64 encoded messages are appearing in `rawrx` in the `Transducer` tab.  A timeseries data store must be added to automatically populate the transducer when data arrives.   At this point, if you see base64 data, you have successfully linked your device!

### Step 5: Adding a packet decoder



