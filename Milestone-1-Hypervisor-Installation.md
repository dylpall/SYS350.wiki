
[SYS350 - Milestone 1 Hypervisor Setup.pdf](https://github.com/user-attachments/files/22199104/SYS350.-.Milestone.1.Hypervisor.Setup.pdf)

## Hypervisor Setup

### Installing ESXi and Setting up Networking
1. **First** use Rufus to put the ESXi 8 iso on a usb and plug it into your super
2. **Browse** to your assigned IP for your super then sign in with creds that were emailed to you
3. **From there,** I used the server’s iKVM function to launch the installation and boot from the USB.
4. **When prompted,** I chose the smaller drive for the installation to avoid overwriting the server’s main OS drive.
5. **I proceeded** with the default settings, obtained a DHCP-assigned IP address of 192.168.3.219, and configured the server using that IP along with the DNS servers 192.168.4.4 and 192.168.4.5.

(This was taken after the lab was completed, I did not take a screenshot in the midst of making this.)  
<img width="931" height="367" alt="{FCF33641-23E3-45D7-8091-203BF3377E3A}" src="https://github.com/user-attachments/assets/d34acd8f-9641-499a-8dc8-7322b1efc04e"/>  

### Uploading ISO + Adding Datastores
On the left of your screen you will see the Navigation. Click `Storage` and then `Datastores`. Below is an image for reference.  
<img width="259" height="166" alt="image" src="https://github.com/user-attachments/assets/1bb5a749-40b1-4bfa-8857-e99001bf0585" />

In `Datastores`, you will rename/create a datastore to datastore1-super(X).  

Once created, click on it, then click `Browse`, and create an empty directory named isos. Then on the workstation, navigate to X:\ISOs\F25\SYS350, we are going to pull the `pfsense` and `xubuntu` files and upload them to the datashare.

### Dealing with VSwitches/Portgroups/Internal Networks
This portion is a lot shorter than the others, only relying on us creating a new Virtual Internal Switch, and Port Group. Going back to left of the screen, you will click **Networking** and only focus on the first two tabs: Port Groups and Virtual Switches.  
<img width="726" height="189" alt="image" src="https://github.com/user-attachments/assets/b54e107f-3d80-42d4-9cd3-46cda967c36d" />

First and foremost, we will deal with Virtual Switches. Click that tab, and you will be presented with an option to add a new standard virtual switch. All that needs to be done is make sure you name it 350-Internal and stick with most default options.  

After that, you can add the port group by doing the Port Group tab, naming it 350-Internal, while setting the Virtual Switch option to the 350-Internal Switch you created previously.

### Creating pfSense VM/Initial Configuration
- Once again, we will need to use the Navigator, and select the **Virtual Machines** tab, and **click Create/Register VM**. Since we are working with the pfSense iso for this one, we will create this VM with the following settings:

  - When selecting compatibility, choose ESXi 8.0
  - When selecting the version, choose other linux (64-bit)
  - When selecting storage, put this on datastore2
  - Put at least 2 GB of RAM
  - Under Hard disk 1, maximize the options and select Thin Provision
  - Add a second network adapter, putting the first on VM Network and the second on 350-Internal
  - CDROM should use the ISO file and point to the pfSense ISO.
  - If done correctly, it should look like this:
<img width="582" height="318" alt="image" src="https://github.com/user-attachments/assets/2721da8c-092d-4bbe-b6f4-0bd3c82212c4" />

Afterwards, the pfSense installation process will begin. **Before you reboot**, change the CD Drive to Host Device rather than the ISO you used to create it. Take a snapshot and call it Base in case anything bad happens.

Once this has been completed, the firewall needs to be configured. The firewall should look like this:
em0 should have a basic Foster DHCP address that was created much earlier. If your interfaces aren't assigned already, make sure WAN is em0 and LAN is em1.
For WAN/em0, set a static IP (Using 192.168.3.X, where X is your assigned number in the class) with a /24 Subnet. Set the gateway to 192.168.3.250 when prompted.
For LAN/em1, set the static IP to 10.0.17.2 with a /24 Subnet, but make sure you select no for DHCP at this point in time. The rest of the configuration will begin after we start configuring mgmt1.

### Configuring Management (mgmt1)
- The same setup as the pfSense VM, we will access it the same way through the Navigator. The setup for this box are:
  - Set the CPU count to 2 (Default is 1)
  - 30 GiB with Thin Disk Provision (Default is Thick Provision)
  - 5 GiB of RAM
  - Set it to VMNetwork when installing
  - Of the choices, select Minimal Installation
  - When making accounts, which I only did for champuser the first time around... make them generic accounts, nothing fancy.
  - It should look like this (in ESXi):
<img width="580" height="305" alt="image" src="https://github.com/user-attachments/assets/198381d8-b641-4df1-b1ab-c05a6462d23b" />
<img width="580" height="305" alt="image" src="https://github.com/user-attachments/assets/73586c69-8a6b-466e-b71b-6751388ce88f" />  

- Afterwards, we will power the box off, but this time remove the CDROM, and then snapshot as Base. I put the system on 350-Internal after installation, but I also set the following:
  - Address will be set as 10.0.17.100 with a /24 Subnet
  - Default Gateway of 10.0.17.2
  - DNS set as 1.1.1.1

### Finishing up pfSense
- Navigate to your pfSense box IP (10.0.17.2) and log in using base pfSense credentials.
- Once in, go through the Setup Wizard and make the following changes as you go through:
  - Hostname will change to pf(X) (X is the Super number).
  - Domain: (yourname.local)
  - Primary DNS Server: 1.1.1.1
  - Uncheck the box that restricts RFC1918 Private Networks
  - Make sure the admin password you set/create is copied down somewhere and secure
  - Afterwards, make sure your IP has changed from DHCP (on your mgmt1 VM), and that you can ping google.com.
<img width="457" height="102" alt="image" src="https://github.com/user-attachments/assets/353fca07-2ed2-46d5-b7b2-8b7475dfde61" />