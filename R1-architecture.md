### Network Elements

For the release 1, the network elements considered are the following:

1. The cloud N-System will be composed of a single central server known as the **Network Server** element, or **N-Server** for short.
2. Spacecraft operators (M-Operators) will use the **M-Client** element to access to the services provided by the central N-Server.
3. Ground Station operators (G-Operators) will use the **G-Client** element to access to the services provided by the central N-Server.

Since the objective for this project (in accordance with requirements from AD-1) is to develop only the network definition and implement the required network infrastructure, none of the client elements will be implemented. Only testing applications will be developed for performing tests on the final N-Server element. These testing clients will be distributed, but only with for testing issues. Therefore, final users of the network must develop their own clients, even though they may use these testing applications as a starting point.

Figure below depicts this topology for the release 1.

![Network topology](https://raw.github.com/satnet-project/satnet-main/master/diagrams/release-1/Architecture/png/satnet-R1-NetworkArchitecture-1.0.png)

<!-- %%%%tex:\newpage -->

### N-Server Element

The software architecture for this element of the network is composed of the following software components:

* The **WebServices** software component, a web application developed under the Django Framework. This web services provide a Graphical User Interface (GUI) to all the users of the N-Server: M-Operators, G-Operators and N-Operator.
* An independent application running as a protocol daemon whose name is the **Client-IF Daemon**.  This is the software component responsible for exchanging data in between G- and M- software clients. 

The utilization of a separated software component for implementing the Client-IF services is required in order to reduce the overhead of utilizing an over-HTTP protocol. This way, the protocol daemon can reduce the server response time by using a lightweight TCP based remote protocol and improve the network performance. This protocol will be based in the usage of AMP RPC protocol, provided by the Twisted Network Framework (see Annex A of this document for further details on the protocol selection). 

The utilization of a Web Development Framework like Django will ease the implementation of the user interfaces and the information storage in a database like MySQL. Native database access libraries included in Python will permit an easy-access also to the information of the database by re-using the SATNet Model DB also in the Client-IF Daemon component. 

![N-Server architecture](https://raw.github.com/satnet-project/satnet-main/master/diagrams/release-1/Architecture/png/satnet-R1-Architecture-NServer-1.0.png)

<!-- %%%%tex:\newpage -->

The WebService software component is composed of the following libraries, since it must follow the MVC model for the Django Framework:

* The **SATNet DB Model library**, a library based on the Models of the Django Framework that permits a direct abstraction between Python objects and its mapping in the backend database.
* A set of controller functions provide by the **Controllers library**, which will be called for processing user requests.
* A **Web library** with the views for showing HTML interaction forms to the users. This views will be based in the templates provided by the Django Framework.

The Client-IF Daemon software component is composed of the following libraries and applications:

* A **Callbacks library** with the callback functions for processing the remote calls invoked by network clients.
* A **Daemon application** that includes the main execution loop for this daemon, together with the link for the usage of the SATNet DB model library. It also holds the runtime data of the application and is responsible for its startup, which involves reading configuration, processing command line arguments, operating system integration and setting up the required logging system.

All the interfaces among these components will be defined in the requirements section.

<div class="footer">
<center>
<hr/>
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/88x31.png"/>
<br/>
</a><font size="1.25">This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.</font>
</center>
</div>