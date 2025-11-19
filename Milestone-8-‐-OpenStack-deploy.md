# Setup
* Install Ubuntu onto super using rufus
* Setup networking
* Ensure everything is properly setup before continuing
<img width="812" height="510" alt="image" src="https://github.com/user-attachments/assets/2a74e92f-f8fb-469b-8ccb-4ee6b7e348b3" />

# XRDP setup
## Step 1: Install Desktop Environment
```
sudo apt update
```

### Install Xfce desktop environment:
```
sudo apt install xfce4 xfce4-goodies -y
```

## Step 2: Install xrdp

### Install xrdp package:
```
sudo apt install xrdp -y
```

### Check xrdp status:
```
sudo systemctl status xrdp
```
**Should show active (running)**

**If not running, start it manually:** `sudo systemctl start xrdp`

## Step 3: Configure xrdp Session

### Create .xsession file for your user:
```
echo "xfce4-session" | tee ~/.xsession
```

This tells xrdp to use Xfce as the desktop environment


### Restart xrdp service:
```
sudo systemctl restart xrdp
```

## Step 4: Configure Firewall

### Find your local machine's public IP:
`curl ifconfig.me`

Allow RDP connections from your IP:
`sudo ufw allow from **YOUR_LOCAL_IP**/32 to any port 3389`

Replace **YOUR_LOCAL_IP** with the IP from step 1


### Verify firewall status:
```
sudo ufw status
```

## Step 5: Connect from Your Client
* Open "Remote Desktop Connection"
* Enter server's public IP address
* Enter your Ubuntu username
* Click "Connect"
* Enter password on login
<img width="373" height="454" alt="image" src="https://github.com/user-attachments/assets/38dc4234-0bc6-4aff-85c1-5a9fb0367ee2" />

## Firefox setup
* Ran into an issue with Ubuntu 22.04 and firefox so I had downgrade the firefox version  
Following this link, I was able to get it up and working: https://ubuntuhandbook.org/index.php/2022/04/install-firefox-deb-ubuntu-22-04/

# Accessing OpenStack
* Browse to `http://10.20.20.1/`  
**Username:** Admin  
**Password:**
To find your default password you will have to run `sudo snap get microstack config.credentials.keystone-password`

Once logged in you will now be presented with your dashboard.

## Launching a test VM
``
microstack launch cirros --name test
``

After that's completed it will prompt you with a message on how to SSH into the new VM. If it asks for a password, the default password is **gocubsgo**

Once you SSH you can use regular linux commands. You can also view the instance from the web UI. Click on the “Instances” tab on the left.
# Deliverables 
## Deliverable 1
<img width="846" height="583" alt="image" src="https://github.com/user-attachments/assets/9ae79143-66c0-4c6f-85fe-4e44fae19f9e" />

## Deliverable 2
<img width="935" height="751" alt="image" src="https://github.com/user-attachments/assets/255c7958-600c-40ee-a3c0-de0cc750c509" />

# Add-on Submissions
## Deliverable 3
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/86094963-5778-47f1-b599-dd438f2049a7" />

## Deliverable 4
<img width="958" height="603" alt="image" src="https://github.com/user-attachments/assets/c5a2b6be-1471-4734-896b-c748fce2ad15" />
<img width="962" height="805" alt="image" src="https://github.com/user-attachments/assets/9a5be761-6334-4d35-8ce6-e388b5a3c6b0" />
<img width="958" height="601" alt="image" src="https://github.com/user-attachments/assets/47403703-25aa-4432-bf24-04be9f84adaa" />
<img width="962" height="600" alt="image" src="https://github.com/user-attachments/assets/413021ea-22cc-4ab8-b502-7c00fa5d47a0" />
<img width="946" height="590" alt="image" src="https://github.com/user-attachments/assets/cf3f63a3-5296-49cc-9a9f-cfb38dfc4964" />

## Deliverable 5
<img width="800" height="540" alt="image" src="https://github.com/user-attachments/assets/75496175-4cdd-4cbd-a79a-25d16b75d0b2" />

# Deliverable 6
<img width="986" height="662" alt="image" src="https://github.com/user-attachments/assets/9054961e-ee3a-4e95-aec6-5f9b244aef01" />

# Deliverable 7
<img width="581" height="752" alt="image" src="https://github.com/user-attachments/assets/e1c83954-ffce-4676-8306-928777cc7a9e" />
