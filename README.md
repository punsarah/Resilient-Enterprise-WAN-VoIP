# Resilient Multi-Site Enterprise WAN with VoIP Integration

## 📌 Project Overview
This project demonstrates a high-availability Wide Area Network (WAN) designed for a multi-site enterprise (Colombo HQ, Kandy, and Galle branches). The network is engineered to provide seamless data connectivity and Voice over IP (VoIP) services, ensuring business continuity even during link failures.



## 🛠️ Technologies & Features
* **Routing Protocol:** OSPF (Open Shortest Path First) for dynamic failover and fast convergence.
* **Redundancy:** Partial mesh topology to ensure path redundancy between sites.
* **Services:** * **VoIP:** Integrated voice communication between branches.
    * **DHCP:** Automated IP assignment for PCs and IP Phones.
    * **NAT/PAT:** Secure internet access for internal users.
* **Simulator:** Cisco Packet Tracer.

## ⚙️ Key Configurations
1. **Dynamic Routing:** OSPF Area 0 configuration across all routers for efficient routing.
2. **High Availability:** If the primary link fails, OSPF automatically reroutes traffic through the secondary path.
3. **Voice VLANs:** Dedicated VLANs to prioritize voice traffic over data for better call quality.

