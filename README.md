# 🌐 Enterprise Network Design and Implementation

A complete **Enterprise Network Design and Implementation** project developed using **Cisco Packet Tracer**.

This project demonstrates the design, configuration, security, and testing of an enterprise network connecting a **Head Office and Branch Office** using industry-relevant networking technologies and Cisco IOS configurations.

---

## 🎯 Project Overview

The objective of this project is to design and implement a reliable and secure enterprise network infrastructure that supports:

* 🏢 Head Office connectivity
* 🏢 Branch Office connectivity
* 📡 Dynamic IP addressing
* 🔄 Dynamic routing
* 🌍 Network Address Translation
* 🛡️ Access control
* 🔐 Switch security
* 🔗 Link redundancy
* 🌐 End-to-end communication

The network was designed and tested using **Cisco Packet Tracer**.

---

## 🖧 Network Topology

<img width="1163" height="756" alt="Network Topology Diagram" src="https://github.com/user-attachments/assets/1234cbc6-f6ee-4162-a769-bc521c5e3477">

---

## 🚀 Key Features

### 🔄 OSPF Routing

* Dynamic routing using OSPF
* OSPF neighbor establishment
* Automatic route learning
* Improved scalability compared with static routing

### 📡 DHCP

* Automatic IP address assignment
* Default gateway configuration
* Network-wide client addressing
* Reduced manual configuration

### 🌍 NAT/PAT

* Private-to-public address translation
* Internet connectivity simulation
* Port Address Translation (PAT)
* NAT verification using Cisco IOS commands

### 🛡️ Access Control Lists (ACL)

* Traffic filtering
* Network access restrictions
* Basic network security implementation
* Controlled communication between network segments

### 🔐 Port Security

* Switch port protection
* MAC address-based security
* Prevention of unauthorized device access
* Port security verification

### 🔗 EtherChannel

* Link aggregation
* Increased bandwidth
* Improved redundancy
* Multiple physical links combined into a logical link

### 🏢 Head Office & Branch Office

* Inter-office connectivity
* Dynamic routing between locations
* End-to-end communication
* Enterprise-style network architecture

---

# 🛠️ Technologies & Tools

| Technology          | Purpose                       |
| ------------------- | ----------------------------- |
| Cisco Packet Tracer | Network simulation            |
| Cisco IOS           | Router & switch configuration |
| OSPF                | Dynamic routing               |
| DHCP                | Automatic IP addressing       |
| NAT/PAT             | Address translation           |
| ACL                 | Traffic filtering             |
| Port Security       | Switch security               |
| EtherChannel        | Link aggregation              |
| IPv4                | Network addressing            |

---

# 🖧 Network Architecture

```text
                    ┌─────────────────────┐
                    │      Internet       │
                    └──────────┬──────────┘
                               │
                         ┌─────▼─────┐
                         │   Router  │
                         │   / NAT   │
                         └─────┬─────┘
                               │
                     ┌─────────▼─────────┐
                     │    Head Office    │
                     │                   │
                     │ Router + Switches │
                     │ OSPF / ACL / DHCP │
                     └─────────┬─────────┘
                               │
                         WAN / OSPF
                               │
                     ┌─────────▼─────────┐
                     │   Branch Office   │
                     │                   │
                     │ Router + Switches │
                     │   OSPF / DHCP     │
                     └─────────┬─────────┘
                               │
                       ┌───────▼────────┐
                       │ Client Devices │
                       └────────────────┘
```

---

# 🔧 Network Configuration

## 1. OSPF

OSPF is configured to dynamically exchange routing information between routers.

### Configuration

```cisco
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.255 area 0
 network 192.168.10.0 0.0.0.255 area 0
```

### Verify OSPF Neighbors

```cisco
show ip ospf neighbor
```

### Verify OSPF Routes

```cisco
show ip route ospf
```

---

## 2. DHCP

DHCP is used to automatically assign IP addresses to client devices.

### Configuration

```cisco
ip dhcp pool LAN
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

### Verify DHCP

```cisco
show ip dhcp binding
```

---

## 3. NAT/PAT

NAT/PAT is used to translate private IP addresses into a public address.

### Configuration

```cisco
access-list 1 permit 192.168.0.0 0.0.255.255

