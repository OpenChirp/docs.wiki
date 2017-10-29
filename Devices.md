Devices are sensors or actuators that you want to connect to OpenChirp.  Most of OpenChirp was designed around connecting LP-WAN devices, but it is also possible to create any sort of IP connected device that can communicate using either REST or MQTT.  When you create a device, you need to define a set of attributes like properties, transducers, commands and services within the OpenChirp framework that help you link raw values with actual human readable sensor streams. 

When a create a device, OpenChirp gives you an `MQTT Endpoint` that can be used to address your device.  The endpoint also contains your `DeviceID` which is the last numerical part of the endpoint and often used as a user name for your device when connecting. You can also generate at `Device Token` that is used as the corresponding password for your device. 

Here are some common devices that work with OpenChirp:

 * [LoRaBUG](LoRaBUG)
 * [PyCom LoPy](Pycom-LoPy)
 * [MultiTech Mdot](Mdot)

# Create an OpenChirp Device
1. Log into OpenChirp using your Google ID

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide00.png" align="top" height="400" >


2. Click on your user name in the upper right corner

   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide01.png" align="top"  >

3. Click on "My Devices"

   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide02.png" align="top"  >


4. Click on "New Device" to create a new device instance

   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide03.png" align="top"  >


5. Type in a name ("coffee machine") for your device and click "Add Device"

   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide04.png" align="top"  >


6. The OpenChirp Portal create a device with the following MQTT End-Point.
  
   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide05.png" align="top"  >

# Generate Device Token
1. Navigate to the `Security` tab  
   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/device-tutorial/security-tab-notoken.png" align="top"  >

2. Click `Generate` in the `Device Token` menu. It will then present to you your device token.
  
   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/device-tutorial/security-tab-generate.png" align="top"  >

3. Once generated, the token cannot be retrieved again.
  
   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/device-tutorial/security-tab-generated.png" align="top"  >

Remember that your Device's "user name" when connecting is the DeviceID that can be found as part of your endpoint:

![Device ID](https://github.com/OpenChirp/docs/blob/master/device-tutorial/device-id.png)