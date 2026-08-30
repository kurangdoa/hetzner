# Server Provisioning & Initialization

Automated bash script for bootstrapping and provisioning a fresh Ubuntu/Debian server (e.g., Hetzner Cloud VPS). It updates system packages, configures memory swap, sets up a non-root user, installs the Docker Engine, and configures baseline firewall rules.

---

## Features & Actions

- **System Updates & Tooling:** Runs `apt update && apt upgrade` and installs essential build tools (`make`).
- **Memory Safety (Swap):** Allocates and configures a persistent **2GB Swap file** (`/swapfile`) in `/etc/fstab` to safeguard against Out-Of-Memory (OOM) termination on resource-constrained nodes.
- **Docker Engine Installation:** Automatically installs the latest Docker release using the official Docker automated installation script.
- **Firewall Configuration (UFW):** Opens standard inbound network ports:
  - `22/tcp` & `OpenSSH` (Secure Shell access)
  - `80/tcp` (HTTP web traffic)
  - `443/tcp` (HTTPS encrypted web traffic)

---

## Prerequisites

- **OS:** Ubuntu (20.04 / 22.04 / 24.04 LTS) or Debian-based Linux environment.
- **Permissions:** Root access or a user with full `sudo` privileges.

---

## Installation & Usage

### 1. Copy the Script to the Server
SSH into your remote instance and create `setup.sh`:

```bash
nano setup.sh
```

Paste the provisioning script, then save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

### 2. Make Executable & Run

```bash
chmod +x setup.sh
sudo ./setup.sh
```

The alternative is you can run it one by one.

---

## Post-Setup Recommendations

### 1. Create user called kurangdoa
Create user and assign the home folder.
Allow the non-root user to execute Docker commands without requiring `sudo`:

```bash
adduser kurangdoa --home /home/kurangdoa/
sudo usermod -aG docker kurangdoa
```

### 2. Set Up SSH Key Access for `kurangdoa`
If you authenticate via SSH keys, transfer the authorized public keys:

```bash
sudo mkdir -p /home/kurangdoa/.ssh
sudo cp /root/.ssh/authorized_keys /home/kurangdoa/.ssh/
sudo chown -R kurangdoa:kurangdoa /home/kurangdoa/.ssh
sudo chmod 700 /home/kurangdoa/.ssh
sudo chmod 600 /home/kurangdoa/.ssh/authorized_keys
```

### 3. Register your ssh to Github
Create new ssh key (or use existing one) and register it to github by following this [link](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

### 4. Enable UFW Firewall
Activate the firewall rules configured during setup:

```bash
sudo ufw --force enable
sudo ufw status verbose
```

### 5. Deploy Services
Switch to user `kurangdoa` and start your Docker Compose stack:

```bash
su - kurangdoa
```