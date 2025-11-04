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
