**Welcome to the Dataspace Connector Wiki!** 

* [Database Configuration](database.md): On this page, you can find some more details on how to replace the built-in database.
* [Development](development.md): Here, you can find a detailed guide for developing and deploying the software.
* [Example JSON Strings](examples.md): Whether policies or IDS messages, this page shows examples of IDS metadata. 
* [FAQ](faq.md): You have encountered an apparently unsolvable problem? Maybe someone else has already found a solution.
* [Getting Started](getting-started.md): Get an example setup running without diving into the code. 
* [Hands on IDS Communication](guide.md): This page explains how to use the API of the connector.
* [IDS Connector Architecture](architecture.md): Connector information from the reference architecture model at a glance.
* [Logging](logging.md): Here, you can find a detailed description on how to use built-in logging functionality.
* [Roadmap](roadmap.md): Ensuring developments following the same goal, the project's roadmap and each aspect are described in detail.
* [Software Documentation](documentation.md): For the developers, some software documentation is provided.
* [Software Tests](tests.md): Here, you can find more details about tests.
* [Usage Control](policies.md): Usage policies are an important aspect of IDS, further details are explained on this page.

## IDS-ready

Find the implementation concept [here](files/DSC_implementation_concept_ids_ready_v4.pdf).

<img width="240" height="271" align="right" src="https://www.isst.fraunhofer.de/de/news/pressemitteilungen/2020/Dataspace-Connector/jcr:content/contentPar/pressarticle/pressArticleParsys/textwithasset/imageComponent/image.img.4col.png/1608540266652/ids-ready.png">

"The aim of the Dataspace Connector is to provide companies with an easy and trustworthy entry into 
the International Data Spaces. There are three levels of certification for the International Data 
Spaces, an initiative for cross-industry data exchange with over 100 European companies: Base, 
Trusted and Trusted+. The DSC was deliberately tested for the Base certification level, as this does 
not require specific hardware such as Trusted Platform Module chips in order to use the connector. 
This makes it easier to use the DSC on different hardware and in cloud environments with a reasonable 
sacrifice of hardware security features. 

In addition, the Dataspace Connector is the only IDS connector that already supports the enforcement 
of eight usage condition classes of the International Data Spaces Association and thus exceeds the 
Base certification level."

— [News Release](https://www.isst.fraunhofer.de/de/news/pressemitteilungen/2020/Dataspace-Connector.html)

## Supported Features

This is a list of currently implemented features, which is continuously updated.

*  Settings for TLS, proxy and Spring Boot basic authentication for backend endpoints
*  Use valid IDS certificate and request DAT from DAPS
*  Data resource registration (CRUD metadata) with internal H2 database or an external database
*  Possibility to add multiple representations (different backend connections) to a resource
*  Backend data handling internal (CRUD data) with internal H2 database or an external database
*  Backend data handling external via `http GET` or `https GET` (with basic auth)
*  IDS message handling with other IDS Connectors (as data provider and data consumer): 
`DescriptionRequestMessage`, `DescriptionResponseMessage`, `ArtifactRequestMessage`, `ArtifactResponseMessage`, 
`ContractRequestMessage`, `ContractAgreementMessage`, `ContractRejectionMessage`, `RejectionMessage`
*  Read IDS response messages: deserialize and save requested data & metadata in internal database
*  IDS message handling with the IDS Broker (IDS Lab): `ConnectorUpdateMessage`, `ConnectorUnavailableMessage`, 
`ResourceUpdateMessage`, `ResourceUnavailableMessage`, `QueryMessage`
* Further supported message types: sending `NotificationMessage` and `LogMessage`, receiving `NotificationMessage`
*  Usage control with 8 ODRL policy patterns following the IDS policy language specifications: 
`provide access`, `prohibit access`, `usage during interval`, `n times usage`, `duration usage`, 
`usage until deletion`, `usage logging`, `usage notification`

### Core Functionality

For roadmap details, see [here](roadmap.md#core-functionality).

| Task                       | Responsible | Status  | Description                                  | Note |
|:---------------------------|:------------|:--------|:---------------------------------------------|:-----|
| Database Improvement       | ISST        | done    | [here](roadmap.md#database-improvement)      |      |
| Exception Handling         | ISST        | done    | [here](roadmap.md#exception-handling)        |      |
| Logging                    | ISST        | done    | [here](roadmap.md#logging)                   |      |
| Code Quality Improvements  | ISST        | done    | [here](roadmap.md#code-quality-improvements) |      |

### IDS Functionality

For roadmap details, see [here](roadmap.md#ids-functionality).

| Task                        | Responsible | Status | Description                                   | Note |
|:----------------------------|:------------|:-------|:----------------------------------------------|:-----|
| Ids-ready Test              | ISST        | done   | [here](roadmap.md#ids-ready-test)             |      |
| Config Manager Integration  | ISST        | done   | [here](roadmap.md#config-manager-integration) |      |
| Basic Policy Negotiation    | ISST        | done   | [here](roadmap.md#basic-policy-negotiation)   |      |
