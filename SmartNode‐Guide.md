
# FewBit SmartNode Setup Guide

This is a complete step-by-step guide to install and run a FewBit SmartNode using `protx quick_setup`.

# 1.Deploy a VPS with Ubuntu 22.04, 2 vCPU, 1 GB RAM, 50+ GB SSD, public static IP and root SSH access. Enable swap (recommended for 3GB RAM):

sudo dd if=/dev/zero of=/swapfile bs=1024 count=3M  
sudo mkswap /swapfile  
sudo chmod 0600 /swapfile  
sudo swapon /swapfile  
echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab  
free -h  

# 2.Secure VPS with Fail2Ban:

sudo apt install fail2ban -y  
sudo nano /etc/fail2ban/jail.local  

Paste this configuration:

[sshd]  
enabled = true  
port = 22  
filter = sshd  
logpath = /var/log/auth.log  
maxretry = 3  

# 3.Set up firewall with UFW:

sudo ufw default deny incoming  
sudo ufw default allow outgoing  
sudo ufw allow ssh  
sudo ufw allow 1155/tcp   
sudo ufw enable  

# 4.Download the FewBit Daemon:

cd  
wget -c https://github.com/fewbit-network/Core-Wallet/releases/download/TheForge/FewBit.Ubuntu22.v5.5-TheForge.tar.gz  
tar -xvf FewBit.Ubuntu22.v5.5-TheForge.tar.gz  
rm -r FewBit.Ubuntu22.v5.5-TheForge.tar.gz  

# 5.Download the bootstrap:

mkdir .fewbitcore && cd .fewbitcore  
wget -c https://github.com/fewbit-network/Core-Wallet/releases/download/TheForge/FewBit_Bootstrap.tar.gz  
tar -xvf FewBit_Bootstrap.tar.gz  
rm -r FewBit_Bootstrap.tar.gz  

# 6.Start the daemon:

cd ~/FewBit.Ubuntu22.v5.5-TheForge/ && ./fewbitd --daemon  

Wait for full sync (use `./fewbit-cli getblockchaininfo` to check)  

# 7. Prepare The Collateral Amount:  
- Open your desktop wallet  
- Send exactly 100000 FBIT to a new address  
- Wait for at least 1 confirmation  

Get transaction data:

Open debug console and run:  
smartnode outputs  

This returns the `txid` and `index` required for the collateral.  

Run the Quick Setup:

On your desktop wallet debug console, run:  

protx quick_setup "TXID" "INDEX" "YOUR.VPS.IP.V4:1155" "ADDRESS_FEE"  
"ADDRESS_FEE" is an address in your wallet with balance > 0.1FBIT
Example:  
protx quick_setup "f212f7c9b4e08b44940de6b2c00ced16c4256d6d6f65d9ef23d26b3bdf961c70" "1" "XX.XX.XXX.XXX:1155" "FDcJdw3aJFrfEaaN5V6G8ZVUDhX5r2u3Pq"  

# 8.Copy the generated configuration block and paste it into the `fewbit.conf` file on your VPS (usually `~/.fewbitcore/`).  

On your VPS:  

./fewbit-cli stop  
nano ~/.fewbitcore/fewbit.conf  
Paste the config block  
Ctrl+x, y, Enter 

# 9.Run The SmartNode

./fewbitd  

# 10.Verify your FewBit SmartNode:

./fewbit-cli smartnode status  

Need support? Join our [Discord](https://discord.gg/aHZs9fndQc) for help and configuration checks.
