## 🚀 Getting started with Ansible
Ansible automates the management of remote systems and controls their desired state.

![ansible_inv_start](https://docs.ansible.com/ansible/latest/_images/ansible_inv_start.svg)

As shown in the preceding figure, most Ansible environments have three main components:

### 1. Control Node
**Where you run Ansible from.**

* It's just a machine with Ansible installed.
* You fire off commands like `ansible` and `ansible-playbook` from here.
 > ⚡ Heads-up: Windows can't be a control node.

### 2. Managed Nodes (Hosts)
**The machines you want to manage.**

* Could be servers, cloud instances, network gear — whatever.
* No need to install Ansible on them — it talks over `SSH` (Linux) or `WinRM` (Windows).

### 3. Inventory
**Your list of hosts.**

* Think of it as Ansible’s "address book."
* Can be a simple file (`.ini`, `.yaml`) or a dynamic script.
* Example (`INI format`):
```ini
[web]
web1.example.com
web2.example.com

[db]
db1.example.com
```

## 📚 Other Core Components

### 📖 Playbooks
**The "what to do" files, written in YAML.**

* A playbook = one or more plays = steps for Ansible to run.
* Describes how your systems should look when you’re done.

### 🎭 Plays
**Target a group of hosts and run some tasks.**

* A play is "Do this set of things on these machines."

### ✅ Tasks
**One single action inside a play.**

* Install a package, create a user, start a service — you name it.

### 🛠️ Modules
**The real workers.**

* Pre-built scripts that actually do the things (install, copy, reboot, etc.).
* Example: `apt`, `yum`, `copy`, `service`, `shell`.

### 🧩 Plugins
**Add-ons that make Ansible cooler.**

* Handle connections, data filtering, inventory magic, and fancy outputs.

### 📦 Collections
**Bundles of Ansible stuff.**

* Roles, playbooks, modules — all packed together and ready to use.
* Install with:  
  ```bash
   ansible-galaxy collection install community.general
  ```

### 🚨 Handlers
**Tasks that only run when triggered.**

* Example: Restart a service only if the config file was updated.

### 🗂️ Roles
**Neat packaging for your playbooks and tasks.**

* Keeps everything organized and reusable.
* Perfect for bigger projects or sharing automation magic.

## 🎯 Quick Recap

* **Control Node** → Runs Ansible
* **Managed Nodes** → The systems you manage
* **Inventory** → Your list of targets
* **Playbooks** → Your automation scripts
* **Modules** → The action tools
* **Roles & Collections** → Organize and reuse stuff
* **Handlers & Plugins** → Make things smarter and cleaner

## 🎥 Videos For Visual Learning
* [Ansible in 100 Seconds](https://youtu.be/xRMPKQweySE)
* [you need to learn Ansible RIGHT NOW!! (Linux Automation)](https://youtu.be/5hycyr-8EKs)

