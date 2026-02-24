# Switching Fundamentals

## Topics Covered
- MAC Address Table  
- VLAN (Access & Trunk)  
- Inter-VLAN Routing (basic concept)  
- Port Security  
- STP (Spanning Tree Protocol - basics)

---

## VLAN
- VLAN separates broadcast domains  
- Improves security and performance  
- Access port: connects end devices  
- Trunk port: carries multiple VLANs  

### Sample Config (Cisco)

Switch(config)# vlan 10 Switch(config-vlan)# name SALES
Switch(config)# interface f0/1 
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
---

## Port Security
- Limits MAC addresses per port  
- Prevents unauthorized devices  

### Sample Config

Switch(config)# interface f0/2 
Switch(config-if)# switchport mode access 
Switch(config-if)# switchport port-security 
Switch(config-if)# switchport port-security maximum 1 
Switch(config-if)# switchport port-security violation shutdown

## What I Learned
- VLANs isolate traffic and improve security  
- Port security blocks unknown devices  
- Trunk ports are required between switches
enable
configure terminal

! Create VLANs
vlan 10
 name SALES
exit

vlan 20
 name HR
exit

! Assign ports to VLANs
interface fastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit

interface fastEthernet0/2
 switchport mode access
 switchport access vlan 20
exit

! Trunk link (to another switch/router)
interface fastEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit

! Verify
show vlan brief
show interfaces trunk

created VLAN 10 & 20, assigned access ports, and configured a trunk for inter-switch connectivity
  
