# Lab Overview
In this lab we worked with cisco routers in a hardware scenario, and were tasked with creating a simple network. The network consisted of 2 lab machines connected by ethernet cords attached to a switch between them. We used a CISCO 1841 router and 2 NETGEAR switches, as well as 2 PCs running Kali Linux.
## Commands Used:
How to assign gateway addresses to Router interfaces:
```
Router# configure terminal
Router(config)# interface [interface-name]
Router(config-if)# ip address [ip-address] [subnet-mask]
```
How to enable Cisco router ports from being "Administratively Down:
```
Router(config-if)# no shutdown
Router(config-if)# end
Router# write memory
```
How to save changed settings in Cisco routers and make it persistent:
```
Router# copy running-config startup-config
```
## How to Reset a Cisco Router
- Have Putty or some other terminal program running on port connected to the router console cable
- As router starts to boot send a break signal (Ctrl-Break on Putty)
- This should put the router in ROMMON mode. 
- Type ``` confreg 0x2142 ```  This sets a bit in the router to bypass the startup configuration
- Type ``` reset ``` to reboot the router. 
- Respond ``` no ``` to all startup questions
- Type ``` enable ``` to get into privileged mode
- Get the startup configuration into memory: ``` copy startup-config running-config ```
- Enter configuration mode by typing: ``` configure terminal ```
- Set a password by typing enable secret aSecretPassword
- Put the configuration register back to boot from startup:``` config-register 0x2102 ```
- Save your password:``` copy running-config startup-config ```
- You can now reboot or restart your router.
## Issues We Ran Into
-   Issue with putty where the session was configured but the session had to be switched to serial mode before the connection would work.
-   Was attempting to run the `copy running-config startup-config` from `Router(config)#`. Resolved by exiting from `(config)` and running the command from Router#.
-   Unable to ping the router from either machine. This was due to not turning on the ports for the ethernets on the router. Once we configured the FastEthernet ports on the router they needed to be turned on. Without doing that they are administratively down.
-   We could not ping the laptop at 192.168.3.10, this issue was due to cabling. The ethernet between the switch and the laptop was not properly connected, and fixing this connection solved the issue.