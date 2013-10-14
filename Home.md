The **SATNet** network is intended to provide a centralized, cloud-computing based server facilities for enabling CubeSats Ground Stations sharing through the Internet. The main objective for this software is to implement these functionalities through a set of API's than can be invoked remotely. 

The network concept is illustrated in the figure below. In accordance with that figure, this network will be composed of the following systems (definitions are based on [ECSS-E-ST-70C](http://www.ecss.nl/)):

* A set of _Mission Operations Clients (MOC)_ used for the remote operation of CubeSats.
* A set of _Ground Station Clients (GSC)_ which are responsible for the OSI level 1 (physical) communications with the space segment.
* A centralized _Ground Communications System (GCS)_ is the main infrastructure that allows the connection of _MOC_ and _GSC_ clients.

**NOTE**: It is important to state that the GCS system is not a single server but a cloud-computing-based full system. This way and depending on further implementation decisions, this system may evolve into a network of interconnected servers that will provide the service required.

![SATNet - Network concept](https://raw.github.com/satnet-project/satnet-main/master/wiki/polysat.gs.satnet-NetworkConcept-1.0.png)

Those universities, private companies or any other entity who would like to share their Ground Station systems with the rest of the SATNet community, must register them first in the GCS system. Once they have registered their facilities for sharing, they will access to the services that this network provides through an API by using an RPC based protocol. This way, they will become GSC clients of the network and will share their resources with the rest of the community. On the other hand, CubeSat operators who would like to use one of the GSC clients for operating their spacecraft, will first register within the GCS server and, afterwards, they will get access to the available GSC clients trough an additional RPC-based API that is also running on the GCS server. This is the main use case of the system to be considered for its development; however, direct connections between MOC and GSC clients can be established without the usage of the central GCS system for communications.

The GCS system for communications is a central communications system who is responsible for the interconnection of the rest of the elements of the network. In this sense, it is responsible for arranging a proper overall schedule for satisfying each of the Satellite Operations Request (SOR request) made by each MOC client. Each GSC client must define its Availability and Scheduling Policy (ASP policy) and report it to the GCS system. This way, the GCS system generates a proper overall schedule that maximizes the usage of the resources of the network and tries to satisfy both the SOR requests sent by MOC clients and the ASP policies defined by each GSC client.

Authentication, security and communications privacy is implemented by using a secure transport layer for ensuring that a private communications link is established in between GSC and MOC clients. The registration process of the clients in the GCS communications system is the first step for keys and certificates secure distribution along the clients of this network.

For further details on the network architecture, scheduling mechanism, and security policy, check the documents in the section ''Development''.

## Coordination & Organization

* Document templates: [[Template for Document's Data Page|templateDocumentDataPage]], [[Template for Document's Working Draft|templateWorkingDraftDocument]]
* Coordination Plan (DOCUMENT)
    * The main objective for this document is to establish a management structure for an adequate system development.
    * Document development page: [[satnet-0-CoordinationPlan|satnet0CoordinationPlan]]
    * Document releases (PDF):
* Meeting's Minutes

## Design & Architecture 

* Per-release Applicable Specification Documents
* User Specification (DOCUMENT)
    * This document includes all the use cases, user requirements and high level definition of the network.
    * The main objective for this document is to establish how the network must behave from the user point of view.
    * Document development page: [[satnet-1-UserSpecification|satnet1UserSpecification]]
    * Document releases (PDF):
* Architecture Specification (DOCUMENT)
    * This document defines the main architecture for the network and for the software that has to be developed. 
    * The main objective for this document is to establish a software components based architecture for the network in terms of functions and requirements.
    * Document development page: [[satnet-2-UserSpecification|satnet2ArchitectureSpecification]]
    * Document releases (PDF):
* Interfaces Specification (DOCUMENT)
    * This document defines the interfaces for accessing the services that the network provides. 
    * The main objective for this document is to define, in terms of requirements, how the interfaces of the network must behave.
    * Document development page: [[satnet-3-InterfacesSpecification|satnet3InterfacesSpecification]]
    * Document releases (PDF):
* Implementation & Integration
    * Development Tools 
    * Planned Software Releases
