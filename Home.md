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

|       | Task                                           | Responsible | Status      | Description |
|-------|------------------------------------------------|-------------|-------------|-------------|
| Q4/20 | Ids-ready Audit                                | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#ids-ready-audit)      |
|       | Config Manager Integration                     | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#config-manager-integration)      |
|       | GUI Development                                | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#gui-development)      |
|       | Basic Policy Negotiation                       | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#basic-policy-negotiation)      |
|       | Clearing House Integration                     | ISST        | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#clearing-house-integration)      |
|       | Connector Orchestration in Kubernetes          |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#connector-orchestration-in-kubernetes)      |
|       | Database Improvement                           |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#database-improvement)      |
|       | IDS-LDP Integration                            | ISST        |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#ids-ldp-integration)      |
|       | Automatic Testing                              |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#automatic-testing)      |
|       | Software Documentation                         |             | in progress | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#software-documentation)      |
|       | External       Logging                         |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#external-logging)      |
| Q1/21 | Routing (e.g. Apache Camel)                    |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#routing-eg-apache-camel)      |
|       | App (Store) Integration                        |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#app-store-integration)      |
|       | Query Broker                                   |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#query-broker)      |
|       | Framework: Integration of IDSCP 2.0            |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#framework-integration-of-idscp-20)      |
|       | Concept: Usage Control outside the Connector   | ISST         |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#concept-usage-control-outside-the-connector)      |
| Q2/21 | Concept: Policy Negotiation and Data Streams   | ISST         |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#concept-policy-negotiation-and-data-streams)      |
|       | Routing for Streaming (e.g. Apache Flink)      |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#routing-for-streaming-eg-apache-flink)      |
|       | Usage Control Extension                        |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#usage-control-extension)      |
|       | - PIP Integration                              |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#pip-integration)      |
|       | - More Patterns                                |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#more-patterns)      |
|       | - Pattern Combination                          |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#pattern-combination)      |
|       | Support ParIS                                  |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#support-paris)      |
|       | Support Vocabulary Provider                    |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#support-vocabulary-provider)      |
|       | User Management                                |             |             | [here](https://github.com/FraunhoferISST/DataspaceConnector/wiki/Roadmap-Description#user-management)      |

### Tasks without Scheduling

|       | Task                                           | Responsible | Status      | Description |
|-------|------------------------------------------------|-------------|-------------|-------------|
|       | Extend Routing (e.g. Apache Spark/Kafka)       |             |             |             |
|       | Nukleus Integration                            | ISST        |             |             |
|       | Integration of Hyperscaler (e.g. AWS)          |             |             |             |
|       | Creating System Apps (e.g. OPC UA Adapter)     |             |             |             |
|       | Scalable Authentication                        |             |             |             |
|       | Data Manipulation & Analysis (App Integration) |             |             |             |
|       | Blockchain                                     |             |             |             |

### Unassigned Requirements

|       | Task                                           | Responsible | Status      | Description |
|-------|------------------------------------------------|-------------|-------------|-------------|
|       | Scaling                                        |             |             |             |
|       | - Huge Datasets                                |             |             |             |
|       | - Much Datasets                                |             |             |             |
|       | - Parallel Data Processing                     |             |             |             |
|       | - Parallel Message Processing                  |             |             |             |
|       | - Asynchrone Message Handling                  |             |             |             |
|       | Security: Integrity Check                      |             |             |             |