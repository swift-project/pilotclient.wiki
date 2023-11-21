## swift XPlane via P2P 127.0.0.1:45001


* settings

![xswiftbussetting](https://github.com/swift-project/pilotclient/assets/1716810/81b102b2-42a4-4c03-873a-8e43aaaba2d4)

* traffic not connected to network between XPlane/xswiftbus

![xswiftbustraffic1](https://github.com/swift-project/pilotclient/assets/1716810/a97c8964-7940-4316-876c-e51259292385)

*   you can see that swift sends and XPlane receives and vice versa
*   that is about 20kByte traffic in idle mode
*   swift/XPlane talk via the loopback adaptor


![xswiftbustraffic2](https://github.com/swift-project/pilotclient/assets/1716810/035e17a2-4333-4a9f-8aee-0414ab12d660)

## swift XPlane via session bus

* this starts the DBus daemon
* As you can see swift now talks to the Daemon and the daemon talks to XPlane actually doubling the loopback traffic (no network)

![xswiftbustraffic3](https://github.com/swift-project/pilotclient/assets/1716810/3f4680ae-934a-45e2-b3ca-644542798351)

* with VATSIM connected I can see something around 40kByte/s


![xswiftbustraffic4](https://github.com/swift-project/pilotclient/assets/1716810/e9a07bab-395d-4ebf-b8f9-f82d3e8179e7)


* again all loopback traffic


![xswiftbustraffic5](https://github.com/swift-project/pilotclient/assets/1716810/b8ef1e18-13c8-4a99-afd0-a40bc2f97134)

## SimConnect via TCP/IP

* swift connecting to P3D via remote TCP/IP `simConnect`
* traffic during connecting phase of 20 aircraft, ending up with around 1.1 Mbit/s

<img src="https://github.com/swift-project/pilotclient/assets/1716810/498af99f-b3a8-4f27-a8c6-0a7acdfcc8f1" width=60% />

<img src="https://github.com/swift-project/pilotclient/assets/1716810/03cc7b38-6a8b-4d23-b1fc-d2d678c22705" width=60% />

