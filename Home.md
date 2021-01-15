**Welcome to the Dataspace Connector Wiki!** On the right hand side, you can find some detailed information. 

* [Database Configuration](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Database-Configuration): On this page, you can find some more details on how to replace the built-in database.
* [Example JSON Strings](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Example-JSON-Strings): Whether policies or IDS messages, this page shows examples of IDS metadata. 
* [FAQ](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Frequently-Asked-Questions): You have encountered an apparently unsolvable problem? Maybe someone else has already found a solution.
* [Hands on IDS Communication](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Hands-on-IDS-Communication): This page explains how to use the API of the connector.
* [IDS Connector Architecture](https://github.com/FraunhoferISST/DataspaceConnector/wiki/IDS-Connector-Architecture): Connector information from the reference architecture model at a glance.
* [Roadmap Description](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description): Ensuring developments following the same goal, each roadmap aspect is described in more detail.
* [Software Documentation](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Software-Documentation): For the developers, some software documentation is provided.
* [Supported Test Classes](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Supported-Test-Classes): Here, you can find more details about tests.
* [Usage Control (Patterns)](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Usage-Control-(Patterns)): Usage control is an important aspect of IDS, further details are explained on this page.


## Roadmap

### Core-Functionality

This list follows no timeline. Instead, individual tasks can be priority-assigned. Thus, the implementation can be freely scheduled and extended, depending on the interests and projects of potential contributors. The rating ranges from 1 (= high priority) to 3 (= low priority).

| Priority | Task                                        | Responsible | Status      | Description | Note        |
|-------|:-----------------------------------------------|:------------|:------------|:------------|:------------|
| 3     | Network Support                                |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#network-support) |  |
| 2     | Configurable Configuration                         | IOSB-AST   | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#configurable-configuration) |  |
| 2     | User Management                                |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#user-management) |  |
| 3     | Update Support                                 |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#update-support) |  |
| 2     | Software Tests                                 |             | ongoing     | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#software-tests) |  |
| 1      | Software Documentation                        |             | ongoing     | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#software-documentation) |  |
| 3      | Amazon   AWS                                  |             | open        |  |  |

### IDS-Functionality

The implementation of the following requirements primarily focuses on IDS developments. 
Responsible for this are: @juliapampus, @brianjahnke, @ronjaquensel.

| Timeline | Task                                        | Responsible | Status      | Description | Note        |
|:------|:-----------------------------------------------|:------------|:------------|:------------|:------------|
| Q1/21 | Routing (e.g. Apache Camel)                    | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#routing-eg-apache-camel) |   |
|       | App (Store) Integration                        | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#app-store-integration) |   |
|       | Query Broker                                   | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#query-broker) |   |
|       | Integration of IDSCP 2.0                       | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#integration-of-idscp-20) |   |
|       | IDS-LDP Integration                            | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#ids-ldp-integration) |   |
|       | Basic Clearing House Integration               | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#clearing-house-integration) | postponed to Q1/21, waiting for IMv4 integration in CH |
| Q2/21 | Usage Control Extension                        | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#usage-control-extension) |   |
|       | Support ParIS                                  | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#support-paris) |   |
|       | Support Vocabulary Provider                    | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#support-vocabulary-provider) |   |
|       | Extended      Clearing House Integration       | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#clearing-house-integration) |   |

### Open Topics

Here, we will collect terms and topics whose implementation and integration can be discussed if required.

* [GUI Development](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#gui-development)
* Integration of hyperscalers
* Query Languages: https://partiql.org/

From the ids-ready concept:
* **IAM 03 Online certificate status check**: Connector supports online status check of certificates issued (e.g. Online Certificate Status Protocol, OCSP).
* **CR 1.12 System use notification**: When a component provides local human user access/HMI, it shall provide the capability to display a system use notification message before authenticating. The system use notification message shall be configurable by authorized personnel.
* **CR 1.14 Strength of symmetric key-based authentication**: For components that utilize symmetric keys, the component shall provide the capability to:  v) establish the mutual trust using the symmetric key; w) store securely the shared secret (the authentication is valid as long as the shared secret remains secret); x) restrict access to the shared secret; and y) ensure that the algorithms and keys used for the symmetric key authentication conform to 8.5.
* **CR 2.2 Wireless use control**: If a component supports usage through wireless interfaces it shall provide the capability to integrate into the system that supports usage authorization, monitoring and restrictions according to commonly accepted industry practices.
* **CR 3.5 Input validation**: The component shall validate the syntax, length and content of any input data that is used as an industrial process control input or input via external interfaces that directly impacts the action of the component.
* **CR 3.6 Deterministic output**: Components that physically or logically connect to an automation process shall provide the capability to set outputs to a predetermined state if normal operation as defined by the component supplier cannot be maintained.
* **NDR 1.6 Wireless Access Management**: A network device supporting wireless access management shall provide the capability to identify and authenticate all users (humans, software processes or devices) engaged in wireless communication.


## Supported Features

Already implemented functionality.

### Core-Functionality

| Priority | Task                                        | Responsible | Status      | Description | Note        |
|-------|:-----------------------------------------------|:------------|:------------|:------------|:------------|
| 2     | Connector Orchestration in Kubernetes          | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#connector-orchestration-in-kubernetes) | modifications have been made, ongoing topic |
| 2     | Database Improvement                           | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#database-improvement) | potentially ongoing topic |
| 1     | Exception Handling                             | ISST        | done       | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#exception-handling) | ongoing topic |
| 1     | Logging                                        | ISST        | done       | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#logging) | ongoing topic |
| 2     | Code Quality Improvements                     | ISST        | done       | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#code-quality-improvements) | ongoing topic |

### IDS-Functionality

| Timeline | Task                                        | Responsible | Status      | Description | Note        |
|:------|:-----------------------------------------------|:------------|:------------|:------------|:------------|
| Q4/20 | Ids-ready Test                                 | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#ids-ready-test) |   |
|       | Config Manager Integration                     | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#config-manager-integration) |   |
|       | Basic Policy Negotiation                       | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#basic-policy-negotiation) |   |