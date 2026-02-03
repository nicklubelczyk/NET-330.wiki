## DHCP Pools

| Pool | VLAN | Gateway | Start IP | Subnet Mask | Max Users |
|-----------|------|---------|----------|-------------|-----------|
| serverPool | 1 | 10.34.100.1 | 10.34.100.100 | 255.255.255.0 | 75 |
| FacStaff-Pool | 150 | 10.34.1.1 | 10.34.1.100 | 255.255.255.0 | 150 |
| Student-Pool | 150 | 10.34.2.1 | 10.34.2.100 | 255.255.254.0 | 500 |
| Lab1-Pool | 150 | 10.34.12.1 | 10.34.12.20 | 255.255.255.192 | 50 |
| Lab2-Pool | 150 | 10.34.12.65 | 10.34.12.84 | 255.255.255.192 | 50 |
## How to Create DHCP Pools
1.  Click DHCP-01
2. Go to Services tab and click DHCP
3.  Toggle Service to ON
4.  Configure default serverPool with the Management VLAN settings
5.  Click "Add" to create new pools for the other VLANs
6.  Enter the pool name, default gateway, start IP range, subnet mask, and max users
7.  Save each pool
## IP Helper on Packet Tracer
How to send DHCP messages over different VLANs

		Router> enable
		Router# configure terminal
		Router(config)# interface vlan XXX
		Router(config-if)# ip helper-address XXX (IP of the DHCP server)
		Router(config-if)# exit
## Client Configuration
1.  Click on the device
2.  Go to Desktop, IP Configuration
3.  Change from Static to DHCP
###  - Remember to save configs or else they'll delete when it turns off!


