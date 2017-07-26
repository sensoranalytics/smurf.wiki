Component objects used to build the [Universal SMF Read](https://github.com/sensoranalytics/smurf/wiki). Several of these components are built using our underlying SMURF Primitives. 

## SmfPairedThings <a id="SmfPairedThings"></a>
A sensor event or measure by itself is meaningless. Pairing an event to logistics plans, physical things, workforce objects, locations and time adds significant value for analytic processing (i.e., we can process a `ParentSealTamper` for Sensor X, on Vessel Y, during Shipment Z.

A `SmfPairedThings` object lists the IDs of the things (e.g., physical, logistic or workforce things) paired to the read. This allows analytic processing to logically join the SMURF's geolocation, events and measures to "Things of Consequence" for complex event processing, analytics, machine learning model development, etc.

(Note that some ID fields have a suffix of "Id" some others do not.)
```javascript
{  
  "paired": {
    "shipper": "FOO",                  // Shippers affiliate ID
    "carrier": "BAR",                  // Carrier's affiliate ID
    "operator": "XYZA",                // Operator's affiliate ID. Used for non-Shipment things
    "shipmentId": "03133",             // Shipment ID the events and measures are regarding
    "vesselId": "ABC-123",             // ID of vessel the events and measures are regarding
    "systemId": "A7Z",                 // ID of system that is source of the event, if applicable
    "deviceId": "86506702297529",      // ID of master device that is the sender of the event, if applicable
    "deviceMake": "sensor-savi-locate" // Canonical Make of device in kebab-case
  }
}
```

