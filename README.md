
<img width="1919" height="674" alt="image" src="https://github.com/user-attachments/assets/2d9c4bc3-99d3-404b-acc9-76ca18b8e52e" />

## 📌 Project Overview
This project demonstrates the design and implementation of a multi-department **Smart Hospital Network** integrated with **IoT-based Ward Automation** using **Cisco Packet Tracer**. The network ensures seamless communication between core hospital departments while automating room appliances (fans, lights, and doors) via wireless connectivity.

## 🏗️ Network Architecture & Departments
The topology is divided into 7 distinct logical zones using **IPv4 Subnetting** across 3 interconnected routers:

1. **Reception Desk (`192.168.1.0/28`):** Handles patient registration and front-desk operations.
2. **Server Room (`192.168.1.0/28`):** Houses central hospital servers and the **DLC100 Home Gateway** for IoT management.
3. **Testing Lab (`192.168.1.16/28`):** Dedicated network for diagnostic systems and lab workstations.
4. **Chemist / Pharmacy (`192.168.1.32/28`):** Manages medicine inventory and billing terminals.
5. **Doctor Cabin (`192.168.1.48/28`):** Connects consultation terminals with lab and server resources.
6. **Parking Area (`192.168.1.64/28`):** Monitors entry/exit points and security terminals.
7. **Female & Male Wards (Wireless IoT Zone):** Smart appliances (`Fan`, `Lamp`, `Door`) connected wirelessly to the Home Gateway and controlled via Smartphone.

## 🛠️ Technologies & Protocols Used
* **Routing:** Static / Dynamic Routing (RIP/OSPF) between 3 Cisco 1841 Routers via Serial DCE/DTE links.
* **Switching:** Cisco 2950-24 Switches for departmental LAN segmentation.
* **IP Addressing:** Custom IPv4 Subnetting (`/28` blocks) for efficient IP allocation.
* **IoT & Wireless:** Cisco DLC100 Home Gateway, IoT Registration Server, and Smartphone IoT Monitor.

## 🚀 How to Run This Project
1. Download and install **Cisco Packet Tracer** (Version 8.0 or higher).
2. Clone this repository or download the `.pkt` file directly.
3. Open the `.pkt` file in Cisco Packet Tracer.
4. Use the **Simple PDU (Ping)** tool to test end-to-end connectivity across different departments.
5. Open the **Smartphone -> Desktop -> IoT Monitor** to control the smart lights, fans, and doors in the Male and Female wards.

## 👨‍💻 Author
* **Ashikur Rahman**
* Department of Information and Communication Engineering (ICE)
* Daffodil International University (DIU)
