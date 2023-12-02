For DHCP Configuration:
First, identify your main network interface. In Proxmox, the default interface is often named ens18.
Open the network configuration file using a text editor:
bash
sudo nano /etc/netplan/01-netcfg.yml

Edit the file to look like this:
yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: true

Under the ethernets section, make sure to indent properly and specify your network interface (e.g., ens18).
Set dhcp4 to true to enable DHCP.
Save the changes (press Ctrl + X, then confirm with Y, and press Enter).
Apply the configuration:
bash
sudo netplan apply
This will apply the DHCP configuration to your network interface.
For Static IP Configuration:
Identify your main network interface, typically ens18 in Proxmox.
Open the network configuration file for editing:
bash
sudo nano /etc/netplan/01-netcfg.yml

Edit the file to configure a static IP address:
yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 172.16.16.16/16   # Set to the desired static IP and subnet
      gateway4: 172.16.0.1   # Replace with your actual gateway address
      nameservers:
        addresses:
          - 172.16.0.1       # Replace with your DNS server(s)
          - 8.8.8.8           # Replace with your DNS server(s)

Be sure to indent correctly and specify your network interface (ens18).
Replace 172.16.16.16/16 with your desired static IP address and subnet.
Set gateway4 to your actual gateway address.
Update nameservers with your DNS server(s).
Save the changes (press Ctrl + X, then confirm with Y, and press Enter).
Apply the static IP configuration:
bash
sudo netplan apply
This will apply the static IP settings to your network interface.
These instructions should help you configure network settings on Proxmox either with DHCP or a static IP address.


Explanation
For DHCP Configuration:
Identify Your Network Interface:
In Proxmox, the default network interface is often named ens18. You can check which network interfaces are available by running the following command:
bash
ip a


Look for the interface that corresponds to your network connection; it's usually named ens18 or something similar.
Open the Network Configuration File:
You'll need to edit the network configuration file using a text editor. The command to open the file with the nano text editor is as follows:
bash
sudo nano /etc/netplan/01-netcfg.yml


Edit the Configuration File:
Inside the opened file, you'll see a YAML configuration. Modify it as follows:
yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: true


The network section contains the network configuration.
Under ethernets, specify your network interface (e.g., ens18).
Set dhcp4 to true to enable DHCP, which will automatically obtain network settings from your DHCP server.
Save the Changes:
To save your changes in the nano text editor, press Ctrl + X, then confirm with Y, and press Enter.
Apply the Configuration:
To apply the DHCP configuration to your network interface, run the following command:
bash
sudo netplan apply


This will activate the DHCP settings for your network interface, and it will attempt to obtain an IP address, subnet mask, gateway, and DNS settings from your DHCP server.
For Static IP Configuration:
Identify Your Network Interface:
As mentioned earlier, the default network interface in Proxmox is often ens18. Confirm this by running:
bash
ip a


Open the Network Configuration File:
Use the following command to open the network configuration file in a text editor:
bash
sudo nano /etc/netplan/01-netcfg.yml


Edit the Configuration File:
Inside the file, adjust the configuration to set up a static IP address:
yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 172.16.16.16/16   # Set to your desired static IP and subnet
      gateway4: 172.16.0.1   # Replace with your actual gateway address
      nameservers:
        addresses:
          - 172.16.0.1       # Replace with your DNS server(s)
          - 8.8.8.8           # Replace with your DNS server(s)


The renderer: networkd line specifies the network rendering method.
Under ethernets, specify your network interface (e.g., ens18).
Set dhcp4 to no to disable DHCP, indicating you're configuring a static IP.
In addresses, set the desired static IP and subnet.
gateway4 should be your actual gateway address.
Under nameservers, specify your DNS server(s).
Save the Changes:
To save your changes in nano, press Ctrl + X, confirm with Y, and press Enter.
Apply the Configuration:
Finally, apply the static IP configuration by running:
bash
sudo netplan apply



