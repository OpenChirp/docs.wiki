**TODO: Populate this page with more examples with return values as well...**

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