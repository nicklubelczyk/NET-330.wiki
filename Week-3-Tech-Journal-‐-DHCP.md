DHCP!


## Troubleshooting
* Client was sending discover packet, but DHCP couldn't listen to

Permanent Configuration (NetworkManager - Recommended):
Ensure NetworkManager is managing the interface.
Edit /etc/NetworkManager/NetworkManager.conf and set managed=true.
Restart NetworkManager:
bash
sudo systemctl restart NetworkManager