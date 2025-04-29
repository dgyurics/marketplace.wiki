### Starting with a clean install of ubuntu 24 x64 desktop version

1. System update

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install nginx
```

2. Configure Firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```

3. Install essential packages

```bash
sudo apt install software-properties-common ca-certificates gnupg lsb-release -y
```