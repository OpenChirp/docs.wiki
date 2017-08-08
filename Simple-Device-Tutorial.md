This page will walk you through creating and passing data through your first device using the OpenChirp web portal.  In this example, we create a coffee machine that has a temperature sensor, a temperature set point and a pump for water.  You will see how to create a sensor with associated MQTT end-point, define transducers, define and execute commands and visualize the output. It is important to remember that everything the web portal is doing is using the [REST API](https://openchirp.github.io/api_doc/) that is easily accessible to programs and scripts.

## Overview of Steps
1. Log into OpenChirp using your Google ID (step 1)
2. Create a Device (steps 2-6)
3. Add Transducers (steps 7-9)
4. Add Commands (steps 10-13)
5. Linking Services (steps 14-16)
6. Execute Commands (step 17)
7. Visualize Stored Data (steps 18-19)
8. Generate a Device Token (step 20)

## Detailed Steps
1. Log into OpenChirp using your Google ID

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide00.png" align="top" height="400" >


2. Click on your user name in the upper right corner

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide01.png" align="top" height="450" >


3. Click on "My Devices"

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide02.png" align="top" height="450" >


4. Click on "New Device" to create a new device instance

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide03.png" align="top" height="450" >


5. Type in a name for your device and click "Add Device"

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide04.png" align="top" height="450" >


6. The OpenChirp Portal create a device with the following MQTT End-Point.
  
   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide05.png" align="top" height="450" >
 

7. Click over to the "Transducer" tab to add a sensor to your device.  Enter a name and units followed by the "+" symbol to add the transducer. 

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide06.png" align="top" height="450" >
 

8. Next add an actuator by enabling the actuation tab followed by the "+".

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide07.png" align="top" height="450" >

 
9. Add multiple sensors and actuators that define your device. 

   <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide08.png" align="top" height="450" >
 

10. Next click on the "Commands" tab to add commands to your device.  These are short cuts that can be used to launch common actuations.

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide09.png" align="top" height="450" >

 
11. Next click on the "Commands" tab to add commands to your device.  These are short cuts that can be used to launch common actuations.

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide09.png" align="top" height="450" >
 

12. Enter a name for the command along with a value and actuator followed by the "+"

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide10.png" align="top" height="450" >
 

13. Enter a number of other commands as needed.  You will want at least two different values for one actuator to see the value change for this demonstration.

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide11.png" align="top" height="450" >
 

14. Next we need to add a service to store the data.  Services can also do things like link your device or gateway to a LoRa Network.  Click on the "Service" tab and then the "Link Service" button

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide12.png" align="top" height="450" >
 

15. Select the Time Series Database and note that each service shows the permissions needed for your device.

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide13.png" align="top" height="450" >
 

16. You will see the service linked like below

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide14.png" align="top" height="450" >
 

17. Next, go back to the "Commands" tab and run a few commands.  Make sure to wait a few seconds between each click since the events are timestamped at a 1 second granularity by default.  Make sure to run at least one actuator across a variety of levels so that you make a visible change that can be view on a graph.  When running these commands, you can also see the values getting published over MQTT (described in more detail below).

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide15.png" align="top" height="450" >
 

18. Click on the "Visualize" tab and then click and drag around any small part of data.  By default the graph loads the last 24 hours of data.  You can double click on a graph to zoom out.

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide18.png" align="top" height="450" >
 

19. Once zoomed in, you should see a time series of the actuations.

    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide19.png" align="top" height="450" >
 


20. The "Security" tab has a variety of properties that can be used to control who or what has access to the device.  The "Generate Token" tab will create a Device Token that you can use to access this device end-point (only) over MQTT.  You can also generate a User Token that can access all of your devices over MQTT.
    <img src="https://github.com/OpenChirp/docs/raw/master/simple-demo/imgs/Slide20.png" align="top" height="450" >
 

## Stand Alone Device
1. Generate Device Token
2. Access MQTT Feed
3. Publish/Subscribe from the command line