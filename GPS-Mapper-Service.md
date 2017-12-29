The GPS mapper service allows your transducer to show up on the OpenChirp public map. You can add the GPS Mapping service to any device and it will monitor the "latitude", "longitude" and/or "gps" transducers for your device and update its position accordingly.  You can click anywhere on the map to pull up a GPS coordinate.

**Providing a transducer with a location is easy:**
1. Go to your device and click on the "Services" tab
2. Click "Link Service" and scroll down to "GPS Mapping"
3. The configuration will ask you for the "Marker Type".  This is used to set the color and layer for your device.  Currently we only support "Gateway" for gateway devices or any other name for a transducer.  You can also leave the field blank, but the name you enter will be the prefix to your transducer's name in the popup on the map
4. Now click on the "Transducers" tab and add a "latitude" and "longitude" transducers.  The units don't matter, but we often use "gps".  Make sure to select "Actuable" if you want to use a command to manually set the location.
5. Click on the "Command" tab and add a command that sets a value for your latitude and longitude.  Press the "Run" command and wait a few seconds to refresh the map
6. Thats it! 


**Other notes:**
1. Removing the service will remove your device from the map.  Feel free to add and remove as often as you like.
2. You can also create a transducer called "gps" and put coordinates in as lat,lon.  For example "40.44,-79.94", without the quotes would be a valid GPS coordinate
3. We filter out coordinates with 0 in the lat or lon
4. Some devices like gateways will automatically publish latitude and longitude values, so its easy to place them on the map by adding the service


## GPS Mapper Service Internals

GPS mapper is built using the OpenChirp golang framework.  The framework subscribes to the latitude, longitude and gps channels of any device added.  It then generates a static website that uses leaflet's map interface.  Every 10 seconds it generates a file called "oc-geojson.js" that is read by our "index.html" file.  The framework keeps a local copy of all coordinates and names in a file called "gpsDB.dat" that is loaded upon restart and updated every time a static map is generated. 

When configuring the service make sure to add a Device configuration for "Marker Type" which is used internal to decide about the marker color or layer.