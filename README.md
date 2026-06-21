# 🖥 Linux System Administration

> A hands-on lab repository documenting real Linux administration tasks, commands, and sysadmin workflows.

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white)

---

## 📌 Purpose

This repository documents my Linux system administration learning and practice. Each folder covers a specific topic with real commands I have run and tested in my local lab environment (Ubuntu VM on VirtualBox/VMware).

---

## 📁 Folder Structure

```
linux-system-admin/
├── user-management/       # Creating, modifying, and deleting users/groups
├── file-permissions/      # chmod, chown, ACL management
├── process-management/    # ps, top, kill, systemctl
├── networking/            # ifconfig, ip, netstat, ss, nmcli
├── disk-management/       # fdisk, df, du, mount, lvm basics
├── package-management/    # apt, dpkg usage and examples
├── logs-and-monitoring/   # journalctl, syslog, log rotation
├── cron-jobs/             # Scheduling tasks with cron
├── ssh-configuration/     # SSH setup, key auth, hardening
├── firewall-ufw/          # UFW firewall rules and configuration
└── scripts/               # Useful admin Bash scripts
```

---

## 🧰 Technologies Used

| Tool | Purpose |
|------|---------|
| Ubuntu 22.04 LTS | Primary lab OS |
| Bash | Scripting and automation |
| VirtualBox / VMware | Local VM environment |
| UFW | Firewall management |
| systemctl | Service management |
| SSH | Remote access |

---

## 🚀 Getting Started

### Lab Environment Setup

1. Download Ubuntu 22.04 LTS: https://ubuntu.com/download/server
2. Create a VM (recommended: 2 CPU, 2GB RAM, 20GB disk)
3. Install Ubuntu Server (minimal install)
4. Take a snapshot before each lab (so you can roll back)

### Clone This Repo

```bash
git clone https://github.com/zhaviii/linux-system-admin.git
cd linux-system-admin
```

---

## 📚 Key Commands Reference

### User Management
```bash
# Create a new user
sudo adduser username

# Add user to sudo group
sudo usermod -aG sudo username

# List all users
cat /etc/passwd

# Delete a user
sudo deluser --remove-home username
```

### File Permissions
```bash
# Change file owner
sudo chown user:group filename

# Set permissions (rwxr-xr--)
chmod 754 filename

# View permissions
ls -la
```

### Process Management
```bash
# View running processes
ps aux

# Real-time process monitor
top
htop

# Kill a process by PID
kill -9 PID

# Kill by name
pkill processname
```

### Service Management
```bash
# Start/stop/restart a service
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx

# Enable service on boot
sudo systemctl enable nginx

# Check service status
sudo systemctl status nginx
```

---

## ✅ Lab Checklist

- [x] Install Ubuntu Server in VM
- [x] Configure static IP address
- [x] Create user accounts and groups
- [x] Configure SSH key-based authentication
- [x] Set up UFW firewall rules
- [x] Configure cron jobs
- [ ] Set up log rotation
- [ ] Configure NFS file sharing
- [ ] Set up automated backups

---

## 🔮 Future Plans

- Add Ansible playbooks for automated setup
- Add monitoring with Prometheus + Grafana
- Document LVM configuration
- Add NFS and Samba setup guides

---

## 📝 Notes

All labs are performed in an isolated local VM environment. No production systems were used.
