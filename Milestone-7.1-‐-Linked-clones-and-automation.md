# Setup
* Download Ubuntu ISO from X drive
* Create new Ubuntu VM
  * 2 CPU
  * 2 GB Mem
  * Disable secure boot

**Create Snapshot of base**  
<img width="261" height="278" alt="image" src="https://github.com/user-attachments/assets/8715935e-cabe-4511-902f-55c3df1d8b5e" />

## Child Disk
* In Hyper V manager -> `New` -> `Hard disk`
  * VHDX
  * Differencing (as we are making a child disk)
<img width="714" height="308" alt="image" src="https://github.com/user-attachments/assets/9a26c006-e971-4d2c-a68a-641fa10a9050" />
* Now create sonofubuntu VM
  * 2 CPU
  * 4 GB Mem
  * Disable secure boot
  * Use new VHDX disk `sonofubuntu`
  * Start VM

# Deliverables

### Deliverable 1
Found under C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks  
<img width="353" height="506" alt="image" src="https://github.com/user-attachments/assets/1edfea39-fbf0-4af6-853e-f7952db2be42" />

### Deliverable 2
<img width="1016" height="867" alt="image" src="https://github.com/user-attachments/assets/ee876636-042a-4bd5-9827-d3c8152d0792" />

### Deliverable 3
<img width="716" height="311" alt="image" src="https://github.com/user-attachments/assets/ed610646-3e6e-40dc-b548-fe23cb351155" />

### Deliverable 4
<img width="659" height="468" alt="image" src="https://github.com/user-attachments/assets/11b03e2c-0801-4f03-a435-681872acddcd" />

### Deliverable 5
<img width="675" height="399" alt="image" src="https://github.com/user-attachments/assets/f65f1171-15cc-412a-b248-043aa54cbcb8" />

### Deliverable 6
Put `sonofubuntu` on no network  
<img width="626" height="214" alt="image" src="https://github.com/user-attachments/assets/78c1a2f8-577d-43b3-b7a1-e7d5815e772c" />
<img width="718" height="374" alt="image" src="https://github.com/user-attachments/assets/09016e88-e584-4889-8b3a-6f8ec303d753" />  
Now it is on the LAN-INTERNAL network

### Deliverable 7
<img width="1224" height="174" alt="image" src="https://github.com/user-attachments/assets/dd736720-0292-48d7-960e-51e2cef158a2" />
<img width="716" height="692" alt="image" src="https://github.com/user-attachments/assets/4aea2ba7-c576-4b82-9436-1e6a7ba6d382" />

[Code](https://github.com/dylpall/SYS350/blob/main/linked-clone-VM.ps1)
## Reflection
Pyvmomi was a lot more dragging than HyperV, the commands seemed more complex and too construct. vCenter was super light and simple as the GUI was easy to navigate and resourceful. Another note is Powershell support is easier to come by as more tools and guides are at your disposal.