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

## Lab 2 Overview
In Dynamic Nat, translations are made IP to IP. So you need as many global IP address as you have inside local address. That's an issue if you have few global IP address and hundreds of inside local address to translate. In such situations, you need to use PAT.

For this lab, we are going to configure the topology below so that the **private address PC's (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address**
### Making the Default Routes go to Router 2:
	ip route 0.0.0.0 0.0.0.0 30.0.0.2
### Configure PAT:

 1. First, define inside and outside interfaces (look above!)
 2. Here we are making an address pool named "test" for the Public IP addresses that 192.168 clients can use (It only has 1 IP in the pool, 30.0.0.120).

		R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
3. Now we make an access-list that defines which internal IP's can use the Public IP pool.
			
		R1(config)#access-list 1 permit 192.168.0.0 0.0.0.25
4. Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.

		R1(config)#ip nat inside source list 1 pool test overload