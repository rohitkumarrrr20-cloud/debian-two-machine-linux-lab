# debian-two-machine-linux-lab
Two Debian VMs in VirtualBox connected by a NAT Network, with SSH remote login and SCP file transfer.
# Debian Two-Machine Linux Lab

A hands-on lab that builds two Debian virtual machines in Oracle VirtualBox, connects them through a shared NAT Network, and practises remote login with SSH and file transfer with SCP.

## Lab Setup

| Virtual machine | Role | IPv4 address (example) |
|---|---|---|
| `shopserver` | Main machine / SSH server | 10.0.2.4 |
| `staff-pc` | Second machine / SSH client | 10.0.2.15 |

Both machines use the same DHCP-enabled NAT Network (`shopnet`, prefix `10.0.2.0/24`). Your IP addresses may differ.

## Requirements

- Oracle VirtualBox
- Debian installation ISO
- Enough RAM and disk space for two VMs
- Internet access for package installation

## Steps

### 1. Install the first VM
Create a VM named `shopserver`, attach the Debian ISO, and complete the installation with a normal user account.

### 2. Update Debian and set up sudo
```bash
sudo apt update
sudo apt upgrade -y
```
If `sudo` is not installed:
```bash
su -
apt update
apt install sudo -y
usermod -aG sudo <your_username>
```
Log out and log back in.

### 3. Clone the VM
Shut down with `sudo poweroff`, then clone `shopserver` as `staff-pc`. Choose **Full Clone** and **generate new MAC addresses for all network adapters**.

### 4. Configure the network
Create a NAT Network with DHCP enabled. On both VMs, set **Settings → Network → Adapter 1** to **NAT Network** (not plain NAT) and select the same network.

### 5. Check IP addresses and connectivity
```bash
ip -4 addr
ping -c 4 <other-machine-IP>
```
Test in both directions.

### 6. Install SSH on shopserver
```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

### 7. Connect from staff-pc
```bash
ssh <username>@<shopserver-IP>
```
Type `exit` to close the session.

### 8. Transfer a file with SCP
Run on `staff-pc`:
```bash
echo "Hello from staff-pc" > test.txt
scp test.txt <username>@<shopserver-IP>:~/
```

## Verification Checklist

- [ ] Both VMs boot and have different IPv4 addresses
- [ ] Normal user can run `sudo`
- [ ] Ping works in both directions
- [ ] SSH service is active on `shopserver`
- [ ] SSH login from `staff-pc` works
- [ ] SCP file transfer works

## Troubleshooting

| Problem | What to check |
|---|---|
| `sudo: command not found` | Install `sudo` as root and add your user to the `sudo` group |
| `usermod: user does not exist` | Check the exact username with `ls /home` |
| `169.254.x.x` address | Check the NAT Network and DHCP, then run `sudo dhclient -r enp0s3` and `sudo dhclient -v enp0s3` |
| Both VMs have the same IP | Check that the clone has a new MAC address and DHCP is enabled |
| SSH connection refused | Check that `openssh-server` is installed and running |
| SSH times out | Check IP addresses, the NAT Network, and ping |
| SCP permission denied | Check the username, destination folder, and write permission |

## Skills Practised

Debian installation, Linux administration, virtual networking, remote access, and secure file transfer.

## Full Guide

See [Debian_Two_Machine_Linux_Lab_Guide.docx](Debian_Two_Machine_Linux_Lab_Guide.docx).
