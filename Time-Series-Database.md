# Overview
You can use the REST interface to request time series data from transducers as described here:

https://openchirp.github.io/api_doc/#get-values-from-a-transducer

Below is an example for exporting all time series data from a transducer using the command line _curl_ tool:

```bash
curl -u ID:TOKEN -G https://api.openchirp.io/apiv1/device/DEVICE_ID/transducer/TRANSDUCER_ID
```

where **_ID_** is either a user (someone<span></span>@gmail.com), device or service ID and **_TOKEN_** is the associated token. User tokens can be generated from the profile page and device tokens from the device's security tab.  **_DEVICE_ID_** / **_TRANSDUCER_ID_** are the IDs of the target device and transducer.

Just as a reminder, **_transducerID_** can easily be found from a device using:

```bash
curl -u ID:TOKEN -G https://api.openchirp.io/apiv1/device/DEVICE_ID
```

# JSON Data Request

```bash
curl -u ID:TOKEN https://api.openchirp.io/apiv1/device/DEVICE_ID/transducer/TRANSDUCER_ID"
```

# CSV Data Request

```bash
curl -u ID:TOKEN -H "Content-Type: text/csv" https://api.openchirp.io/apiv1/device/DEVICE_ID/transducer/TRANSDUCER_ID"
```