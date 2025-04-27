## 🚀 Installation

### Control Node Requirements

- **`UNIX‑like` OS** (Linux, macOS, BSD, or WSL on Windows)  
- **`Python` 3.8+** (minimum)  
- **`pip` or `pipx`** (for Python‑based installs)

### Managed Node Requirements

- `SSH` server or `WinRM` endpoint  
- `Python 2.7/3.x` (most modules); some network modules do not require **Python**

### Install via System Package Manager

#### Debian / Ubuntu
```bash
sudo apt update
sudo apt install -y ansible
```

#### RHEL / CentOS
```bash
sudo yum install -y epel-release
sudo yum install -y ansible
```

#### Fedora
```bash
sudo dnf install -y ansible
```

#### Arch Linux
```bash
sudo pacman -S --noconfirm ansible
```

#### macOS (Homebrew)
```bash
brew update
brew install ansible
```

### Install via `pip`

```bash
python3 -m pip install --upgrade pip
pip install ansible             # full package (includes community Collections)
# or for minimal core:
pip install ansible-core
```

### Install via `pipx`

```bash
pipx install ansible            # sandboxed, with dependencies isolated
```

### Verify Installation

```bash
ansible --version
ansible-config --version
```

You should see:
- ansible/ansible-core version  
- Python interpreter path  
- Config file location  

### Post‑Install Quick Start

1. Create an inventory (`hosts.ini` or `hosts.yml`) listing your managed nodes.  
2. Test connectivity:
   ```bash
   ansible all -i hosts.ini -m ping
   ```
3. Write your first playbook (`site.yml`) and run:
   ```bash
   ansible-playbook -i hosts.ini site.yml
   ```  

## 🔗 Key Features

- **Agentless Architecture**  
  Uses `SSH` (Linux/Unix) or `WinRM` (Windows) to connect—no daemons or agents on managed nodes.  
- **Declarative & Idempotent**  
  Describe the desired state; playbooks can be run repeatedly with no unintended side‑effects.  
- **YAML‑Based Playbooks**  
  Human‑readable, version‑friendly, and easy to learn.  
- **Extensive Module & Plugin Ecosystem**  
  4,000+ built‑in modules, plus community‑ and vendor‑provided Collections (roles, modules, plugins).  
- **Roles & Collections**  
  Standard directory structures for reusable, shareable automation artifacts.  
- **Ansible Vault**  
  Encrypt secrets, variables, and entire files in your repository.  
- **Push‑Based Orchestration**  
  Control Node pushes changes to Managed Nodes; supports complex workflows and rolling updates.  
- **Execution Environments**  
  Containerized automation stacks for consistent runs across teams.  
- **Community & Commercial Support**  
  Active Ansible Galaxy community plus enterprise support via Red Hat Ansible Automation Platform.  

## References
**Official Website:**  

* [Ansible Official Installation Guide](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

**Articles:**  

* [Installing Ansible: A Step-by-Step Guide](https://www.ansiblepilot.com/articles/ansible-install/)
* [How to Install Ansible (Ubuntu, RHEL, CentOS, macOS)](https://adamtheautomator.com/install-ansible/)

**Videos:** 

* [Getting started with Ansible 01 - Introduction](https://youtu.be/3RiVKs8GHYQ)
* [Ansible: Installation and Overview](https://youtu.be/TpVbjPwWtyA)
* [Getting started with Ansible 02 - SSH Overview & Setup](https://youtu.be/-Q4T9wLsvOQ)
* [SSH Connections With Ansible - How To Create & Share SSH Keys](https://youtu.be/PwOwVsWuAtQ)