# Multi-Vlan-Office-Network-with-Management-Vlan-and-SSH-Access
This project demonstrates a multi-VLAN office network with a dedicated management VLAN for secure administrative access.

# Multi-VLAN Office Network with Management VLAN and SSH Access

## **Project Description**
This project demonstrates a **multi-VLAN office network** with a dedicated **management VLAN** for secure administrative access. It simulates a small organizational network with the following features:

- **Departmental VLANs (10, 20, 30)** to segregate traffic for HR, Finance, and IT.  
- **Management VLAN (99)** for network administration, providing secure access to switches and routers.  
- **Router-on-a-stick configuration** to enable inter-VLAN routing between departments.  
- **SSH access** for remote administration, with a privileged admin account.  
- **Trunking and native VLAN configuration** to ensure proper VLAN tagging and secure management traffic.

This setup emphasizes **network segmentation, security, and best practices** in VLAN design, while providing a realistic environment for learning **VLAN configuration, inter-VLAN routing, and network management**.

---

## **Network Topology**
![Network Topology](topology.png)  
*Replace `topology.png` with a screenshot or diagram of your Packet Tracer setup.*

**Topology Overview:**
- Switch (SW1) connects all VLANs and hosts VLAN 99 for management.  
- Router handles inter-VLAN routing via sub-interfaces.  
- Admin PC on a separate subnet or VLAN 99 can SSH into switch for configuration.  
- Department PCs are connected to access ports in VLANs 10, 20, and 30.

---

## **IP Addressing Scheme**

| Device          | Interface | VLAN     | IP Address       | Subnet Mask   | Default Gateway |
|-----------------|-----------|----------|-----------------|----------------|-----------------|
| SW1             | VLAN 99   | 99       | 192.168.99.1    | 255.255.255.0  | 192.168.99.10   |
| Router          | G0/0.10   | 10       | 192.168.10.10   | 255.255.255.0  | -               |
| Router          | G0/0.20   | 20       | 192.168.20.10   | 255.255.255.0  | -               |
| Router          | G0/0.30   | 30       | 192.168.30.10   | 255.255.255.0  | -               |
| Router          | G0/0.99   | 99       | 192.168.99.10   | 255.255.255.0  | -               |
| Admin PC        | NIC       | 99       | 192.168.1.2     | 255.255.255.0  | 192.168.99.254  |
| Department PCs  | NIC       | 10/20/30 | Example: 192.168.10.2 | 255.255.255.0 | Router VLAN gateway |

---

## **Configuration Commands**

### **Switch (SW1)**

```bash
# VLAN Creation
vlan 10
name HR
vlan 20
name Finance
vlan 30
name IT
vlan 99
name MANAGEMENT

# Assign VLANs to ports
interface fastEthernet0/2
 switchport mode access
 switchport access vlan 10
interface fastEthernet0/3
 switchport mode access
 switchport access vlan 10
# Repeat for VLANs 20, 30, 99

# Trunk uplink to router
interface gigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,99
 switchport trunk native vlan 99

# VLAN 99 management interface
interface vlan 99
 ip address 192.168.99.1 255.255.255.0
 no shutdown
ip default-gateway 192.168.99.254

# SSH configuration
hostname SW1
ip domain-name office.local
username admin privilege 15 secret cisco123
line vty 0 4
 login local
 transport input ssh
crypto key generate rsa


------------------------------
Router

interface gigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.10 255.255.255.0

interface gigabitEthernet0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.10 255.255.255.0

interface gigabitEthernet0/0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.10 255.255.255.0

interface gigabitEthernet0/0/0.99
 encapsulation dot1Q 99
 ip address 192.168.99.10 255.255.255.0

interface gigabitEthernet0/0/0
 no shutdown

interface gigabitEthernet 0/0/1
ip address 192.168.1.10 255.255.255.0
no shutdown
