### Starting with a clean install of Ubuntu 24.04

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

3. Install required packages, signing keys, etc

```bash
# Install helper packages
sudo apt install curl software-properties-common ca-certificates gnupg lsb-release -y

# Add PostgreSQL APT signing key
curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg

# Add PostgreSQL APT repository
echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list

# Update package lists
sudo apt update

# Install PostgreSQL 16
sudo apt install postgresql-16 -y
```