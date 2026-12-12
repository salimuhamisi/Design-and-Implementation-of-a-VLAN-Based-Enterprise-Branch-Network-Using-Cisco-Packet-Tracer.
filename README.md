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
![](images/1.PNG)

![](images/2.PNG)

#### 5.2 Network Requirements Analysis and IP Addressing Plan
Before configuring the network devices, we need to develop an IPv4 addressing plan that provides a separate network for each department.

The ISP has allocated the base network address **192.168.1.0.** We will subnet this network into three smaller subnets to accommodate the IT, Sales, and Customer Service departments.

We will use **equal-size subnetting (FLSM)**, meaning each department will receive a subnet with the same number of available IP addresses.
##### Step 1: Identify the Base Network
The ISP provided the following network:
- Network address: 192.168.1.0
- Default subnet mask (assumed): 255.255.255.0
- CIDR notation: /24
**Note:** Since the ISP did not specify a subnet mask, we are assuming the allocated network is 192.168.1.0/24. This should be confirmed with the ISP.

A /24 network provides 256 total IP addresses, ranging from 192.168.1.0 to 192.168.1.255.
##### Step 2: Calculate the Number of Bits to Borrow
We need to divide the /24 network into at least three subnets.

The formula for calculating the number of subnets is:
\[
\text{Number of subnets}=2^n
\]

Where n represents the number of bits borrowed from the host portion.

Since we need three subnets:
- Borrowing 1 bit: **\(2^1=2\)** subnets (not sufficient).
- Borrowing 2 bits: **\(2^2=4\)** subnets (sufficient).
Therefore, we borrow 2 bits.
##### Step 3: Determine the New Subnet Mask
The original subnet mask is:

255.255.255.0 or /24

Borrowing 2 bits changes the prefix:
\[
/24+2=/26
\]

The new subnet mask is:
New subnet mask: /26
To convert /26 into dotted decimal notation:
</>
| Octet | Binary   | Decimal |
|-------|----------|:-------:|
| 1st   | 11111111 | 255     |
| 2nd   | 11111111 | 255     |
| 3rd   | 11111111 | 255     |
| 4th   | 11000000 | 192     |

Therefore:

**Subnet** = 255.255.255.192
##### Step 4: Calculate the Number of Hosts per Subnet
The formula for calculating usable host addresses is:
\[
**2^h-2**
\]

Where h is the number of remaining host bits.

Since we borrowed 2 bits, we have:
\[
**h=8-2=6**
\]

Therefore:
\[
**2^6-2=64-2=62**
\]

Each subnet provides:
- Total IP addresses: 64
- Network address: 1
- Broadcast address: 1
- Usable host addresses: **62**
##### Step 5: Calculate the Subnet Block Size
The block size determines the interval between consecutive network addresses.

The formula is:
\[
**\text{Block Size}=256-\text{Subnet Mask}**
\]

Using the fourth octet of our new subnet mask:
\[
**256-192=64**
\]

Therefore, our subnet block size is **64.**

Starting from 192.168.1.0, we increment the last octet by 64 to obtain the subnet addresses:
- First subnet: 192.168.1.0
- Second subnet: 192.168.1.64
- Third subnet: 192.168.1.128
- Fourth subnet: 192.168.1.192
We only need three subnets, so the fourth subnet will remain unused for future expansion.
##### Step 6: Determine the Network and Host Address Ranges
Using the block size of 64, we can calculate the network address, broadcast address, and usable host range for each subnet.

##### Subnet 1 – IT Department (VLAN 10)
- Network address: 192.168.1.0
- First usable address: 192.168.1.1
- Last usable address: 192.168.1.62
- Broadcast address: 192.168.1.63
##### Subnet 2 – Sales Department (VLAN 20)
- Network address: 192.168.1.64
- First usable address: 192.168.1.65
- Last usable address: 192.168.1.126
- Broadcast address: 192.168.1.127
##### Subnet 3 – Customer Service Department (VLAN 30)
- Network address: 192.168.1.128
- First usable address: 192.168.1.129
- Last usable address: 192.168.1.190
- Broadcast address: 192.168.1.191

