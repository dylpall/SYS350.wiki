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
<img width="1380" height="787" alt="image" src="https://github.com/user-attachments/assets/1407964b-ca33-45e2-9a80-9d58e9f6dd8b" />
