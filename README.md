# Jenkins Ansible Role

This Ansible role installs and configures Jenkins on Debian/Ubuntu systems.  
It includes metadata (`meta/main.yml`) so it can be published or reused in Ansible Galaxy.

## Usage

```yaml
- hosts: jenkins_servers
  become: yes
  roles:
    - role: jenkins
```

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `jenkins_pkg` | `jenkins` | Jenkins package name |
| `jenkins_port` | `8080` | Default Jenkins port |
| `jenkins_repo_key_url` | Jenkins official GPG key |
| `jenkins_repo_url` | Jenkins apt repository |

## Handlers
- Restart Jenkins service
