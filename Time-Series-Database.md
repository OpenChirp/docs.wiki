# Overview
You can use the REST interface to request time series data from transducers as described here:

https://openchirp.github.io/api_doc/#get-values-from-a-transducer

Below are two examples of exporting all time-series data from a transducer using the command line _curl_ tool:

## CSV Data Returned

```bash
curl -u ID:TOKEN -H "Content-Type: text/csv" https://api.openchirp.io/apiv1/device/DEVICE_ID/transducer/TRANSDUCER_NAME
```

## JSON Data Returned

```bash
curl -u ID:TOKEN https://api.openchirp.io/apiv1/device/DEVICE_ID/transducer/TRANSDUCER_NAME
```

Typically **_ID_** is a _User ID_ (someone@gmail.com) and **_TOKEN_** is the associated _User Token_. See the [Generate User Token Tutorial](https://github.com/OpenChirp/docs/wiki/generate-user-token) for more detail.
**_DEVICE_ID_** is the ID of the target device and **_TRANSDUCER_NAME_** is the name of the transducer you want data for, like `temperature`.


# Parsing Timestamps

When data is returned as CSV, influx returns timestamps in nanoseconds since unix epoch.