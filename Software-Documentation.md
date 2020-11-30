## Architecture

### Connector Setup

The following illustration visualizes the interaction of Dataspace Connector, IDS Framework, Configuration Manager, and GUI. All components have a defined API that allows individual components to be removed or replaced. The connector can be deployed standalone and can be connected to existing backend systems. Configuration Manager and GUI facilitate the operation and configuration of the connector. If desired, the Dataspace Connector may be replaced by another connector implementation, either integrating the framework or not.

![Connector Setup](https://github.com/FraunhoferISST/DataspaceConnector/blob/master/images/overall-architecture.png)

### Connector Architecture
The Dataspace Connector is a Java application following basic Spring Boot functionalities and architecture patterns. It currently supports the IDS Information Model version 4.0.0 and integrates the IDS Connector Framework Library for IDS functionalities and message handling. It provides a REST API for loading, updating, and deleting IDS persisted resources in a local database. 

<img src="https://github.com/FraunhoferISST/DataspaceConnector/blob/master/images/connector_architecture.png" alt="Connector Architecture" width="600"/>

### Network Architecture
The Connector will support a segmented network. Every running container will be associated to a different network zone by providing its own virtual network stack. The Connector as the core container will have root rights and be able to manage network and firewall configurations for all separated containers and their networks. As root namespace, it provides an external IP and can be reached from an external network. 

<img src="https://github.com/FraunhoferISST/DataspaceConnector/blob/master/images/network_architecture.png" alt="Network Architecture" width="500"/>

## Class Diagram

## Process Diagram

## Sequence Diagram

### Metadata & Data Exchange

![Data Handshake](https://github.com/FraunhoferISST/DataspaceConnector/blob/master/images/data-handshake.png)

### Policy Negotiation

![Policy Negotiation Sequence](https://github.com/FraunhoferISST/DataspaceConnector/blob/master/images/policy-negotiation-sequence.png)