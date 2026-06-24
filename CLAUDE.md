# Servers Setup

Ansible project for provisioning the home lab VM servers.

## Servers

| Inventory name | Hostname | IP | OS | Role |
|---|---|---|---|---|
| `centre` | centre | 192.168.68.120 | Debian 12 (Bookworm) | Production |
| `dev` | dev | 192.168.68.121 | CentOS Stream 9 | Staging / dev |

## Project structure

```
servers_setup/
├── deploy.yml                       # Main playbook (runs all roles on all hosts)
├── inventory                        # Host inventory ([vm_servers] group)
├── vars/main.yml                    # (currently empty — role vars are in roles/)
├── group_vars/vm_servers.yml        # SSH connection settings, Python interpreter
├── host_vars/centre.yml             # centre IP, user, vault-encrypted become password
├── host_vars/dev.yml                # dev IP, user, vault-encrypted become password
└── roles/
    ├── centos_utilities/            # Basic OS setup (tools + sudo group)
    ├── docker/                      # Docker CE + Compose plugin
    ├── mysql/                       # phpMyAdmin via Docker Compose (dev only)
    └── awscli/                      # AWS CLI v1 installer
```

## Roles

### centos_utilities
Installs basic build tools and ensures the ansible user is in the sudoers group.
Dispatches to `tasks/redhat.yml` (CentOS) or `tasks/debian.yml` (Debian) based on `ansible_os_family`.

- **RedHat**: uses `become_method: su` for the first task (sudo may not be installed yet on a fresh CentOS box); adds user to `wheel` group.
- **Debian**: uses standard sudo become; adds user to `sudo` group.

### docker
Installs Docker CE, containerd, docker-buildx-plugin, and docker-compose-plugin.
Dispatches to `tasks/redhat.yml` or `tasks/debian.yml`.

- **RedHat** (`dev`): uses Docker's CentOS yum repo; `state: present` (never upgrades existing packages).
- **Debian** (`centre`): uses Docker's Debian apt repo with pinned versions (see `vars/main.yml`).

Pinned versions for Debian (centre/production):
- docker-ce / docker-ce-cli: **29.5.2**
- containerd.io: **2.2.4**
- docker-buildx-plugin: **0.34.1**
- docker-compose-plugin: **5.1.4**

### mysql
Deploys phpMyAdmin via Docker Compose from `github.com/liuyucce/phpmyadmin`.
Intended for `dev` only — gate with `when: install_mysql | default(false) | bool` if needed (currently runs on all hosts).

### awscli
Installs AWS CLI v1 via the legacy bundle installer. Requires `aws_access_key`, `aws_secret_key`, `aws_region`, `aws_format`, `aws_profile`, and `aws_system_user` variables — define these in host_vars or pass via `--extra-vars`.

## Secrets

`ansible_become_password` in host_vars is encrypted with Ansible Vault. The vault password is in `.vault_pass`.

To re-encrypt a value:
```bash
ansible-vault encrypt_string --vault-password-file .vault_pass 'mypassword' --name 'ansible_become_password'
```

## Running the playbook

```bash
ansible-playbook deploy.yml -i inventory --vault-password-file .vault_pass
```

To target a single host:
```bash
ansible-playbook deploy.yml -i inventory --vault-password-file .vault_pass --limit centre
```
