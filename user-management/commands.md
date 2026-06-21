# User Management Commands

## Create Users
```bash
sudo adduser john          # Interactive user creation
sudo useradd -m -s /bin/bash john  # Manual creation
```

## Manage Groups
```bash
sudo groupadd developers
sudo usermod -aG developers john
groups john
```

## Password Management
```bash
sudo passwd john           # Set password
sudo chage -l john         # View password policy
sudo chage -M 90 john      # Set max password age to 90 days
```

## Delete Users
```bash
sudo deluser john          # Delete user (keep home dir)
sudo deluser --remove-home john  # Delete user and home dir
```
