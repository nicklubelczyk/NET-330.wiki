## OSPF Configuration on Cisco Routers
For this lab, we just created OSPF instances that advertised all of its network on Area 0, allowing all the routers to know where each subnet lives so it can calculate a quick path between them. This is similar to RIP, but much more modern and efficient.

**Border-Router1:**

```
enable
configure terminal
router ospf 1
network 10.22.1.0 0.0.0.7 area 0
exit
```

**DataCenter-Router3:**

```
enable
configure terminal
router ospf 1
network 10.22.1.0 0.0.0.3 area 0
network 10.22.1.20 0.0.0.3 area 0
network 10.22.1.32 0.0.0.3 area 0
exit
```

**East-Router2:**

```
enable
configure terminal
router ospf 1
network 10.22.1.20 0.0.0.3 area 0
network 10.22.20.0 0.0.0.255 area 0
exit
```

**West-Router4:**

```
enable
configure terminal
router ospf 1
network 10.22.1.32 0.0.0.3 area 0
network 10.22.40.0 0.0.0.255 area 0
exit
```
## OSPF Authentication

**Border-Router1**
```
enable
configure terminal
interface GigabitEthernet0/0
ip ospf authentication
ip ospf authentication-key cisco
exit
```
**DataCenter-Router3**
```
enable
configure terminal
interface GigabitEthernet0/0
ip ospf authentication
ip ospf authentication-key cisco
exit
interface GigabitEthernet0/1
ip ospf authentication
ip ospf authentication-key cisco
exit
interface GigabitEthernet0/2
ip ospf authentication
ip ospf authentication-key cisco
exit
```
**East-Router2**
```
enable
configure terminal
interface GigabitEthernet0/0
ip ospf authentication
ip ospf authentication-key cisco
exit
interface GigabitEthernet0/1
ip ospf authentication
ip ospf authentication-key cisco
exit
```
**West-Router4**
```
enable
configure terminal
interface GigabitEthernet0/0
ip ospf authentication
ip ospf authentication-key cisco
exit
interface GigabitEthernet0/1
ip ospf authentication
ip ospf authentication-key cisco
exit
```
## Useful Diagnostic Commands

```
show ip route

show ip ospf neighbor

show ip interface brief

show run | section ospf

clear ip ospf process

```