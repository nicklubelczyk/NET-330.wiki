
# Overview:
In this lab we went over creating subnets for our network, and also setting up VLANs. Not only did we configure hosts to talk to one another on their own VLANs, but how to network between VLANs using a router. Very helpful when thinking about how to construct your network.
## What Mode Am I In?
**Switch>**  - User mode, no edits can be made and not much can be done.
**Switch#**  - Privileged mode, can view configurations (similar to sudo in linux).
**Switch(config)#** - Global configuration mode, can make changes.
**Switch(config-if)#** - Configuration mode for specifically configuring a port.
## Navigation Commands
**enable** - Go from User mode to Privileged mode.
**configure terminal** - Go from Privileged mode to Global Configuration.
**interface** XXX - Configure a interface on the switch.
**exit** - drop down a level.
**end** - got straight to Privileged mode.

## How to create VLANs on Cisco Switches

    Switch> enable
    Switch# configure terminal
    Switch(config)# vlan XXX
    Switch(config-vlan)# name NAME
    Switch(config-vlan)# exit
## How to set Trunk and Access Ports
How to configure multiple interfaces on a switch at the same time and assign it to the same vlan:

    Switch(config)# interface range FastEthernet 0/x-y
    Switch(config-if-range)# switchport access vlan x

    

 How to set the VLAN Access port:
 
    Switch(config)# interface FastEthernet XXX
    Switch(config-if)# switchport mode access
    Switch(config-if)# switchport access vlan XXX
  How to set VLAN Trunk port (Edge):
  
    Switch(config)# interface FastEthernet XXX
    Switch(config-if)# switchport mode trunk
    Switch(config-if)# switchport trunk allowed vlan XXX,XXX,...
    Switch(config-if)# exit
How to set VLAN Trunk Port (Core):

    Switch(config)# interface FastEthernet XXX
    Switch(config-if)# switchport trunk encapsulation dot1q
    Switch(config-if)# switchport mode trunk
    Switch(config-if)# switchport trunk allowed vlan XXX,XXX,...
    Switch(config-if)# exit

## Enable Ip Routing

    (config)ip routing (turns on routing on multilayer switches)
    (config)interface vlan 100 (brings you into vlan interface config mode)
    (config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
    NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan

## My Subnet Table
| VLAN | VLAN_NAME  | Hosts Needed | Network         | Netmask           | Router Address |
|------|------------|--------------|-----------------|-------------------|----------------|
| 200  | StuWireless| 900          | 10.22.0.0/22    | 255.255.252.0     | 10.22.0.1      |
| 210  | FSWireless | 650          | 10.22.4.0/22    | 255.255.252.0     | 10.22.4.1      |
| 110  | Student    | 450          | 10.22.8.0/23    | 255.255.254.0     | 10.22.8.1      |
| 1    | Management | 250          | 10.22.10.0/24   | 255.255.255.0     | 10.22.10.1     |
| 100  | FacStaff   | 200          | 10.22.11.0/24   | 255.255.255.0     | 10.22.11.1     |
| 130  | StuLab1    | 35           | 10.22.12.0/26   | 255.255.255.192   | 10.22.12.1     |
| 140  | StuLab2    | 35           | 10.22.12.64/26  | 255.255.255.192   | 10.22.12.65    |

## Troubleshooting
Suprisingly, I did not have any troubles with this lab. I have done very similar labs before in previous classes, and I'm very comfortable with both subnetting and VLANs.