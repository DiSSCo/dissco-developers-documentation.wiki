

## DiSSCo Digital Specimen PID LifeCycle 

In our deliverable [D7.1](https://doi.org/10.3897/arphapreprints.e107168), part of the [BiCiKL](https://bicikl-project.eu/) project focusing on developing a pan-European PID system for Digital Specimens, we proposed a concept for managing the lifecycle of Persistent Identifiers (PIDs). This concept is in line with the best practices in PID management of scholarly communication and other research outputs.



>PID lifecycles, similar to data life cycles, are important concepts to accommodate different objects and workflow processes. These life cycles will be recorded as pidStatus in the PID record. 


Our current (as of July 2024) PID status implementation: 


| PID Status             | Desc | Notes |
| :---------------- | :------: | ----: |
| Draft       |  Draft status means the PID record is not published and findable in the Digital Specimen repository.    |  |
| Active           | PIDs are registered and indexed in the Digital Specimen repository.   |  |
| Failed           | Indicates that the PID creation process failed and the PID record was not published.   |  |
| Tombstone          | Digital object has been tombstoned   |  |


### Happy flow: 
#### New Digital Specimen creation: 

1. Specimen record is ingested. 
2. PID service is called.
3. If PID string does not exist, the string is created (this is part of the PID "minting" and "registration" process). 
4. Digital Specimen creation process also includes assigning a FDO Profile. This means that a FDO Record is created along with the PID string. 
6. Based on the workflow, a PID status is assigned.


#### Rollback and failure 

We record failed status but there's no PID record publihsed with such status in order not to clutter the system. 

1. Specimen record is ingested. 
2. If ingestion fails downstream, the [handle manager](https://github.com/DiSSCo/handle-manager) removes the PID record from the database. 
3. This also means that the digital specimen fails to be indexed in Elasticsearch
4. The handle API deletes the records it created before the records are published, so no failed PIDs are released at all.

#### FDO Record 

To work with the PID during any lifecycle, we will need to register the value with the Handle system. This requires a minimal FDO Record. 

FDO Record are metadata inserted into the PID system and it represents a specific digital object using a particular FDO Profile. FDO Profiles can applied to multiple FDOs, but an FDO Record provides specific key-value pairs of attributes that show the values associated with those attributes for a particular FDO.

We need to ensure that the string is not taken to avoid duplication. 



#### Draft 
TODO: Minimum FDO Record for **Draft** PID 

Policy: Can Draft PIDs be deleted? 

#### Active 
 
Minimum FDO Record for **Active** PID 

- fdoProfile
- digitalObjectType
- digitalObjectName
- pid
- pidIssuer
- pidIssuerName
- issuedForAgent
- issuedForAgentName
- pidRecordIssueDate
- pidRecordIssueNumber
- structuralType
- pidStatus

Active PIDs cannot be deleted. They will be tomstoned 

### Tombstone 

We created a separate digital object (schema)[https://schemas.dissco.tech/schemas/fdo-type/shared-model/latest/tombstone-metadata.json] for tomstoned object. The metadata here will contain information on why, when and by whom a digital object was tombstoned.

We also have a (schema)[https://schemas.dissco.tech/schemas/fdo-profile/tombstone/latest/tombstone-request.json] for requests to tombstone resources to DiSSCo PID API. 


#### Other statuses 

PID string can be generated ahead of time to reserve. But this has not been implemented yet. 


Based on specific use cases we can also have: Retired, Obsolete, Merged, Split

### Data Flow diagram: 

```mermaid
---
title: DiSSCo Digital Specimen PID Lifecycle
---  
flowchart 
subgraph "Happy Flow" 
direction LR
style A fill:#f9f,stroke:#333,stroke-width:4px
style B fill:#0ff,stroke:#132,stroke-width:4px
    A[/Specimen Record/] -->|Data Ingestion| B(De-dup Check)
    B --> C{PID exists?}
    C --> |No| D
    C --> |Yes| I{Check request type, if UPSERT}
    I --> |Yes| H{Update PID record}
    I --> |No| K{Reject request}
    H --> |set status| J{Active/Draft}
    D{Create PID String, Assign FDO Profile}
    D --> E{Assign Status}
    E --> Reserved
    E --> F[Active]
    E --> Draft
    F --> G{Data Curation}
    G --> Tombstoned
end 
subgraph "Rollback/Failure" 
A1[/Specimen Record/] -->|Data Ingestion| B1(De-dup Check)
B1 --> |External Failures/Errors| C2{Check Error Status}
C2 --> D2{Delete PID String}
end
```

