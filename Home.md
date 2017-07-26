## What is SMURF?
_**SMURF**_ stands for **S**ensor **M**essage **U**niversal **R**_ead **F**ormat. Savi uses it to designate data that is not only wrapped in our SMF hyper-schema, but also includes the entire sensor "read" in our Universal Read Markup format:

* Paired with "things of consequence" and
* Comprised of canonical sensor analytics based attribute objects (e.g. geolocation data, lineage timestamps, canonical events, measures and computations)

A single SMF Universal Read (i.e., a single SMURF) is a single transmission of data from a device, system, etc. SMURF is derived from several sources, including: Android's sensor and GPS libraries; the SenML IETF collaboration between Cisco, Ericsson and Sensinode; ANSI EDI; and SAP's Transportation and Supply Chain modules. It has amended the design patterns of Android and SenML to allow higher performance when processed by Apache Spark (the most popular analytics open source package in history) and Apache Parquet.

## Why Did We Define "Yet Another Standard"?
We wanted a standard that was independent of:

* Devices (sensors, actuators, etc.)
* IoT thing types taxonomies (e.g., vessels, equipment, smartphones) 
* System platforms (ERP, TMS, WMS systems)
* Languages and Operating Systems

We originally wanted to use SenML, but that standard became defunct. As such, we adopted the best of that, combined with the best of others, and implemented it.

## Design Paradigm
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

See below for a overview of each SMURF object