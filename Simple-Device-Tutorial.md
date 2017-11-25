This page will walk you through creating and passing data through your first device using the OpenChirp web portal.  In this example, we create a coffee machine that has a temperature sensor, a temperature set point and a pump for water.  You will see how to create a sensor with associated MQTT end-point, define transducers, define and execute commands and visualize the output. It is important to remember that everything the web portal is doing is using the [REST API](https://openchirp.github.io/api_doc/) that is easily accessible to programs and scripts.

## Overview
1. [WebPortal Overview](#webportal-overview)
2. [PubSub Interface](#pubsub-interface)
3. [Export Time Series Data from Command line](#export-time-series-data-from-command-line)

## WebPortal Overview
1. Log into OpenChirp using your Google ID (step 1)
2. Create a Device (steps 2-6)
3. Add Transducers (steps 7-9)
4. Add Commands (steps 10-13)
5. Linking Services (steps 13-15)
6. Execute Commands (step 16)
7. Visualize Stored Data (steps 17-18)
8. Generate a Device Token (step 19)

## Detailed Steps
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
 

7. Click over to the "Transducer" tab to add a sensor to your device.  Enter a name ("temperature") and units ("Celsius") followed by the "+" symbol to add the transducer. 

   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide06.png" align="top" >
 

8. Next add an actuator ("temperature set point") by enabling the actuation tab followed by the "+".

   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide07.png" align="top"  >

 
9. Add multiple sensors and actuators that define your device. 

   <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide08.png" align="top"  >
 

10. Next click on the "Commands" tab to add commands to your device.  These are short cuts that can be used to launch common actuations.

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide09.png" align="top"  >

 

11. Enter a name ("Hot") for the command along with a value ("86") and actuator followed by the "+"

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide10.png" align="top"  >
 

12. Enter a number of other commands as needed.  You will want at least two different values for one actuator (name="Cold",value="22") to see the value change for this demonstration.

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide11.png" align="top"  >
 

13. Next we need to add a service to store the data.  Services can also do things like link your device or gateway to a LoRa Network.  Click on the "Service" tab and then the "Link Service" button

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide12.png" align="top"  >
 

14. Select the Time Series Database and note that each service shows the permissions needed for your device.

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide13.png" align="top"  >
 

15. You will see the service linked like below

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide14.png" align="top"  >
 

16. Next, go back to the "Commands" tab and run a few commands.  Make sure to wait a few seconds between each click since the events are timestamped at a 1 second granularity by default.  Make sure to run at least one actuator across a variety of levels so that you make a visible change that can be view on a graph.  When running these commands, you can also see the values getting published over MQTT (described in more detail below).

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide15.png" align="top"  >
 

17. Click on the "Visualize" tab and then click and drag around any small part of data.  By default the graph loads the last 24 hours of data.  You can double click on a graph to zoom out.

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide18.png" align="top"  >
 

18. Once zoomed in, you should see a time series of the actuations.

    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide19.png" align="top"  >
 


19. The "Security" tab has a variety of properties that can be used to control who or what has access to the device.  The "Generate Token" tab will create a Device Token that you can use to access this device end-point (only) over MQTT.  You can also generate a User Token that can access all of your devices over MQTT.
    <img src="https://raw.githubusercontent.com/OpenChirp/docs/master/simple-demo/imgs/Slide20.png" align="top"  >
 

## PubSub Interface

1. Generate Device Token
2. Access MQTT Feed
3. Publish/Subscribe from the command line

For more information on how to do these, please refer to the [PubSub Overview](spubsub-overview) page.

## Export Time Series Data from Command line

You can use the REST interface to request time series data from transducers.  Below is an example for exporting all time series data from a transducer using the command line _curl_ tool:

```text
curl -u ID:TOKEN -G "http://openchirp.andrew.cmu.edu:7000/api/
device/DEVICE_ID/transducer/TRANSDUCER_ID"
```

where **_ID_** is either a user (someone<span></span>@gmail.com), device or service ID and **_TOKEN_** is the associated token. User tokens can be generated from the profile page and device tokens from the device's security tab.  **_DEVICE_ID_** / **_TRANSDUCER_ID_** are the IDs of the target device and transducer.

Just as a reminder, **_transducerID_** can easily be found from a device using:

```text
curl -u ID:TOKEN -G "http://openchirp.andrew.cmu.edu:7000/api/
device/DEVICE_ID/transducer/"
```

You can query at different resolutions and across different time ranges as described here: https://openchirp.github.io/api_doc/#get-values-from-a-transducer