ip nat inside source list 1 interface g0/0 overload
```

### Verify NAT

```cisco
show ip nat translations
show ip nat statistics
```

---

## 4. ACL

Access Control Lists are used to control network traffic.

### Configuration

```cisco
access-list 100 permit ip 192.168.10.0 0.0.0.255 any
```

### Verify ACL

```cisco
show access-lists
```

---

## 5. Port Security

Port Security is configured on access ports to restrict unauthorized devices.

### Configuration

```cisco
interface fa0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
```

### Verify Port Security

```cisco
show port-security
```

---

## 6. EtherChannel

EtherChannel combines multiple physical links into one logical connection.

### Configuration

```cisco
interface range fa0/1-2
 channel-group 1 mode active
```

### Verify EtherChannel

```cisco
show etherchannel summary
```

---

# 🧪 Testing & Verification

The network was tested to verify that the implemented technologies work correctly.

| Test                        | Result       |
| --------------------------- | ------------ |
| OSPF Neighbor Establishment | ✅ Successful |
| OSPF Route Learning         | ✅ Successful |
| DHCP IP Assignment          | ✅ Successful |
| NAT Translation             | ✅ Verified   |
| ACL Configuration           | ✅ Verified   |
| EtherChannel                | ✅ Verified   |
| Port Security               | ✅ Verified   |
| Head Office Connectivity    | ✅ Successful |
| Branch Office Connectivity  | ✅ Successful |
| End-to-End Ping             | ✅ Successful |

---

# 🔍 Useful Verification Commands

### Check Interfaces

```cisco
show ip interface brief
```

### Check Routing Table

```cisco
show ip route
```

### Check OSPF

```cisco
show ip ospf neighbor
```

### Check NAT

```cisco
show ip nat translations
```

### Check DHCP

```cisco
show ip dhcp binding
```

### Check ACL

```cisco
show access-lists
```

### Check Port Security

```cisco
show port-security
```

### Check EtherChannel

```cisco
show etherchannel summary
```

### Test Connectivity

```cisco
ping <destination-ip>
```

---

# 📁 Project Structure

```text
Enterprise-Network-Design-and-Implementation/
│
├── Enterprise-Network-Design-and-Implementation
├── README.md
└── Activity
```

The main project file contains the **Cisco Packet Tracer network topology and configurations**.

---

# 📚 Skills Demonstrated

This project demonstrates practical knowledge of:

* 💻 Computer Networking
* 🌐 Cisco Networking
* 📡 IPv4 Addressing
* 🔢 Subnetting
* ⚙️ Cisco IOS
* 🔄 OSPF
* 📡 DHCP
* 🌍 NAT/PAT
* 🛡️ ACL
* 🔐 Port Security
* 🔗 EtherChannel
* 🔄 Routing & Switching
* 🔧 Network Troubleshooting
* 🛡️ Network Security
* 🖥️ Cisco Packet Tracer

---

# 🎓 Learning Outcomes

Through this project, I gained practical experience in:

* Designing an enterprise network topology
* Configuring Cisco routers and switches
* Implementing dynamic routing with OSPF
* Configuring DHCP services
* Implementing NAT/PAT
* Creating and applying ACL rules
* Securing switch ports
* Configuring EtherChannel
* Troubleshooting connectivity problems
* Testing and validating network configurations

---

# 🚀 Future Improvements

Possible future enhancements include:

* [ ] VLAN segmentation
* [ ] Inter-VLAN routing
* [ ] SSH remote management
* [ ] Wireless network integration
* [ ] Redundant routing
* [ ] HSRP/VRRP
* [ ] Firewall integration
* [ ] VPN connectivity
* [ ] IDS/IPS integration
* [ ] Network monitoring
* [ ] Syslog server
* [ ] SNMP monitoring
* [ ] Improved network documentation

---

# ⚠️ Disclaimer

This project was developed in **Cisco Packet Tracer** for educational and networking practice purposes.

The configurations are intended for use in a controlled lab environment.

---

# 👨‍💻 Author

## Dulan Madhuka Weerathunga

GitHub:
https://github.com/DulanMadhukaWeerathunga2000

Project Repository:
https://github.com/DulanMadhukaWeerathunga2000/Enterprise-Network-Design-and-Implementation

---

# ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

---

## 📄 License

This project was created for **educational and portfolio purposes**.
