# Easy — Ansible Playbooks

Beginner-level playbooks covering core Ansible concepts.

## Playbooks

| File | Task |
|------|------|
| `1.yml` | Install Nginx |
| `2.yml` | Create `/tmp/test.txt` with content `"Hello Ansible"` |
| `3.yml` | Install Nginx, then ensure it is started & enabled |
| `4.yml` | Install multiple packages — `git`, `curl`, `vim` |
| `5.yml` | Copy `demo.txt` from control node to `/home/ubuntu/` |
| `6.yml` | Create user `devops` |
| `7.yml` | Update all packages on the system |
| `8.yml` | Create directory `/opt/project` with `755` permissions |
| `9.yml` | Print hostname of each managed node |
| `10.yml` | Uninstall `apache2` (Debian) or `httpd` (RedHat) based on OS |

## Usage

```bash
# Run any playbook
ansible-playbook -i ../inventory.ini <file>.yml

# Example
ansible-playbook -i ../inventory.ini 1.yml
```

## Requirements

- Managed nodes must be reachable via the inventory
- Most playbooks use `become: true` — ensure the SSH user has sudo access
- `5.yml` expects a `demo.txt` file in the same directory as the playbook
