# **Thank you for your interest. This document is still a work in progress. If you are interested in adapting an existing service for DiSSCo, please reach out to the team directly.**

## Introduction

Machine Annotation Services, or MASs, are computational services that annotate digital specimens and/or associated media. 

DiSSCo has developed some example MASs, available [here](https://github.com/DiSSCo/demo-enrichment-service-image). 

This documentation describes annotations on "DiSSCO resources." These digital objects may be Digital Specimens or Digital Media Objects. 


## Registering a MAS

In order for DiSSCo to utilize a MAS, it must be containerized and available in a public container registry. 

MAS providers may register MASs at https://orchestration.dissco.tech/. 

Upon registration, a MAS provider may set filters for what kind of objects it annotates. The filters must be provided in JSON format. For example, a MAS that annotates objects of type https://doi.org/21.T11148/894b1e6cad57e921764e (digital specimens) in the geological field may have the filter: 

```
{
  "$.ods:type": [
    "https://doi.org/21.T11148/894b1e6cad57e921764e"
  ],
  "$.ods:topicDiscipline": [
    "Astrogeology",
    "Geology",
    "Palaeontology",
    "Other Geodiversity",
    "Unclassified"
  ]
}
```

If a MAS applies a filter, the MAS will only be available for resources that meet the criteria. It is strongly recommended to include filters.  

## Data Models

Digital Specimens and Annotations are implemented using the openDS data model. More information can be found on the [openDS GitHub](https://github.com/DiSSCo/openDS/). Json schemas are served at https://schemas.dissco.tech/. 


## Annotation Pipeline

DiSSCo communicates with MASs via a Kakfka queue. A user schedules a MAS through the [DiSSCover plantform](https://sandbox.dissco.tech/), and DiSSCo sends a Kafka message to the appropriate MAS. 

Each scheduled MAS is assigned a jobId, which is included in the Kafka message. This must be returned to DiSSCo unaltered. The kafka message is sent as a JSON in the following structure:

```
{
  "jobId": "20.5000.1025/ABC-123-XYZ",
  "object": {
    "digitalSpecimen": {
      
    }
  }
}

```

The MAS returns its annotations in the form of an AnnotationEvent, which has the following structure:

```
{
  "jobId": "20.5000.1025/ABC-123-XYZ",
  "annotations": [
    {},
    {}
  ],
  "batchMetadata": {
    
  }
}
```

Where "jobId" is the unaltered jobId from the triggering Kafka message, "annotations" is a list of one or more annotations adhering to the [annotation data model](https://schemas.dissco.tech/schemas/annotations/0.1.0/annotation.json), and "batchMetadata" is an optional field describing the property used to create the annotation, described in the next section. 

### Batching Annotations

A MAS provider has the choice of allowing their service to facilitate batch annotations. Batch annotations are useful for services that may be applied to multiple specimens and reduce computational consumption. Instead of running a MAS multiple times, DiSSCo locates resources with the same input, which would result in the same result as running the MAS, and applies the annotation to these resources. 

If a MAS will always return the same output from a given input, it is possible to find all resources that meet that criteria and annotate those with the same annotation. For instance, a MAS that uses `occurrences.location.locality` to annotate the field `occurrences.location.georeference`, as is the case for the [Mindat Georeferencing MAS](https://github.com/DiSSCo/demo-enrichment-service-image/tree/main/mindat-georeferencing). 

If provided, the field "batchMetadata" must include exactly one field in JSON Path dot notation and the value of that field the MAS used to calculate its result. 


```
{
    "digitalSpecimenWrapper.occurrences[1].location.georeference.dwc:decimalLatitude":52.3676
}
```

**It is the responsibility of the MAS provider to ensure accuracy in the batch metadata.** We currently only support a single field in the batchMetadata field. If a MAS derives its result based on multiple fields, it is not possible to utilize batching. 

Batching can only be done if the MAS sends annotations of one Type of object in one event - either Digital Specimens OR Media Objects. 