##### 8. Proposed Default Gateway Addresses
For communication between the three VLANs, each subnet will require a default gateway configured on the router.

We will reserve the last usable IP address in each subnet for the router's VLAN subinterface.
| Department | VLAN | Default Gateway |
|------------|:----:|-----------------|
| IT | 10 | 192.168.1.62 |
| Sales | 20 | 192.168.1.126 |
| Customer Service | 30 | 192.168.1.190 |

![](images/3.PNG)

#### 5.3 VLAN Creation and Port Assignment
In this stage, we will configure Virtual Local Area Networks (VLANs) on the Cisco switch to logically separate the three departments. Each department will be assigned a unique VLAN ID, and the corresponding switch ports will be configured as access ports.

We will also configure the port connecting the switch to the router as a trunk port to allow traffic from multiple VLANs to pass through.
##### Step 1: Access the Switch CLI
1. Click on Switch1 in Cisco Packet Tracer.
2. Select the CLI tab.
3. Press Enter to access the command-line interface.
4. Enter privileged EXEC mode and global configuration mode:

```bash
Switch> enable
Switch# configure terminal
Switch(config)#
```
![](images/Switch/1.PNG)

##### Step 2: Create the Departmental VLANs
Create three VLANs and assign switchports corresponding to their respective departments.
##### VLAN 10 – IT Department (Fa0/1–Fa0/3)
```bash
Switch(config)# interface range fa0/1-3
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# exit
```
##### VLAN 20 – Sales Department (Fa0/4–Fa0/6)
```bash
Switch(config)# interface range fa0/4-6
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
Switch(config-if-range)# exit
```
##### VLAN 30 – Customer Service (Fa0/7–Fa0/9)
```bash
Switch(config)# interface range fa0/7-9
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30
Switch(config-if-range)# exit
```
![](images/Switch/2.PNG)

##### Step 3: Configure the Router Connection as a Trunk Port
The switch port Fa0/10 connects to the router. We need to configure this port as a trunk to carry traffic from all three VLANs.
```bash
Switch(config)# interface fa0/10
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
```
![](images/Switch/5.PNG)

##### Step 5: Verify VLAN and Port Configuration
To confirm that the VLANs have been successfully created and the correct ports assigned, execute:
```bash
Switch# show vlan brief
```
This command displays the available VLANs and their assigned switch ports.

To verify the trunk configuration, execute:
```bash
Switch# show interfaces trunk
```
This displays the trunk ports and the VLANs allowed across them.

To view the complete switch configuration, execute:
```bash
Switch# show running-config
```

![](images/Switch/3.PNG)

![](images/Switch/4.PNG)

Review the output to confirm:
- VLAN 10, 20, and 30 have been created.
- The correct access ports have been assigned.
- Fa0/10 is configured as a trunk port.

#### 5.4 Wireless Access Point Configuration
In this stage, we will configure the three wireless access points to provide wireless connectivity to users in their respective departments.

Each access point will be assigned a unique SSID (Wireless Network Name) and secured using WPA2-PSK authentication with a department-specific password.
##### Step 1: Configure IT Wireless Access Point
1. Click on Access Point1.
2. Navigate to the Config tab.
3. Under INTERFACE, select Port 1.
4. Configure the following settings:

</>
| Setting | Value |
|---------|-------|
| SSID | ICT-Wifi |
| Authentication | WPA2-PSK |
| Password | ICT@1234 |

![](images/wifi/1.PNG)

**Repeat the process to configure the remaining 2 access points, Sales and Customer Service as shown below**

![](images/wifi/2.PNG)

</>
| Department | Access Point | SSID | Security |
|------------|--------------|------|----------|
| IT | Access Point1 | ICT-Wifi | WPA2-PSK |
| Sales | Access Point2 | Sales-Wifi | WPA2-PSK |
| Customer Service | Access Point3 | CustomerS-Wifi | WPA2-PSK |

