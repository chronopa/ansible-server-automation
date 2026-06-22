# Ansible Server Automation

Infrastructure automation with Ansible for provisioning and configuring DevOps infrastructure.

## Directory Structure

```
├── ansible.cfg                    # Ansible configuration
├── inventory/
│   ├── hosts.ini                 # Host inventory
│   └── aws_ec2.yml               # AWS dynamic inventory (optional)
├── group_vars/                   # Group variables
├── host_vars/                    # Host-specific variables
├── roles/
│   ├── common/                   # Common role (updates, packages, etc)
│   ├── docker/                   # Docker installation & config
│   ├── monitoring/               # Prometheus Node Exporter
│   ├── security/                 # Security hardening
│   ├── kubernetes-master/        # K8s master setup
│   └── kubernetes-worker/        # K8s worker setup
├── playbook-main.yml             # Main playbook
└── README.md
```

## Prerequisites

- Ansible >= 2.9
- SSH access to target servers
- Python 3 on target servers
- SSH key configured

## Quick Start

### 1. Setup Inventory

Edit `inventory/hosts.ini` with your server IPs:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20
```

### 2. Configure SSH

```bash
# Copy SSH key
ssh-copy-id -i ~/.ssh/devops.pem ubuntu@192.168.1.10

# Test connectivity
ansible all -i inventory/hosts.ini -m ping
```

### 3. Run Playbook

```bash
# Dry run first
ansible-playbook playbook-main.yml --check

# Execute
ansible-playbook playbook-main.yml
```

## Roles

### common
- Updates system packages
- Installs basic utilities
- Configures NTP
- Sets kernel parameters
- Disables swap

### docker
- Installs Docker Engine
- Installs Docker Compose
- Configures Docker daemon
- Sets up logging

### monitoring
- Installs Node Exporter
- Enables metrics collection
- Configures systemd service

### security
- Installs & configures UFW firewall
- Hardens SSH configuration
- Installs fail2ban
- Enables auditd

## Usage Examples

### Run specific role
```bash
ansible-playbook playbook-main.yml --tags docker
```

### Run on specific group
```bash
ansible-playbook playbook-main.yml -i inventory/hosts.ini -l webservers
```

### Run with extra variables
```bash
ansible-playbook playbook-main.yml -e "docker_version=20.10.0"
```

### Execute ad-hoc commands
```bash
# Check disk space
ansible webservers -a "df -h"

# Install package
ansible all -m apt -a "name=vim state=present" -b

# Restart service
ansible all -m service -a "name=docker state=restarted" -b
```

## Inventory Management

### Static Inventory (hosts.ini)
```ini
[webservers]
web[1:3] ansible_host=192.168.1.1[0:2]

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

### Dynamic Inventory (AWS)
```bash
ansible-inventory -i inventory/aws_ec2.yml --graph
```

## Vault: Managing Secrets

```bash
# Create encrypted variables file
ansible-vault create group_vars/all/vault.yml

# Edit vault file
ansible-vault edit group_vars/all/vault.yml

# Run playbook with vault
ansible-playbook playbook-main.yml --ask-vault-pass
```

## Debugging

```bash
# Verbose output
ansible-playbook playbook-main.yml -vvv

# Check syntax
ansible-playbook --syntax-check playbook-main.yml

# List hosts that would be affected
ansible-playbook playbook-main.yml --list-hosts

# Gather facts
ansible all -m setup -i inventory/hosts.ini
```

## Best Practices

- ✅ Use roles for organization
- ✅ Separate production/staging in inventory
- ✅ Use vault for secrets
- ✅ Test with --check flag
- ✅ Use handlers for service restarts
- ✅ Keep playbooks idempotent
- ✅ Document variables

## Integration with CI/CD

Add to GitHub Actions:

```yaml
- name: Run Ansible
  run: |
    ansible-playbook playbook-main.yml \
      -i inventory/hosts.ini \
      --check
```

## License
MIT
