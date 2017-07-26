## What is SMURF?
_**SMURF**_ stands for **S**ensor **M**essage **U**niversal **R**_ead **F**ormat. It is a open, human-readable hyper-schema used to encode and transmit sensor-related information about "things" (as in Internet-connected "things" or IoT).

A single SMF Universal Read (i.e., a single SMURF) is a single transmission of data from a device, system, etc. SMURF messages do not simply include events or measures from devices. They also include:
* Additional context information about the "things" the messages is about
* The time and geolocation lineage of the read
* Enriched computation generated as a result of the read

SMURF is derived from several sources, including: Android's sensor and GPS libraries; the SenML IETF collaboration between Cisco, Ericsson and Sensinode; ANSI EDI; and SAP's Transportation and Supply Chain modules. It has amended the design patterns of Android and SenML to allow higher performance when processed by Apache Spark (the most popular analytics open source package in history) and Apache Parquet.

### Why Did We Define "Yet Another Standard"?
We wanted a standard that was independent of:

* Devices (sensors, actuators, etc.)
* IoT thing types taxonomies (e.g., vessels, equipment, smartphones) 
* System platforms (ERP, TMS, WMS systems)
* Languages and Operating Systems

We originally wanted to use [SenML](https://tools.ietf.org/html/draft-jennings-core-senml-06), but that _proposed_ _draft_ standard became defunct. As such, we adopted the best of that, combined with the best of others, and implemented it.

### Design Paradigm
Design Paradigm
All SMURFs are serialized in JSON<sup>1</sup>. SMURF objects should tolerate the addition of new fields and variance in ordering of fields with ease. Not all fields appear in all contexts. It is safe to consider a nulled field, an empty set, and the absence of a field as the same thing. In addition SMURF consumers can assume that SMURF data is valid and complete for analyzing events, measures and computations.

><sup>1</sup>JSON serialization enables consumers of SMURF to easily use other preferred protocols with minimal coding. Examples include Apache Avro, Apache Parquet, Google ProtoBuf, and W3C XML.

## Base SMURF Format
A generic SMURF is comprised as follows:

```javascript
{
  "version": "1.0.0",     // SMURF Version
  "paired": {},           // 1 smfPairedThings object to show what the SMURF is about
  "timestamp": {},        // 1 smfTimestamp object to show the SMURF lineage
  "geolocation": {},      // Zero-or-1 smfGeolocation object
  "events": {},           // Zero-or-1 smfSensorEvent object
  "measures": {},         // Zero-or-1 smfSensorMeasure object
  "thingMetaData": {},    // Zero-or-1 smfThingMetaData object
  "thingStatus": {}       // Zero-or-1 smfThingStatus object
  "computations": {}      // Zero-or-1 smfComputations object
  }
```

See below for a overview of each SMURF object:

### Version
The version of SMURF we are using. Used to assure compatibility across changes. Savi uses the [SemVer]() standard for versioning.

### Paired Things
> **Relationship:** Each SMURF will have 1-and-only-1 **pairedThings** object.

All the things (e.g., shipments, vessels) this universal read's data is paired with. This is critical to logically "join" the SMURF's events and/or measures for state computations, analytics, etc. Think of the attributes in paired things as Star-schema dimensions for OLAP or Graph analysis.

_See [SMF Paired Things]() for more details._

### Timestamp
> *Relationship:* Each SMURF has 1-and-only-1 **timestamp** object.

Each timestamp is an SmfTimestamp object containing the lineage of the read:

* When it actually occurred
* When it was collected (by the device or system)
* When it was received by Savi
* When it was processed<sup>2</sup>

><sup>2</sup>For exported data, processed time will be the time we made the data available for export

_See [SMF Timestamp]() for more details._

### Geolocation
> *Relationship:* Each SMURF has Zero-or-1 geolocation object.

The geolocation indicates where the pairedThings were as of the timestamp. The geolocation also contains source-specific data on how it was obtained. Sometimes we do not have a location for a "thing" at a given point in time (i.e., a given "timestamp"). In these cases, we will have no geolocation attribute. However, a given thing cannot happen at two different places (i.e., geolocations) at the same time (timestamps). Hence the zero-or-1 relationship. 

_See [SMF Geolocation]() for more information._

### Events
> *Relationships:* Each SMURF has 1 array of Zero-to-Many Events. If the SMURF has no Events it must have Measures (see next). A SMURF can have _both_ Events and Measures

Each SMURF will have an array of Zero-or-1 Events that indicate what _Canonical SMF Event(s)_ occurred for the given SmfPairedThings at the given SmfGeolocation (if this is available) as of the given SmfTimestamp. Each Event is discrete (i.e., it it exists, it happened). Each is identified as a Canonical SMURF Event name (e.g., `StationaryStart`).

_See [SMF Events]() and our library of [Canonical SMURF Events]() for more information._

### Measures
> *Relationships:* Each SMURF has 1 array of Zero-or-Many Measures. If the SMURF has no Measures it must have Events (see previous). A SMURF can have _both_ Events and Measures

Each SMURF will have an array of Zero-or-1 Measures that indicate what SMF Measure(s) were recorded for the SmfPairedThings. Each SMF Measure is continuous (SMF supports scalar- and vector-based measures). If it exists in the measures dictionary, then it was measured and recorded. Each is identified as a Canonical SMURF Measure name (e.g., `BatteryLevel`).

However, unlike Events, each SMF Universal Read can contain multiple readings, from multiple devices, over multiple periods of times (e.g., logger batches and micro-batches from sensor mesh networks). As such, each measure entry includes the ID of the device that recorded it as well as the date-time when it was recorded. The SMURF-level timestamp indicates when all the measures were collected and transmitted. Similarly the SMURF-level geolocation indicates where this transmission occurred.

_See [SMF Measures]() and our library of [Canonical SMURF Measures]() for more information._

### Thing MetaData
> *Relationships:* Each SMURF has 1 array of Zero-to-Many ThingMetaData objects.

Sometimes we have metadata about the things that are paired to the SMURF. This typically describes the composition of the paired "thing" (e.g., thingType, make, model, dimensions, etc.). This data can be useful in downstream processing.

_See [SMF Thing Metadata]() for more information._

### Thing Status
> *Relationships:* Each SMURF has 1 array of Zero-to-Many ThingStatus objects.

Sometimes we have status about the things that are paired to the SMURF that is independent of the events or measures associated with the SMURF (one example is device firmware version). This data can be useful in downstream processing.

_See [SMF Thing Status Data]() for more information._

### Computations
> *Relationships:* Each SMURF has 1 array of Zero-to-Many Computation objects.

Platforms (e.g., Savi's technology platform) can apply machine intelligence, machine learning, and other algorithmic computing to compute information about a "thing" based on new streaming data, "thing" state, and other context. The results of these computations can be exported along with the SMURF for downstream consumption.

_See [SMF Computations]() for more information._