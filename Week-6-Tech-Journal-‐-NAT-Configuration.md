## Lab 1 Overview
In this lab, we have a web server connected to Router 1. Our web server is using the  **Private** IP address of 10.0.0.2. We want to configure static NAT to masquerade the source IP, so we want to use a static "mapping" of 50.0.0.1 as the  **public IP address**  for this server. Our task is to configure NAT on Router 1 to translate to the web server's local IP of 10.0.0.2 to a public address of 50.0.0.1.
**We want 10.0.0.2 to be accessible as 50.0.0.1 from 30.0.0.2**
![static_nat_blank (1)](https://github.com/user-attachments/assets/6d797f62-a9b5-47a2-9223-f860d223c849)

## Configuring Router Interfaces:
### Configure Interfaces on Router 1 (R1):
	Router>enable
	Router#configure terminal
	Router(config)#hostname R1
	R1(config)#interface fastethernet 0/0
	R1(config-if)#ip address 10.0.0.1 255.0.0.0
	R1(config-if)#no shutdown
	R1(config-if)#exit
	R1(config)#interface serial 0/0/0
	R1(config-if)#ip address 20.0.0.2 255.0.0.0
	R1(config-if)#no shutdown
	R1(config-if)#exit
### Configure Interfaces on Router 0 (R0):
	Router>enable
	Router#configure terminal
	Router(config)#hostname R0
	R0(config)#interface fastethernet 0/0
	R0(config-if)#ip address 30.0.0.1 255.0.0.0
	R0(config-if)#no shutdown
	R0(config-if)#exit
	R0(config)#interface serial 0/0/0
	R0(config-if)#ip address 20.0.0.1 255.0.0.0
	R0(config-if)#clock rate 64000
	R0(config-if)#bandwidth 64
	R0(config-if)#no shutdown
	R0(config-if)#exit
	
## Setting Up Static NAT
### IP Routing
Router 1:
	
	R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1
Router 0:

	R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2
### Define Inside and Outside on Interfaces:
	R1(config)#interface fastEthernet 0/0
	R1(config-if)#ip nat inside
	R1(config-if)#exit
	R1(config)#interface serial 0/0/0
	R1(config-if)#ip nat outside
	R1(config-if)#exit
### Create Static Rule:
	R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1