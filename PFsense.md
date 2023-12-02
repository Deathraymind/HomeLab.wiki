This is the configuration I have for my PFsense router on my network! This manages everything, proxy vpn dns dhcp and much more.

# Building a pfSense Router/Firewall on ESXi
Introduction
In this documentation, we will create a separate network for PXE booting using pfSense on an ESXi hypervisor. This modular setup allows us to control when the network is active and prevents unintended desktop PXE booting. This is the main router in our network and we need to do alot of configuration. 

Step 2: Download pfSense
Download the pfSense image from[ https://www.pfsense.org/download/](https://www.pfsense.org/download/).
Click the prominent "Download" button, which will redirect you to the download page.

Look for the "amd.iso.gz" file, click on it, and extract the ISO file from the .gz archive.
Step 3: Upload pfSense ISO to ESXi
Open a web browser and access your ESXi hypervisor.
Navigate to Datastore > Datastore Browser > Upload.
Locate the pfSense ISO you extracted and double-click it to upload. Wait for the upload to complete.
Step 4: Create pfSense Virtual Machine (VM)
In the ESXi web interface, go to Create / Register VM.
Click Next and name the VM "pfSense."
For the guest OS family, select Other, and for the guest OS version, choose FreeBSD (64-bit). Click Next.
Leave storage settings as default and click Next.
Customize the VM settings as follows:
CPU Cores: 4
RAM: 8GB
Hard Disk Storage: 45GB
Scroll down to the network adapter section. Ensure the first adapter is set to "port0."
Click Add Network Adapter at the top, and you should see two network adapters. The top one should be set to "port0," and the second adapter should be set to "port1."
Scroll down to CD/DVD Drive 1, select the dropdown, choose Datastore ISO file, and select your newly uploaded pfSense ISO.
Click Next and power on the VM.
Step 5: Configure pfSense
Start the pfSense VM and select "Multi-user mode" to let pfSense boot (this may take some time).
Accept the terms and conditions.
Choose "Install pfSense."
Continue with the default keymap.
Select "Auto ZFS" for installation.
Choose "Install."
For storage configuration (assuming you want to use the entire disk):
Tab to the VMware virtual disk.
Press the spacebar to select it.
Confirm with "OK."
Select "Yes" to destroy the disk and proceed with installation.
After its dont loading select yes to shell
Type exit and reboot
Step 7: Post-Installation Configuration
After the pfSense installation, the machine will reboot. When prompted, you may be asked if VLANs should be set up. Type "n" and press "Enter" for no.
Next, you'll be asked to select the WAN port. Choose "vmx0," which corresponds to Port 0 on your ESXi server. This port connects to the internet from outside your network.
Then, select the LAN interface, which will be "vmx1." This is the port connected to the PXE switch in your topology.
You'll be prompted to proceed; type "yes" and press "Enter."
Step 8: Configuring IP Addresses
The default LAN IP and DHCP range is 192.168.1.1, which may conflict with your main router. To change this, type "2" to set the LAN interface's IP address.
The WAN interface should already be configured with an IP address obtained via DHCP from your main network's router.
When asked for the LAN IPv4 address, enter "192.168.4.1" (or any unused address in your network). This address will also be used to access pfSense's web interface.
Choose "24" as the subnet mask, which is common and easy to work with.
When asked to set the upstream gateway address, press "Enter" for none.
Don't enter an IPv6 address.
Step 9: Enabling DHCP Server on LAN
You'll reach a crucial step where it asks, "Do you want to enable the DHCP server on LAN?" Select "yes" since a PXE server requires DHCP.
For the start address range of the DHCP server, enter "192.168.4.4."
For the end address range, enter "192.168.4.254."
Choose to keep HTTPS by selecting "no."
By following these steps, you have configured pfSense for your PXE server on a separate subnet. Remember that you can only access the pfSense web interface when connected to the PXE switch, as it operates on a different subnet.