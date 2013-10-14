The **SATNet** network is intended to provide a set of cloud-computing based server facilities for enabling CubeSats Ground Stations sharing through the Internet. The main objective for this software is to implement these functionalities through a set of API's than can be invoked remotely. 

| Network Concept | Coordination | Design | Implementation |
|:-:|:-:|:-:|:-:|
| [[Brief concept description|Network-Concept]] | [[Coordinate Page|Coordination-Page]] | | |

The elements of the network concept are defined in the list below. This network will be composed of the following elements:

* A set of software clients for spacecraft operators to command remotely the satellites. From now on, they will be defined as **Mission Operations Clients** or **M-Clients** for short.
* A set of software clients for providing direct access to the services of the ground station facilities. From now on, **Ground Station Clients** or **G-Clients** for short.
* A cloud system for the coordination of the communications in between these two types of clients. From now on, **Network Communications System** or **N-System**. It is important to note that the N-System is not a single server but a cloud-computing-based system. This way and depending on further implementation decisions, this cloud system may evolve into a network of interconnected servers that will provide the service required.

For providing these services, the N-System implements the following interfaces:

* **G-Client Interface (G-Client-IF)**, that permits the ground station clients to connect to the network services.
* **M-Client Interface (M-Client-IF)**, that permits the mission operations clients to connect to the network services.

The following diagram provides a graphical definition of the elements of the network and how they are interconnected with the given interfaces.

![Network Concept](https://raw.github.com/satnet-project/satnet-main/master/wiki/polysat.gs.satnet-NetworkConcept-1.0.png)

Authentication, security and communications privacy is implemented by using a secure transport layer for ensuring that a private communications link is established in between G- and M- clients. The registration process of the clients in the cloud N-System is the first step for the secure distribution of keys and certificates along the clients of this network.

For further details on the design and implementation of the system, see sections below.

## Coordination & Organization

* Document templates:
    * [[Template for a Document Page|Template-Document-Page]]
    * [[Template for a Working Draft|Template-WORKING-DRAFT]]
* Coordination Plan (DOCUMENT)
    * The main objective for this document is to establish a management structure for an adequate system development.
    * Document development page: [[satnet-0-CoordinationPlan|Coordination-Plan-Document-Page]]
    * Document releases (PDF):
* Meeting's Minutes

## Design & Architecture 

* Per-release Applicable Specification Documents
* User Specification (DOCUMENT)
    * This document includes all the use cases, user requirements and high level definition of the network.
    * Document development page: [[satnet-1-UserSpecification|User-Specification-Document-Page]]
    * Document releases (PDF):
* Architecture Specification (DOCUMENT)
    * This document defines the main architecture for the network and for the software that has to be developed. 
    * Document development page: [[satnet-2-UserSpecification|satnet2ArchitectureSpecification]]
    * Document releases (PDF):
* Interfaces Specification (DOCUMENT)
    * This document defines the interfaces for accessing the services that the network provides. 
    * Document development page: [[satnet-3-InterfacesSpecification|satnet3InterfacesSpecification]]
    * Document releases (PDF):

## Implementation & Integration

* Development Tools 
* Planned Software Releases