**Note:** Ensure that each access point is connected to the appropriate switch port assigned to its departmental VLAN.

#### 5.5 Router-on-a-Stick Configuration
In this stage, we will configure the Cisco router to facilitate communication between the three departmental VLANs using the Router-on-a-Stick technique.

This involves enabling the router's physical interface and creating three subinterfaces, each associated with a specific VLAN. Each subinterface will be assigned the last usable IP address of its respective subnet to serve as the departmental default gateway.
##### Step 1: Access Router CLI and Enable the Interface
1. Click on Router1 in Cisco Packet Tracer.
2. Select the CLI tab.
3. Enter privileged EXEC mode and global configuration mode.
4. Enable the GigabitEthernet 0/0 interface using no shutdown.
```bash
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# no shutdown
Router(config-if)# exit
```
![](images/router/1.PNG)

##### Step 2: Create and Configure VLAN Subinterfaces
We will create three subinterfaces, one for each departmental VLAN. Each subinterface will be configured with 802.1Q encapsulation and its respective gateway IP address.

**VLAN 10 – IT Department**
```bash
Router(config)# interface gigabitEthernet 0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.1.62 255.255.255.192
Router(config-subif)# exit
```
**VLAN 20 – Sales Department**
```bash
Router(config)# interface gigabitEthernet 0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.1.126 255.255.255.192
Router(config-subif)# exit
```
**VLAN 30 – Customer Service Department**
```bash
Router(config)# interface gigabitEthernet 0/0.30
Router(config-subif)# encapsulation dot1Q 30
Router(config-subif)# ip address 192.168.1.190 255.255.255.192
Router(config-subif)# exit
```
![](images/router/2.PNG)

##### Step 3: Save and Verify Router Configuration
After configuring the three subinterfaces, save the configuration:
```bash
Router# copy running-config startup-config
```
To verify the saved configuration, execute:
```bash
Router# show startup-config
```
![](images/router/3.PNG)

![](images/router/4.PNG)

#### 5.6 DHCP Configuration
In this stage, we will configure the Cisco router to provide Dynamic Host Configuration Protocol (DHCP) services to the three departmental VLANs.

DHCP will automatically assign IPv4 addresses, subnet masks, default gateways, DNS server addresses, and domain names to connected devices, eliminating the need for manual IP configuration.
##### Step 1: Enable DHCP Service
Access the router CLI and enter global configuration mode. Enable the DHCP service using:
```bash
Router> enable
Router# configure terminal
Router(config)# service dhcp
```

##### Step 2: Create DHCP Pools for Each Department
We will create a separate DHCP pool for each VLAN, specifying its network address, subnet mask, default gateway, DNS server, and domain name.

**A. IT Department (VLAN 10)**
```bash
Router(config)# ip dhcp excluded-address 192.168.1.62
Router(config)# ip dhcp pool ICT
Router(dhcp-config)# network 192.168.1.0 255.255.255.192
Router(dhcp-config)# default-router 192.168.1.62
Router(dhcp-config)# dns-server 192.168.1.62
Router(dhcp-config)# domain-name ICT.com
Router(dhcp-config)# exit
```

**B. Sales Department (VLAN 20)**
```bash
Router(config)# ip dhcp excluded-address 192.168.1.126
Router(config)# ip dhcp pool Sales
Router(dhcp-config)# network 192.168.1.64 255.255.255.192
Router(dhcp-config)# default-router 192.168.1.126
Router(dhcp-config)# dns-server 192.168.1.126
Router(dhcp-config)# domain-name Sales.com
Router(dhcp-config)# exit
```

**C. Customer Service Department (VLAN 30)**
```bash
Router(config)# ip dhcp excluded-address 192.168.1.190
Router(config)# ip dhcp pool Customer-Service
Router(dhcp-config)# network 192.168.1.128 255.255.255.192
Router(dhcp-config)# default-router 192.168.1.190
Router(dhcp-config)# dns-server 192.168.1.190
Router(dhcp-config)# domain-name CustomerService.com
Router(dhcp-config)# exit
```
**Note**: The ip dhcp excluded-address commands reserve the router's gateway addresses so DHCP does not accidentally assign them to end-user devices.
![](images/router/5.PNG)

