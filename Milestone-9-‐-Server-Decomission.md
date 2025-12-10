**At the end of the semester we must deconstruct our server to how it started orignally.**

# Setup
## Deleting Drive Partitions

1. Either grab an already created flash drive with Gparted installed OR create a new one
2. To create a new Gparted drive, use Rufus to create a new bootable drive with the [Gparted ISO](https://downloads.sourceforge.net/gparted/gparted-live-1.6.0-10-amd64.iso). Leave the RUFUS default options, FAT32 file system (ISO also on X drive!)
3. Plug the new drive into your super, access the IPMI interface of your Super, enter the remote access iKVM and hit f11 to enter the boot menu when prompted.
4. Select the GParted Live (Default Settings) option

<img width="822" height="627" alt="image" src="https://github.com/user-attachments/assets/741dc0e8-7eca-4c87-9242-f8f24d9aa4bf" />

5. [Enter] for default, Don't touch keymap
<img width="629" height="395" alt="image" src="https://github.com/user-attachments/assets/577f1415-89c8-4e1f-abc3-6dc4e16ff843" />

6. Accept default
<img width="1161" height="636" alt="image" src="https://github.com/user-attachments/assets/2145bf62-fbcf-4ac3-977e-c5fb258aa62f" />

7. Upon booting, Gparted should open up to a partition viewer that will likely show you /dev/sda by default. In the following screenshot, this Supermicro server has 2 drives, multiple partitions set up for ESXI, additional datastores, etc. Note: Your view may vary, some Supermicro servers may have a singular drive or not have as many additional partitions. Regardless, just make sure you delete all of the partitions on /dev/sda, select all partitions that do not show as unallocated and either click the red X at the top left OR left click>delete.

<img width="792" height="542" alt="image" src="https://github.com/user-attachments/assets/53cf5fe6-559b-4376-bcb4-e4af1ab2f571" />
<img width="803" height="547" alt="image" src="https://github.com/user-attachments/assets/7fadb6d6-f477-4084-84a4-9e15fb01958e" />

Once you have deleted the partitions, restart your super and unplug the USB.