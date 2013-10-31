
The main objective for this software release (R1) is to provide a first software version of a system that permits:

1. Mission Operators registering.
2. Spacecraft Configuration.
3. Ground Station Operators registering.
4. Ground Station Configuration (no need for ASR rules).
5. Spacecraft remote commanding through direct matching of compatible ground stations.

There is also to bear in mind that no security or privacy system is going to be implemented for this software release. This way, this first implementation can focus on providing a set of basic communications features between spacecraft and ground stations.

This first release will implement a very simple booking system for clients to directly make a reservation on the compatible ground stations that they required. This is more or less the definition for the scheduling services described in [AD-1], but the difference is that the N-System must not check whether the ground station will contact the spacecraft of the mission operator. Therefore, the planning and contact simulation for a given spacecraft is a task up to the spacecraft operators.

Feature 5 defines the direct data messages exchange after booking the remote utilization of a given ground station. In this case, M-Clients will start sending messages to the N-System, using as destination address the identifier of the ground station that they had previously booked. In case the ground station is not available or the booked operation sloted has not started yet, the N-System will report an error to this communication attempt. This protocol shall be defined in detail in docuemnt [AD-3].
