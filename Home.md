<a href="http://www.openchirp.io"><img src="https://raw.githubusercontent.com/OpenChirp/docs/master/openchirp-text.png" align="top" height="100" ></a>

OpenChirp is a management framework on top of LoRaWAN that provides data context, storage, visualization, and access control over the web. OpenChirp is currently powering a LoRaWAN Network at Carnegie Mellon University that also spans large portions of the City of Pittsburgh. You can expand the OpenChirp network by using our software to connect your own LoRa base station.

## Overview
<a href="http://www.openchirp.io"><img src="https://github.com/OpenChirp/docs/blob/master/oc-overview.png?raw=true" align="top" height="400" ></a>

The OpenChirp Architecture is split into two main components: a control plane and a data plane. The control plane is exposed through a REST interface and is used to create devices, define their properties, and to manage who or what has access to them.  The data plane uses MQTT to allow access to real-time data streams using a publish subscriber model. Each device created by the control plane has a corresponding MQTT end-point.

### Devices

Devices are defined as a set of _Transducers_ and _Commands_.  Each devices has an MQTT end-point (openchirp/devices/UID) and a set of key / value pair properties.  These properties can be used to keep track of additional information that might be used to describe a device. Transducers are used to represent each sensor or actuator associated with the device and can be found inside each device within the MQTT tree.  They are have a few properties such as _Name_, _Unit_, _Actuation Flag_, _Value_ and a server _timestamp_ for when they were last updated.  The _Unit_ is a human readable tag that we suggest is represented by a metric SI value whenever possible.  Sometimes units can be described as types like "binary" or "enumeration".  The _Actuation Flag_ describes if the transducers is a sensor or actuator, since only actuators can be connected with a _Command_. A _Command_ is a simple macro used to link a common actuation value with a transducer.  For example, "Light On" might be an alias for passing the value 1 to a binary light actuator.  In a more complex example, "Light On" could capture an arbitrarily complex JSON message that needs to be published to a device's transducer.  Commands are useful within the OpenChirp web portal for performing quick actuations and can also be represented by a public URL link to share with outside applications.  

### Services

TBA

### Security

TBA

## Quick Links:
* REST API Documentation: https://openchirp.github.io/api_doc/