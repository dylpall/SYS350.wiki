## Setting up DHCP
* I created a DHCP server on my DC01, click `Add Roles and Features`. Then click next and next then select `DHCP Server` as shown below.
<img width="779" height="556" alt="image" src="https://github.com/user-attachments/assets/7e14114c-b456-43e3-b132-6b6ebc5ba5a5" />

* You will get a flag in the top right to finish the installation, go through and don't change anything keep it as is
* Right click under DHCP and select `DHCP Manager`
<img width="804" height="419" alt="image" src="https://github.com/user-attachments/assets/dccdcf57-d70f-4336-904f-b6147b9a6825" />

* Right click on IPv4 and select `new scope` this will take you through the wizard to setup your DHCP score
<img width="724" height="429" alt="image" src="https://github.com/user-attachments/assets/bb6366f1-382f-4300-9af6-ce40ee22e258" />
<img width="521" height="424" alt="image" src="https://github.com/user-attachments/assets/0231fc82-e34b-44e1-9fb0-5f5d2ae661ff" />

* Skip `Exclusions and Delay`
* Leave lease duration as is (8 days)
* Yes, configure DHCP options now
<img width="512" height="426" alt="image" src="https://github.com/user-attachments/assets/4871167a-c015-4915-a6cb-a912406ae6a7" /> 
<img width="918" height="271" alt="image" src="https://github.com/user-attachments/assets/df430d7f-c349-4f2b-9791-d3c13faf2954" />

**BAM all configured**

# Step 2: Creating Template
* I created a new xubuntu VM
<img width="1557" height="40" alt="image" src="https://github.com/user-attachments/assets/0da8746a-6f92-44b6-a947-2a63f51bb199" />

* Setup basic config, new user, `apt update`, install perl, then power off, removed CD-ROM, took snapshot named base.
* Converted it to a template in vCenter interface by right-clicking on the VM and moving my cursor to the `Clone` and clicking `Clone to Template`

* Add the xubuntu-specifications
<img width="1052" height="513" alt="image" src="https://github.com/user-attachments/assets/e1dd8732-f00f-43f0-b783-d59f8530cd55" />
(Set the domain, dns, time zone, computer name)

* Create a new VM from the template by right-clicking the template, then clicking `New VM from this template`
* Give it a name, put it in datastore, make sure you select `Xubuntu-specifications` that you created earlier **AND** also customize the operating system
<img width="512" height="549" alt="image" src="https://github.com/user-attachments/assets/4369b579-55ff-43c3-9c0e-1cce3ef7256e" />

## Creating rocky template
* Make a new VM
  * Thin disk
  * 2 CPU
  * 350-Internal
  * 4 GB memory
* Once powered on, go through setup
  * Make deployer accoutn
  * Setup basic passwords
  * `sudo yum upgrade -y`
  * Make sure perl is install `sudo yum install perl`
* Shutdown, install VM-tools, then remove CDROM and be sure to take a **snapshot**
* Afterwards clone to template like earlier
<img width="172" height="35" alt="image" src="https://github.com/user-attachments/assets/622bf0e3-af5e-4f7a-b5a9-eadd977647db" /> 
<img width="202" height="31" alt="image" src="https://github.com/user-attachments/assets/8c454a71-fb05-4fb1-8c99-f04097d604ca" />

* Then, create a Rocky8-Specification
<img width="1057" height="519" alt="image" src="https://github.com/user-attachments/assets/e0b59e75-827d-4a71-8410-ffdae3c8c06b" />
Set dns, domain, time zone, computer name

* Create new VM from the template and make sure you include the new specifications
  * Power on and set up networking


***

### Deliverable 1
<img width="733" height="238" alt="image" src="https://github.com/user-attachments/assets/337f5159-136c-424c-8333-38d00aba086a" />

### Deliverable 2
<img width="263" height="454" alt="image" src="https://github.com/user-attachments/assets/46fd5c8c-513c-493e-8d28-451fc74e6c4c" />

### Deliverable 3
<img width="698" height="468" alt="image" src="https://github.com/user-attachments/assets/d99d9009-26ce-4dc5-ac4b-10d88da0a8fd" />


### Deliverable 4
<img width="604" height="594" alt="image" src="https://github.com/user-attachments/assets/f0cb6758-f5b9-4273-96a2-386614aae299" />
<img width="1014" height="506" alt="image" src="https://github.com/user-attachments/assets/24f1f6a5-50f2-46c3-9d6a-92a2d0437cb4" />
