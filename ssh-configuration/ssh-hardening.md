# SSH Server Hardening

## Edit SSH Config
```bash
sudo nano /etc/ssh/sshd_config
```

## Recommended Settings
```
Port 2222                    # Change default port
PermitRootLogin no           # Disable root login
PasswordAuthentication no    # Force key-based auth
MaxAuthTries 3               # Limit login attempts
AllowUsers yourusername      # Whitelist specific users
```

## Restart SSH
```bash
sudo systemctl restart sshd
```

## Generate SSH Keys
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server
```
