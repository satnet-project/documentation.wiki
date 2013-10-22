# Document Control Data

<!-- %%%%var:doc_reference='satnet-2-ReleaseSpecification' -->
<!-- %%%%var:doc_title='Release Specification' -->
<!-- %%%%var:doc_issue='DRAFT (R1)' -->

<!-- %%%%tex:\distributionpage -->
<!-- %%%%tex:\contactpage -->

## Change History Log

<!-- %%%%style:logTable -->

| **Date** | **Revision** | **Author** | **Description of Changes** |
|---|---|---|---|
| 2013.10.21 | DRAFT | Ricardo Tubio | Initial version for release 1. |

<!-- %%%%tex:\newpage -->

## List of Acronyms

<!-- %%%%style:reqTable -->

| | |
|:-:|---|
| **AD**            | Applicable Document |
| **API**           | Application Programming Interface |
| **ASR**           | Availability and Scheduling Rules |
|                     | Set of rules that define the availability and scheduling for sharing a given ground station. |
| **G-Client**      | Ground Station Client |
|                     | Software component of the SATNet network for ground station operators to share their facilities.
| **G-Client-IF**   | Ground Station Client Interface |
|                     | Communications interface provided by the SATNet network to the G-Clients. |
| **G-Operator-UI** | Ground Station Operator User Interface |
|                     | User interface for ground station operators to access to the services of the SATNet network. |
| **M-Client**      | Mission Operation Client |
|                     | Software component of the SATNet network for satellite operators to utilize remote ground station facilities.
| **M-Client-IF**   | Ground Station Client |
|                     | Communications interface provided by the SATNet network to the M-Clients. |
| **N-System**      | Network Communications System |
|                     | Central cloud-computing based component of the SATNet network for interconnecting G-Client(s) and M-Client(s). |
| **Non-SCS**       | Non-Scheduled Communications Service |
|                     | Communications service provided by the SATNet network for permitting ground stations to store data received without previous request by spacecraft operators. |
| **Pre-SCS**       | Pre-Scheduled Communications Service |
|                     | Communications service provided by the SATNet network for enabling the data messages exchange between spacecraft operators and ground stations. |
| **RD**            | Reference Document |
| **S-Operator-UI** | Spacecraft Operator User Interface |
|                     | User interface for spacecraft operators to access to the services of the SATNet network. |
| **SATNet**        | SATellite Network |
| **SOR**           | Spacecraft Operation Request |
|                     | Request placed on the N-System by satellite operators for requesting the utilization of certain ground stations. |
| **TBC**           | To Be Confirmed |
| **TBD**           | To Be Determined |
| **TBW**           | To Be Written |
| **UHF**           | Ultra High Frequency |

<!-- %%%%tex:\newpage -->
<!-- %%%%tex:\subsection{Table of Contents} -->
<!-- %%%%tex:\tableofcontents -->

<!-- %%%%tex:\newpage -->

## Applicable Documents

<!-- %%%%style:docTable -->

| **ID**   | **Title**               | **Reference**              | **Author**                   | **Issue**      |
|---|---|---|---|---|
| AD-0 | SATNet Project Management Plan | satnet-0-ManagementPlan | CalPoly - rtubiopa@calpoly.edu | TBD |
| AD-1 | User Specification | satnet-1-UserSpecification | CalPoly - rtubiopa@calpoly.edu | 1 |

## Reference Documents

<!-- %%%%style:docTable -->

| **ID** | **Title**                  | **Reference** | **Author**       | **Issue**    |
|---|---|---|---|---|
| RD-00 | Space Engineering - System Engineering General Requirements | ECSS-E-ST-10C | ECSS - www.ecss.nl | C |
| RD-01 | Space Engineering - Technical Requirements Specification | ECSS-E-ST-10-06C | ECSS - www.ecss.nl | C |

<!-- %%%%tex:\newpage -->

## Object & Scope

The object of this document is to contain a selection of the features defined in document [AD-01] which must be implemented for the release 1 of the software.

The first section of this document briefly describes the release objectives and the planned scheduled. The second section contains the selection of the applicable requirements for the release 1 of the software.

The contents of this document are applicable for the development of the first release of the software.

<!-- %%%%tex:\newpage -->

# Software Release

## Objectives

The main objective for this software release (R1) is to provide a first software version of a system that permits:

1) Mission Operators registering.
2) Spacecraft Configuration.
3) Ground Station Operators registering.
4) Ground Station Configuration (no need for ASR rules).
5) Spacecraft remote commanding through direct matching of compatible ground stations.

There is also to bear in mind that no security or privacy system is going to be implemented for this software release. This way, this first implementation can focus on providing a set of basic communications features between spacecraft and ground stations.