**Note:** The DNS addresses above follow the proposed configuration. They advertise the router gateway addresses as DNS servers; an actual DNS service would need to be configured or provided separately for domain-name resolution.

#### 5.7 End-Device Configuration and Connectivity Testing
In this stage, we will configure the end devices to obtain IP addresses automatically through DHCP and connect wireless devices to their respective departmental Wi-Fi networks.
First, add a laptop and a smartphone to each department, that we'll use to test wireless connectivity.
![](images/ip%20addresses/4.PNG)

##### Step 1: Configure PCs to Obtain IP Addresses Automatically
For each departmental PC and Printer:
1. Click on the PC/Printer in Cisco Packet Tracer.
2. Navigate to the Config tab.
3. Select FastEthernet0 under INTERFACE.
4. Select DHCP under IP Configuration.
5. Wait a few seconds for the router to assign an IP address automatically.
The PC/Printer should display its assigned IPv4 address, subnet mask, and default gateway.
![](images/ip%20addresses/1.PNG)

![](images/ip%20addresses/2.PNG)

Repeat the same procedure for the remaining PCs and Printers in Sales and Customer Service.

##### Step 2: Connect Smartphones to Wireless Networks
To connect a smartphone to its departmental Wi-Fi network:
1. Click on the smartphone.
2. Navigate to the Config tab.
3. Select Wireless0.
4. Enter the appropriate SSID and WPA2-PSK password.
Use the following wireless credentials:
</>
| Department | SSID | Password |
|------------|------|----------|
| IT | ICT-Wifi | ICT@1234 |
| Sales | Sales-Wifi | Sales@1234 |
| Customer Service | CustomerS-Wifi | CustomerS@1234 |
![](images/ip%20addresses/phone/1.PNG)

![](images/ip%20addresses/phone/2.PNG)

#### Step 3: Configure Laptops for Wireless Connectivity
Some laptops in Packet Tracer require a wireless network module before they can connect to Wi-Fi.

Follow these steps:
1. Click on the laptop and navigate to the Physical tab.

![](images/ip%20addresses/pc/6.PNG)

2. Switch off the laptop using the power button.
3. Remove the existing network module.
4. Replace it with the WPC300N wireless module.

![](images/ip%20addresses/pc/1.PNG)
   
6. Power the laptop back on.

![](images/ip%20addresses/pc/2.PNG)

**Configure the wireless connection:**
7. Navigate to Desktop → PC Wireless.

![](images/ip%20addresses/pc/3.PNG)

8. Select the Connect tab.
9. Click Refresh to display available wireless networks.
10. Select the appropriate departmental SSID.

![](images/ip%20addresses/pc/4.PNG)

11. Enter the corresponding WPA2-PSK password and click Connect.

![](images/ip%20addresses/pc/5.PNG)

Repeat for laptops in the other departments, selecting their respective wireless networks.

![](images/ip%20addresses/pc/8.PNG)

After completing these configurations:
- All departmental PCs should automatically obtain IPv4 addresses through DHCP.
- Smartphones should connect successfully to their respective departmental Wi-Fi networks.
- Laptops should detect and connect to the appropriate wireless networks.
- Each device should receive an IP address belonging to its assigned departmental subnet.


#### Next step: 5.8 – Network Verification and Troubleshooting.

We will use commands such as ipconfig and ping to verify IP address allocation and test communication between devices in different VLANs.

from IT department smartphone1, we will ping laptop3 located in customer service, which has ip address **192.168.1.135**

![](images/pings/1.PNG)

![](images/pings/2.PNG)

As shown in the image above, It indicate that a ping was successful, which means there's connectivity among devices and departments. Try pinging between other remaining devices.
