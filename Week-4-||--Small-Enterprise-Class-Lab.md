# Overview
Made a simple network consisting of a Router, 2 switches on two different VLANs, and a machine on each switch.
## Equipment used:
-   1 Cisco Router
    
-   2 Cisco Switches (3750’s
    

-   3 Power Cables
    
-   1 Console Cable
    

-   4 Ethernet Cables
    
-   3 Workstations
    
-   1 to Console into switches and have Canvas/Lab materials
    
-   2 to boot to kali with USB tokens - they will be your Clinic and Admin PCs

# Commands Used:
## Setting VLANS on a router:

	Router(config)# interface gigabitethernet 0/0.XXX <- VLAN
	Router(config-subif)# encapsulation dot1Q XXX
	Router(config-subif)# ip address 192.168.10.1 255.255.255.0
	Router(config-subif)# exit
## Setting VLANS on a switch (Access):
	Switch> enable
	Switch# configure terminal
	Switch(config)# interface fastethernet 0/1
	Switch(config-if)# switchport mode access
	Switch(config-if)# switchport access vlan XX
	Switch(config-if)# exit
## Setting VLANS on a switch (Trunk):
	Switch> enable
	Switch# configure terminal
	Switch(config)# interface gigabitethernet 0/1
	Switch(config-if)# switchport trunk encapsulation dot1q
	Switch(config-if)# switchport mode trunk
	Switch(config-if)# switchport trunk allowed vlan XXX,XXX,...
	Switch(config-if)# no shutdown
	Switch(config-if)# exit
## Show VLANS on switch:
	Switch# show vlan brief
## Show Vlans on Router:
	Router# show ip interface brief
## How to wipe an interface on a router:
	Router> enable
	Router# configure terminal
	Router(config)# default interface gigabitethernet 0/0

# Help
## How to Reset a Cisco Switch

1. Hold the "mode" button and power on the switch (plug it in)

2. After about 15 seconds you should see output similar to:

		The system has been interrupted prior to initializing the
		flash filesystem. The following commands will initialize
		the flash filesystem, and finish loading the operating
		system software:
		flash_init
		load_helper
		boot
		switch:
3. You are now in recovery mode. You will need to mount "flash" so you can work with the config files

-   type the command `flash_init` - this will initialize (aka mount) the flash file system
    

4. Once initialized, you should be able to use `dir flash:` to see the contents of flash

5. From here, you can delete the configuration (config.text) and the vlan database (vlan.dat) using the following commands:

		del flash:config.text
		del flash:vlan.dat

> on Catalyst Switches, these are synched with the configuration files in NVRAM - deleting them here will cause the switch to boot without a startup-config. So it will boot to the factory-fresh default config
6. Type `boot` and the switch will boot to its factory fresh state! Type "N" for entering setup

## Troubleshooting
-   First tried to use the Netgear switches, these required a proprietary application installation to set up the switches. So we switched to the catalyst switches.
-   We then ran into an issue of not being able to console into one of the catalyst switches. To fix this we got a different catalyst switch.
-   When consoling into the first switch there was a password set on the switch. Reset the whole switch.
- Another issue we ran into is that there was a pre-existing Vlan on the router. To fix this we deleted all Vlans on the router, and rebuilt them.