The issue 5) defines the direct data messages exchange without the need of a scheduling phase. In this case, the M-Clients must retrieve the list of compatible ground stations that are already connected to the system and, afterwards, start exchanging messages with them without having previously scheduled the usage of this ground station.

For meeting these objectives, from among all the features given in document [AD-1], a set of minimum requirements has been selected. This subset of requirements is described in subsections below.

<!-- %%%%tex: \newpage -->

## Schedule

The development of this release is structured in the following 3 phases:

* *Initial implementation* and release 1 review:
    * Finalizes on 15th November 2013.
    * Objectives:
        * Review requirements, design and schedule for the release 1.
        * Start the implementation of the software.
    * Deliverables:
        * Documents: satnet-2-ReleaseSpecification-1.0, satnet-3-SoftwareArchitecture-1.0
* *R1-Integration* implementation:
    * Finalizes on 6th December 2013.
    * Objectives:
        * Update documentation whenever required.
        * Carry out component-level implementation and testing.
        * Develop the R1-Integration version of the software. This release must include:
            * N-System-R1-INTEGRATION: software tested at component level for the N-System.
            * M-Client-TESTING: software for testing the integration of the N-System.
            * G-Client-TESTING: software for testing the integration of the N-System.
    * Deliverables:
        * Documents: satnet-2-ReleaseSpecification-1.1 (TBC), satnet-3-SoftwareArchitecture-1.1 (TBC)
        * Software: N-System-R1-INTEGRATION, M-Client-TESTING, G-Client-TESTING
* *R1-CANDIDATE* implementation:
    * Finalizes on 22nd December 2013.
    * Objectives:
        * Update documentation whenever required.
        * Carry out component-level implementation and component integration testing.
        * Develop the R1-CANDIDATE version of the software. This release must include:
            * N-System-R1-CANDIDATE: software fully tested for the N-System.
            * M-Client-TESTING: software for testing the N-System.
            * G-Client-TESTING: software for testing the N-System.
    * Deliverables:
        * Documents: satnet-2-ReleaseSpecification-1.1 (TBC), satnet-3-SoftwareArchitecture-1.1 (TBC)
        * Software: N-System-R1-CANDIDATE, M-Client-TESTING, G-Client-TESTING

The following figure illustrates the roadmap for this software release.

<!-- %%%%tex: \newpage -->

# Features Selection

## Selected Use Cases

### Management Services

These are the very simple management services that will permit the registration of new software clients in the system. In addition, it will also permit the configuration of spacecraft and ground stations.

![Registration and configuration, mission operators](https://raw.github.com/satnet-project/satnet-main/master/diagrams/UseCases/release-1/png/satnet-r1-MissionOperationsUseCase-1.0.png)

![Registration and configuration, ground station operators](https://raw.github.com/satnet-project/satnet-main/master/diagrams/UseCases/release-1/png/satnet-r1-GroundStationUseCase-1.0.png)

<!-- %%%%tex: \newpage -->

### Typical Remote Spacecraft Operation

This is the typical remote spacecraft operation with no security or privacy mechanism. Besides, a simple error management mechanism is to be implemented.

![Assisted Operation](https://raw.github.com/satnet-project/satnet-main/master/diagrams/UseCases/release-1/png/satnet-r1-AssistedOperation-1.0.png)

<!-- %%%%tex: \newpage -->

## Selected Requirements

* General Requirements
    * USR-GEN-010, USR-GEN-020, USR-GEN-040, USR-GEN-050
    * USR-GEN-060, USR-GEN-070, USR-GEN-080, USR-GEN-090
    * USR-GEN-100, USR-GEN-110, USR-GEN-120, USR-GEN-130
* System Access and Security Requirements
    * USR-ACC-010, USR-ACC-020, USR-ACC-060
* Service Provision Requirements
    * USR-SRV-010, ONLY services 1, 2, 4, 6
    * Registration: USR-SRV-020, USR-SRV-050, USR-SRV-060, USR-SRV-070
    * Configuration (1): USR-SRV-080, USR-SRV-090, USR-SRV-100, USR-SRV-110
    * Configuration (2): USR-SRV-120
    * Assisted Communications: USR-SRV-320, USR-SRV-350, USR-SRV-360
* Implementation Requirements
    * USR-IMP-010, USR-IMP-030, USR-IMP-050, USR-IMP-090
    * The applicable interface definition for this requirements can be found at [AD-3]:
        * USR-IMP-040, USR-IMP-060, USR-IMP-070

<hr/>
<div class="footer">
<center>
<br/>
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/88x31.png"/>
<br/>
</a>This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
</center>
</div>
