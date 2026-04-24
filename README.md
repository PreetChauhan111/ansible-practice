# Ansible Practice

A collection of Ansible playbooks organised by difficulty level.

## Structure

```
Ansible/
├── inventory.ini       # Target hosts
├── easy/               # Core concepts — install, copy, user, service
│   ├── 1.yml – 10.yml
│   └── README.md       # Details for every easy playbook
└── medium/             # Intermediate playbooks (in progress)
```

## Inventory

| Host | User | Auth |
|------|------|------|
| `43.205.209.3` | `ubuntu` | SSH key (`ansible.pem`) |

## Quick Start

```bash
# 1. Verify connectivity
ansible all -i inventory.ini -m ping

# 2. Run a playbook
ansible-playbook -i inventory.ini easy/1.yml
```

## Difficulty Levels

| Directory | Focus |
|-----------|-------|
| `easy/` | Packages, files, users, services, facts |
| `medium/` | Variables, loops, handlers, templates *(in progress)* |

## Prerequisites

- Ansible installed on the control node
- SSH key (`ansible.pem`) present at the path defined in `inventory.ini`
- Target host accessible on port 22
