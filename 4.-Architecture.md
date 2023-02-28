# Core Services

## Persistent Identifier Infrastructure (PID Infrastructure)

DiSSCo uses the Handle System to resolve persistent identifiers, a global distributed system for resolving PIDs called Handles. A handle consists of two parts: a prefix and a suffix. When the Global Handle System receives a resolution request for a PID, it looks at the prefix and redirects to the Local Handle Server responsible for the management of that prefix (DiSSCo operates a Local Handle Server under the prefix `20.5000.1025/`). The Local Handle Server then uses the suffix of the Handle to identify the appropriate PID record, and redirects the user to the location stored in the PID record. 

DiSSCo is implementing FAIR Digital Object (FDO) Types for its digital objects. The Type of the digital object will determine what additional, machine-actionable information is stored in the PID record. The data model for these types is in ongoing development. 

DiSSCo's Local Handle Server is deployed on an EC2 Server on AWS and links with a PostgreSQL database. Handles can be created, updated, or archived using the DiSSCo Handle Manager API. 


## Translator Services

The translation layer is the first step in the data ingestion process and the first point of entry into the DiSSCo infrastructure. This service retrieves data from various sources in a variety of data formats (Darwin, ABCD, local formats, etc.) with a variety of data exchange formats (RDF, XML, JSON, YAML, etc.) and architectures (REST, GraphQL, gRPC, etc.). This means that there will be a multitude of translators, not just one. The hope is that there will be a limited set of differences so that generic translators can be used. In addition to translating the data, the translator services should also be equipped to add messages to relevant data enrichment queues so that these processes can be triggered for processed OpenDS.

The main functions of the translator services are to connect to the DiSSCo Facility and retrieve/receive the data. Then translate the data to valid openDS and publish the Digital Specimen to a queue.


## Processing Service

Once incoming data is translated into openDS, it enters the processing layer.  The processing service will validate and insert the openDS-compliant data into the data storage layer. It is the gatekeeper of the data storage layer; all modification actions on the data storage layer will need to go through the processing service. This means it will also need to check if an object is new, updated or unchanged and act accordingly.  

## Enrichment Services

The DiSSCo data enrichment layer is made up of several independent enrichment services augmenting openDS data. As a rule, all enrichment services take openDS as input and produce openDS as output. In this way, enrichment services are decoupled from the rest of the infrastructure, resulting in additional freedom and flexibility. 

The enrichment services are triggered by a message on a queue. This message contains the OpenDS data to be enriched. The DiSSCo development team will create a common library which will help with the retrieval, publishing and parsing of the messages. This way, the development of the enrichment services will only need to focus on the addition of information.

## Orchestration Service

The orchestration service is responsible for overseeing the pipelines for data retrieval and enrichment. This service ensures that other services are be triggered and their process will be monitored. To enable persistent storage of state, a storage solution will be used.

The orchestration frontend will provide administrators with the ability to schedule translator and/or enrichment services. The orchestration backend is responsible for triggering the requested services (coming from the frontend). It has two main paths, the scheduling of translator services and the triggering of enrichment services. 


## Digital Specimen Repositories

There are three layers of storage within DiSSCo. The most recent version of a Digital Specimen (i.e. active data) is stored in a PostgreSQL database. All information pertaining to the Digital Specimen, both harmonized and unharmonized, is stored in this database. 

Additionally, the harmonized data from the active Digital Specimen is stored in an ElasticSearch repository, allowing for rapid search functionality over harmonized data. Unharmonized data is not included in ElasticSearch to reduce the number of terms stored in the service, which would slow down performance.

Finally older versions of the Digital Specimens, as well as change logs, are stored in a MongoDB Document Store. Whenever a Digital Specimen is updated, its previous version is persisted in the Document Store. 

## Authentication and Authorization Infrastructure (AAI)

Authentication and authorization plays a key role for all services in the infrastructure. Authentication refers to the process of signing in as a registered user whereas authorization refers to the rights and permissions to perform certain actions a user has. From the user’s perspective it is desired that a user can login into all DiSSCo services with the same credentials (single sign on, SSO). Another important feature is identity and access management (IAM) which involves the management of a user’s details and permissions within the system.


## Indexing and API
API’s are essential for data accessibility and usability. The DiSSCo core infrastructure will expose its data via an API. This API is used both internally, for DiSSCo’s own data visualisation, as externally. This enables external users to access the data programmatically but also enables them to build their own data visualisation tools on top of the DiSSCo infrastructure.

The API will provide several endpoints, each based on the best practices coming from the JSON:API specification. An important set of endpoints will be the retrieval of the data, including bulk operations. However as several end user services will provide additional annotations, the API will also have endpoints for data annotation or suggested modifications.


# End-User Services

## Species Data Refinery (SDR)

The SDR provides an easy to deploy, open source, web-based interface to multiple workflows that enable a user to create new or enhance existing natural history specimen. For instance, it can facilitate bringing in domain-specific workflows for processing specimen images and extracting text and data from images. The SDR uses the [Galaxy workflow platform](https://galaxyproject.org/) as the basis for managing data analysis, and where possible, will use existing Galaxy community tools and approaches.

## DiSSCover-E and DiSSCover-M (Formally UCAS - Unified Curation and Annotation Service)

DiSSCover is a platform for DiSSCo to increase the value of specimen data through annotation by machines and subject matter experts. DiSSCover-E (Explore) is the main user interface for DiSSCo. It is a web-based platform for community members to explore and annotate digital specimens. DiSSCover-M enables machine annotations for automated data checking.

## European Loans and Visits System (ELViS)

This service provides a unified way to request visits, loans, and virtual access. Virtual access requests through ELViS including support for collaborating on VA ideas and proposal submission, providing on-demand digitization as a new type of access. 


## OpenRefine

OpenRefine is an open source tool for working with messy data: cleaning it; transforming it from one format into another; and extending it with web services and external data. DiSSCo’s OpenRefine Data Management Tool will connect with the DiSSCo core architecture and provide the opportunity for pre-upload data cleaning functionality and also help create Digital Specimens. The primary target for this tool is small organisations that have CMS or other structured data catalog systems. It can also help individual data managers to clean and transform data. 


