**Welcome to the Dataspace Connector Wiki!** On the right hand side, you can find some detailed information. 

* [Database Configuration](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Database-Configuration): On this page, you can find some more details on how to replace the built-in database.
* [Example JSON Strings](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Example-JSON-Strings): Whether policies or IDS messages, this page shows examples of IDS metadata. 
* [FAQ](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Frequently-Asked-Questions): You have encountered an apparently unsolvable problem? Maybe someone else has already found a solution.
* [Hands on IDS Communication](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Hands-on-IDS-Communication): This page explains how to use the API of the connector.
* [IDS Connector Architecture](https://github.com/FraunhoferISST/DataspaceConnector/wiki/IDS-Connector-Architecture): Connector information from the reference architecture model at a glance.
* [Roadmap Description](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description): Ensuring developments following the same goal, each roadmap aspect is described in more detail.
* [Software Documentation](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Software-Documentation): For the developers, some software documentation is provided.
* [Supported Test Classes](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Supported-Test-Classes): Here, you can find more details about tests.
* [Usage Control (Patterns)](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Usage-Control-(Patterns)): Usage control as an important aspect of IDS, further details are explained on this page.

## Roadmap

### Core-Functionality

| Timeline | Task                                        | Responsible | Status      | Description | Note        |
|:------|:-----------------------------------------------|:------------|:------------|:------------|:------------|
| Q4/20 | Connector Orchestration in Kubernetes          | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#connector-orchestration-in-kubernetes) | modifications have been made, ongoing topic |
|       | Database Improvement                           | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#database-improvement) | further improvements/extensions are welcome |
|       | Exception Handling                             | ISST        | done       | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#exception-handling) | ongoing process |
|       | Logging                                        | ISST        | done       | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#logging) | ongoing process |
|        | Code Quality Improvements                     | ISST        | done       | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#code-quality-improvements) | ongoing process |
| Q1/21 | Network Support                                |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#network-support) |  |
|       | Configurable Configuration                         | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#configurable-configuration) | postponed to Q1/21 |
| Q2/21 | User Management                                |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#user-management) |  |
|       | Update Support                                 |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#update-support) |  |
| not scheduled | Software Tests                         |             | ongoing     | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#software-tests) |  |
|        | Software Documentation                        |             | ongoing     | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#software-documentation) |  |

### IDS-Functionality

The implementation of the following requirements primarily focuses on IDS developments. 
Responsible for this are: @juliapampus, @brianjahnke, @ronjaquensel.

| Timeline | Task                                        | Responsible | Status      | Description |
|:------|:-----------------------------------------------|:------------|:------------|:------------|
| Q4/20 | Ids-ready Test                                 | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#ids-ready-test)      |
|       | Config Manager Integration                     | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#config-manager-integration)      |
|       | GUI Development                                | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#gui-development)      |
|       | Basic Policy Negotiation                       | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#basic-policy-negotiation)      |
|       | Basic Clearing House Integration               | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#clearing-house-integration)      |
|       | Connector Orchestration in Kubernetes          |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#connector-orchestration-in-kubernetes)      |
|       | Database Improvement                           | ISST        | done        | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#database-improvement)      |
|       | Exception Handling                             | ISST        | done       | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#exception-handling)      |
|       | Logging                                        | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#logging)      |
|       | Configurable Configuration                         | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#configurable-configuration)      |
| Q1/21 | Routing (e.g. Apache Camel)                    |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#routing-eg-apache-camel)      |
|       | App (Store) Integration                        |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#app-store-integration)      |
|       | Network Support                                |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#network-support)      |
|       | Query Broker                                   |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#query-broker)      |
|       | Integration of IDSCP 2.0            |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#integration-of-idscp-20)      |
|       | IDS-LDP Integration                            |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#ids-ldp-integration)      |
| Q2/21 | Usage Control Extension                        |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#usage-control-extension)      |
|       | Support ParIS                                  |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#support-paris)      |
|       | Support Vocabulary Provider                    |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#support-vocabulary-provider)      |
|       | Extended      Clearing House Integration       |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#clearing-house-integration)      |
|       | User Management                                |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#user-management)      |
|       | Update Support                                 |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#update-support)      |
| not scheduled | Software Tests                         |             | ongoing     | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#software-tests)      |
|        | Software Documentation                        |             | ongoing     | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#software-documentation)      |
|        | Code Quality Improvements                     |             | ongoing     | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#code-quality-improvements)      |

### Open Topics

* [GUI Development](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#gui-development)