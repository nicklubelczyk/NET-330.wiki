
## Network Subnet Table
| Name       | Network Address | Subnet Mask     | VLAN ID | Host Range              | Default Gateway | DHCP Pool               |
|------------|-----------------|-----------------|---------|-------------------------|-----------------|-------------------------|
| Clinic     | 10.8.0.0/23     | 255.255.254.0   | 100     | 10.8.0.1 - 10.8.1.254   | 10.8.0.1        | 10.8.0.50 - 10.8.1.254  |
| Visitor    | 10.8.2.0/23     | 255.255.254.0   | 110     | 10.8.2.1 - 10.8.3.254   | 10.8.2.1        | 10.8.2.50 - 10.8.3.254  |
| Office     | 10.8.4.0/23     | 255.255.254.0   | 120     | 10.8.4.1 - 10.8.5.254   | 10.8.4.1        | 10.8.4.50 - 10.8.5.254  |
| Counseling | 10.8.6.0/24     | 255.255.255.0   | 130     | 10.8.6.1 - 10.8.6.254   | 10.8.6.1        | 10.8.6.50 - 10.8.6.254  |
| Default    | 10.8.7.0/24     | 255.255.255.0   | 1       | 10.8.7.1 - 10.8.7.254   | 10.8.7.1        | 10.8.7.50 - 10.8.7.254  |

## Important Commands Used:
### No Shutdown
How to enable the default VLAN 1 on the router: 
		
		Configure terminal
		interface vlan 1
		no shutdown

## DNS Server Setup
Very simple and straight forward through the packet tracer GUI, no real documentation just assign the IP's to domains and you're golden!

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

## Commands I Already Knew (But Good to Note!):
### How to create VLANs on Cisco Switches

    Switch> enable
    Switch# configure terminal
    Switch(config)# vlan XXX
    Switch(config-vlan)# name NAME
    Switch(config-vlan)# exit
### How to set Trunk and Access Ports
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

### Enable Ip Routing

    (config)ip routing (turns on routing on multilayer switches)
    (config)interface vlan 100 (brings you into vlan interface config mode)
    (config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
    NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan