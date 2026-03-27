## Define the BGP Instance
Each router belongs to an Autonomous System. Every router in the group uses the same AS number. Routers in different organizations will have different AS numbers.

How to give a router an AS number:
```
router bgp <AS-NUMBER>
```
## Define BGP Peers
eBGP (peering with a different AS):
```
neighbor 192.168.2.1 remote-as 1010
```

iBGP (peering within the same AS):
```
neighbor 192.168.1.1 remote-as 3033
```
## Advertise Networks

Manually tell BGP which networks to advertise to peers.
The network must exist in the routing table first.
```
network <NETWORK-ADDRESS> mask <SUBNET-MASK>
```
## Redistribute Routes into BGP

Pull routes from another routing protocol (like OSPF) directly into BGP.
```
redistribute ospf <PROCESS-ID> match internal external
```
##  Default Route and OSPF Integration

On the router that connects your internal network to the outside world,
you need to:

**1. Add a static default route pointing to your upstream peer:**
```
ip route 0.0.0.0 0.0.0.0 <UPSTREAM-PEER-IP>
```
**2. Advertise that default route into OSPF so internal routers know
where to send traffic destined outside the network:**
```
router ospf <PROCESS-ID>
default-information originate
```