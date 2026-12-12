# Design-and-Implementation-of-a-VLAN-Based-Enterprise-Branch-Network-Using-Cisco-Packet-Tracer.
### 1. Project Overview
This project focuses on designing and implementing a small-scale, secure, and efficient enterprise network for ABC Company’s new branch in Nakuru, Kenya, using Cisco Packet Tracer.

ABC Company is a fast-growing food trading company with over 3 million customers globally. As part of its expansion strategy, the company intends to establish a new branch office near Nakuru. The branch requires an independent network infrastructure to support communication and resource sharing among its employees across three departments: IT, Sales, and Customer Service.

The proposed network will implement Virtual Local Area Networks (VLANs) to logically separate the three departments, with each department having its own wireless network. A Cisco router will provide inter-VLAN routing to enable communication between departments, while DHCP will be configured to automatically assign IPv4 addresses to connected devices.

### 2. Project Objectives
The main objectives of this project are to:
1. Design and implement a functional branch office network using Cisco Packet Tracer.
2. Configure three separate VLANs for the IT, Sales, and Customer Service departments.
3. Implement wireless connectivity for each department to support wireless end-user devices.
4. Configure inter-VLAN routing to facilitate communication between the three departments.
5. Implement DHCP services to automatically assign IPv4 addresses to network devices.
6. Configure appropriate IP addressing and subnetting based on the ISP-provided network 192.168.1.0.
7. Verify network connectivity and ensure all departmental devices can communicate successfully.

### 3. Technologies and Requirements
The following technologies, devices, and tools will be used during the implementation.
</>
| Technology / Component | Purpose |
|-------------------------|---------|
| Cisco Packet Tracer | Network design, simulation, and testing |
| Cisco Router | Inter-VLAN routing and DHCP services |
| Cisco Layer 2 Switch | VLAN creation and departmental connectivity |
| Wireless Access Points | Wireless connectivity for each department |
| End-user devices | Desktop computers, Printers, laptops, and smartphones |
| VLANs (802.1Q) | Logical departmental network segmentation |
| DHCP | Automatic IPv4 address allocation |
| IPv4 Addressing | Network addressing and subnetting |
| Trunking | Carrying multiple VLANs between the switch and router |
| Router-on-a-Stick | Enabling communication between VLANs |

### 4. Proposed Network Departments
The network will be divided into three departments, each operating within its own VLAN and IP subnet.
</>
   | Department        | VLAN ID | Network          |
|-------------------|---------|------------------|
| IT                | VLAN 10 | To be determined |
| Sales             | VLAN 20 | To be determined |
| Customer Service  | VLAN 30 | To be determined |

### 5. Implementation Aproach
1. Network topology design in Cisco Packet Tracer.
2. Network requirements analysis and IP addressing plan.
3. VLAN creation and port assignment.
4. Wireless access point configuration.
5. Router-on-a-Stick configuration.
6. DHCP configuration.
7. End-device configuration and connectivity testing.
8. Network verification and troubleshooting.

#### 5.1 Network Topology Design in Cisco Packet Tracer
The first step involves creating the physical network topology in Cisco Packet Tracer. This includes selecting the required networking devices, placing them in the workspace, connecting them, and organizing the topology to clearly represent the three departments.

##### Step 1: Select and Place Network Devices
Open Cisco Packet Tracer and navigate to the device selection panel at the bottom-left corner.

Select and drag the following devices into the logical workspace:
</>
| Device | Quantity | Selection Category |
|--------|:--------:|--------------------|
| Cisco Router | 1 | Network Devices → Routers |
| Cisco Switch | 1 | Network Devices → Switches |
| Wireless Access Points | 3 | Network Devices → Wireless Devices |
| PCs | 3 | End Devices |
| Printers | 3 | End Devices |

Arrange the devices according to their respective departments, leaving enough space for connections and labels.
##### Step 2: Connect Network Devices
1. Click the Connections (lightning bolt) icon at the bottom-left panel.
2. Select Automatically Choose Connection Type (the lightning bolt option).
3. Click the first device, then click the second device to establish a connection.
4. Connect the router to the switch.
5. Connect each department's access point, PC, and printer to the central switch.
Repeat the process until all devices are connected.
##### Step 3: Add Department Labels
To make the topology easier to understand:
1. Select the Place Note tool from the top toolbar.
2. Click the desired location within the workspace.
3. Enter the department name and its corresponding VLAN ID.
4. Repeat for all three departments.
Use the following labels:
- VLAN 10: IT
- VLAN 20: Sales
- VLAN 30: Customer Service
##### Step 4: Use Shapes and Colours to Differentiate Departments
Packet Tracer provides drawing tools that allow you to visually organize the network.
1. Select the Drawing Palette from the top toolbar.
2. Choose the ellipse tool to draw a circle around each department's devices.
3. Select a different fill colour for each department.
4. Resize and position the shapes to cover the respective department devices.
5. Ensure the shapes do not obscure device names or network connections.
This makes it easier to identify devices belonging to each department.
