# Deliverable 1
```
Get-VM | Select-Object Name, @{N="IPAddress"; E={(Get-VMNetworkAdapter -VMName $_.Name).IPAddresses}}, State
```
<img width="959" height="170" alt="image" src="https://github.com/user-attachments/assets/753a7c1d-2a44-4fc0-a57f-9ed389f67022" />

# Deliverable 2
```
Get-VM -Name "Ubuntu-test" | Select-Object Name, State, MemoryAssigned, ProcessorCount, Uptime, Generation, NetworkAdapters
```
* You can change the name of the VM to any of your VMs
<img width="969" height="164" alt="image" src="https://github.com/user-attachments/assets/fa108436-8a30-45d1-9c72-a972248e609b" />

