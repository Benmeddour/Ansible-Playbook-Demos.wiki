## 🔗 Key Features

- **Declarative Language (Desired State)**
  - Define *what you want*, not *how to do it*.

- **Idempotency**
  - Safe to run tasks multiple times without unwanted changes.

- **Agentless Architecture (SSH)**
  - No agents installed on remote hosts; connects via SSH.

- **Human-Readable Playbooks (YAML)**
  - Easy-to-read and write automation scripts.

- **Push-Based Configuration**
  - Control node *pushes* changes to managed nodes.

- **Extensive Module Library**
  - Thousands of built-in modules for managing systems, networks, cloud.

- **Community Driven (Ansible Galaxy)**
  - Huge ecosystem of reusable roles and collections.

- **Free and Open Source**
  - Fully open, with optional enterprise support (Ansible Tower/AWX).

- **Python Based**
  - Runs on Python; extendable with custom modules and plugins.

---

## 🛠️ Getting Started with Installation

### 1. Installation (Python Required)

```bash
# On RHEL/CentOS
sudo yum install ansible

# On Ubuntu/Debian
sudo apt update
sudo apt install ansible

# Using Pip
pip install ansible
```

Ensure Python (>=2.7 or >=3.5) is installed!

### 2. Control Node Setup

- Choose any Linux/macOS system (or WSL on Windows).
- Install Ansible there.
- Prepare SSH access to managed nodes.

### 3. Inventory Configuration

- Create an inventory file listing your hosts.

Example `inventory.ini`:
```ini
[web]
web1.example.com
web2.example.com

[db]
db1.example.com
```

### 4. SSH Key Management

- Set up passwordless SSH access.

```bash
ssh-keygen
ssh-copy-id user@managed_host
```

### 5. Writing Basic Playbooks

Simple example `site.yml`:
```yaml
- hosts: web
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
```

### 6. Running Ad-hoc Commands

Example:
```bash
ansible all -i inventory.ini -m ping
```


refferences:
offecial:
https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html
docs:
https://www.ansiblepilot.com/articles/ansible-install/
https://adamtheautomator.com/install-ansible/
videos:
https://youtu.be/3RiVKs8GHYQ
https://youtu.be/TpVbjPwWtyA
https://youtu.be/-Q4T9wLsvOQ
https://youtu.be/PwOwVsWuAtQ