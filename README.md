Project Overview:
This project demonstrates the setup, layout, and evaluation of three network designs created in GNS3, each structured differently to observe and compare networking behavior.

🔹 1. Simple LAN
Two computers connected through a single switch.
IP addresses assigned within the same subnet.
Communication tested using ping, and the connection was successful.

🔹 2. Star Topology
Four computers connected to one central switch/hub.
Devices do not communicate directly with each other.
All data passes through the central device (core node).
After IP configuration, every system successfully exchanged data.

🔹 3. Multi-Switch Mesh
Three switches connected in a circular (loop) layout.
Each switch has one PC connected to it.
Connectivity tests showed successful communication between all nodes.
Spanning Tree Protocol (STP) automatically detected the loop and disabled one redundant link to avoid broadcast loops.

Key Networking Concepts Demonstrated
IP address assignment
Switch-to-device connectivity
Verifying communication using ping
Understanding and handling network loops using Spanning Tree Protocol (STP)
