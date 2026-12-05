
# Week 5: Permissions and Root
 
## The problem
A single IP was causing a file "/checkout" within a cash register to be hammered, but the
only person capable of fixing it did not work for the company I worked for. I figured out
what access she truly needs without giving her root

 
## The command and its output
```
sudo mkdir -p /opt/bluefin-checkout
sudo tee /opt/bluefin-checkout/deploy.sh > /dev/null << 'EOF'
#!/bin/bash
echo "Deploying checkout fix..."
EOF
sudo chown root:root /opt/bluefin-checkout
sudo chmod 700 /opt/bluefin-checkout
sudo chown root:root /opt/bluefin-checkout/deploy.sh
sudo chmod 700 /opt/bluefin-checkout/deploy.sh
ls -ld /opt/bluefin-checkout
ls -l /opt/bluefin-checkout/deploy.sh

sudo groupadd bluefin-deploy
sudo useradd -m priya
sudo passwd priya
sudo usermod -aG bluefin-deploy priya
sudo chgrp -R bluefin-deploy /opt/bluefin-checkout
sudo chmod -R 770 /opt/bluefin-checkout
ls -ld /opt/bluefin-checkout
ls -l /opt/bluefin-checkout/deploy.sh
id priya

su - priya
whoami
id
cd /opt/bluefin-checkout
ls -l
./deploy.sh
sudo -l
exit


{ echo "=== Priya's account ==="; id priya; echo; echo "=== bluefin-deploy group members ==="; getent group bluefin-deploy; echo; echo "=== Directory and file permissions ==="; ls -ld /opt/bluefin-checkout; ls -l /opt/bluefin-checkout/deploy.sh; } | tee ticket105_summary.txt
cat ticket105_summary.txt
```
Output 1: drwx------ 2 root root 23 Dec  5 10:25 /opt/bluefin-checkout
ls: cannot access '/opt/bluefin-checkout/deploy.sh': Permission denied

Output 2: New password: ___
Retype new password: ____
passwd: password updated successfully
drwxrwx--- 2 root bluefin-deploy 23 Dec  5 10:25 /opt/bluefin-checkout
ls: cannot access '/opt/bluefin-checkout/deploy.sh': Permission denied
uid=5001(priya) gid=5001(priya) groups=5001(priya),5003(bluefin-deploy)
 
Output 3: Priya's password

## How it works
The first block creates a directory called bluefin-checkout, this makes it so that only
/opt/bluefin-checkout and deploy.sh have chmod 700 permissions. The second block creates a 
group and a user for priya, this helps give priya read/write/execute but only within the
given directory. The third simply verifies what priya can and can't do. The fourth block are
the commands used to save my work
