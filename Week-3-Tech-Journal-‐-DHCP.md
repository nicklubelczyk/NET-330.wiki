## Set-up DHCP Server (Kali)
How to set up a DHCP server
 1. `sudo apt install isc-dhcp-server`
 2. Assign a manual IP address
 3. edit `/etc/default/isc-dhcp-server`
	 - update line to `INTERFACESv4="eth0"`
4. edit `/etc/dhcp/dhcpd.conf` with configuration below
5. start DHCP server with `sudo systemctl start isc-dhcp-server`

## DHCP Configuration
The configuration we used in this lab that we put in the bottom of `/etc/default/isc-dhcp-server`

		subnet 192.168.1.0 netmask 255.255.255.0 {
			range 192.168.1.200 192.168.1.205;
			option routers 192.168.1.1;
			}
		Subnet 192.168.3.0 netmask 255.255.255.0 {
			range 192.168.3.200 192.168.3.205;
			option routers 192.168.3.1;
			}

## DHCP Relay
How to send DHCP messages over different subnets or networks.

		Router> enable
		Router# configure terminal
		Router(config)# interface FastEthernet 0/X
		Router(config-if)# ip helper-address 10.1.1.50 ! IP of the DHCP server
		Router(config-if)# exit

## Permanent Configuration of DHCP

 1. Edit /etc/NetworkManager/NetworkManager.conf and set `managed=true`
 2. sudo systemctl restart NetworkManager

## Automatic Time Synchronization

		sudo timedatectl set-ntp true

## Troubleshooting:

-   Skiff server could not ping out to the client. Fixed once we realized the Skiff server remained connected to internet instead of Router
    
-   Ensure the correct interfaces are configured with the proper subnets
    
-   IPhelper was set to the wrong interface and required reconfiguration
    
-   Run permanent configuration for DHCP for ease of mind
    
-   Fix time drift by running Automatic Time Sync