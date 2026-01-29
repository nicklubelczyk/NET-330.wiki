DHCP!


## Troubleshooting
* DHCP Server 

Permanent Configuration (NetworkManager - Recommended):
Ensure NetworkManager is managing the interface.
Edit /etc/NetworkManager/NetworkManager.conf and set managed=true.
Restart NetworkManager:
bash
sudo systemctl restart NetworkManager