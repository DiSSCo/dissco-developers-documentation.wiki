**FDO Profiles** describe the metadata attributes that comprise the record of a FAIR Digital Object (FDO). An FDO Profile lists all metadata attributes, specifying the expected types of values and their cardinality.

An **FDO Record** (often also called a PID Record) is an instantiation of an FDO Profile for a specific digital object. While an FDO Profile is generic and can be used for multiple FDOs, an FDO Record is specific, listing metadata attributes as key-value pairs that show the precise values for a particular FDO.

The digital object type defines what the object represents (e.g., a "Digital Specimen" or a "Dataset"), which is crucial for:

- Defining type-specific metadata attributes
- Determining allowed operations for that object type

The FDO Profile and object type are distinct but closely related concepts.

For more information see the [FDO Forum Specification page. ](https://fairdo.org/specifications/).
 

Current DiSSCo FAIR Digital Object (FDO) Types and Profiles:
| Type name | FDO Type | FDO Profile |
| -------- | ------- | ------- |
| Annotation | https://doi.org/21.T11148/cf458ca9ee1d44a5608f | https://doi.org/21.T11148/2e76f544229901c5a942 |
| Digital Media | https://doi.org/21.T11148/bbad8c4e101e8af01115 | https://doi.org/21.T11148/306452d0867adb910803 | 
| Digital Specimen | https://doi.org/21.T11148/894b1e6cad57e921764e | https://doi.org/21.T11148/d8de0819e144e4096645 |
| Create Update Tombstone Event | https://doi.org/21.T11148/d7570227982f70256af3 | https://doi.org/21.T11148/319f97a76ed4d17bac07 |
| Data Mapping | https://doi.org/21.T11148/ce794a6f4df42eb7e77e | https://doi.org/21.T11148/def2eba59562958fa4a0 |
| Source System | https://doi.org/21.T11148/23a63913d0c800609a50 | https://doi.org/21.T11148/417a4f472f60f7974c12 |
| Machine Annotation Service | https://doi.org/21.T11148/a369e128df5ef31044d4 | https://doi.org/21.T11148/22e71a0015cbcfba8ffa |
| Digital Object Identifier Kernel | N/A | https://doi.org/21.T11148/527856fd709ec8c5bc8c |
| Handle Kernel | N/A | https://doi.org/21.T11148/532ce6796e2828dd2be6 |


Note: The Types and Profiles in the registry link to the DiSSCo [schema](https://schemas.dissco.tech/) repository for corresponding JSON schemas.

