# Setup
**We will be wiping our ESXI host and turning it into a Windows Server**
* Copy Windows server onto a drive
  * Boot new windows server
  * Wipe any extra partitions
  * Setup IP and networking



* Download Hyper-V thru -> Rules & Features -> Hyper-V -> Accept all features
* Once installed, right click your server in HyperV section -> HyperV Manager
<img width="448" height="303" alt="image" src="https://github.com/user-attachments/assets/488a4b5b-ecfb-4c93-ae81-6259a775ed69" />  

* On the right side, click `Virtual Switch Manager`
* Create 2 new switches, one for **WAN** and **LAN**
  * For your WAN switch, set it as the cable connected to your Super (commonly #2)
  * For LAN, set to Internal Only

## Installing Windows Admin Center (WAC)
Download MSI from Microsoft, https://microsoft.com/en-us/evalcenter/download-windows-admin-center
* Run MSI and set port to 6516, keep everything else default
<img width="1265" height="224" alt="image" src="https://github.com/user-attachments/assets/1dce26ba-c6be-4434-b4c5-31b2de7d9838" />

* Install `Virtual machines and switches` (it may already be installed but just check)

## Creating VMs
* Download pfsense and Win11 from CyberShare, then upload to google drive to make it easier.

- Right side of Hyper-V Manager -> Click `New` -> `Virtual Machine`
  - Set hostname to fw-super#
  - I used generation 2 as I ran into a log of problems with gen 1
  - Memory can be default
  - Set network to your WAN (you will be adding a new network adapter later)
  - New hard disk
  - ISO -> Navigate to where you downloaded the pfsense ISO
  - Finish  

After creating, right click and click `Settings` -> Turn off secure boot, add Virtual adapter and add LAN **AND** 2 VCPU
<img width="723" height="689" alt="image" src="https://github.com/user-attachments/assets/fa00ebca-bc44-4bd9-b9ad-91d1eabcc0a5" />

- Win11
  - Set hostname to Win11
  - Gen 2
  - Memory 4096
  - Set network to your LAN
  - New hard disk
  - Win11 ISO
<img width="715" height="682" alt="image" src="https://github.com/user-attachments/assets/8ed5660a-e2b7-468a-8286-b92aa475097f" />

* Power on pfsense
  * Setup WAN and LAN interfaces
<img width="1030" height="786" alt="image" src="https://github.com/user-attachments/assets/baf75945-a1ca-4354-a879-85c7affd2fc4" />


* Power on Win11 (this might take awhile)
  * Open CMD
  * `ipconfig` (you SHOULD get an ip from DHCP)
* Navigate to your pfsense firewall with Microsoft Edge
  * Set hostname (fw-super#)
  * Primary DNS 192.268.4.4
  * Secondary DNS 192.168.4.5
  * Uncheck Block Bogon networks

**Create DHCP Server**  
Set range to 10.0.5.11 - 10.0.5.100  
Set DNS server to firewall (10.0.5.2)  


# Deliverables

## Deliverable 1
<img width="775" height="527" alt="image" src="https://github.com/user-attachments/assets/2414e157-639b-40fe-8585-ad3b1cf5e3be" />


## Deliverable 2
<img width="427" height="703" alt="image" src="https://github.com/user-attachments/assets/22195796-575b-43c2-920f-51824f623655" />


## Deliverable 3
<img width="657" height="617" alt="image" src="https://github.com/user-attachments/assets/1788720e-0c19-4d1d-8ad0-6a43082fd884" />
