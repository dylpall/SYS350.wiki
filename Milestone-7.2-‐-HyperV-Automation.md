# Deliverable 1
```
Get-VM | Select-Object Name, @{N="IPAddress"; E={(Get-VMNetworkAdapter -VMName $_.Name).IPAddresses}}, State
```
<img width="959" height="170" alt="image" src="https://github.com/user-attachments/assets/753a7c1d-2a44-4fc0-a57f-9ed389f67022" />

# Deliverable 2
```
Get-VM -Name "Ubuntu-test" | Select-Object Name, State, MemoryAssigned, ProcessorCount, Uptime, Generation, NetworkAdapters
```
* You can change the name of the VM
<img width="969" height="164" alt="image" src="https://github.com/user-attachments/assets/fa108436-8a30-45d1-9c72-a972248e609b" />

# Deliverables 3-8
[Code](https://github.com/dylpall/SYS350/blob/main/Automated-HyperV.ps1)

[Demo](https://drive.google.com/file/d/1fJhW90wAngB8giQbiKIWNG5lljl_Mp7D/view?usp=sharing)

<img width="413" height="157" alt="image" src="https://github.com/user-attachments/assets/9204fa96-90e2-46f7-965e-0fa7df2ca564"/><br></br>
<img width="390" height="173" alt="image" src="https://github.com/user-attachments/assets/c915b356-60d2-4f76-93a3-fad80a1b9186"/>
