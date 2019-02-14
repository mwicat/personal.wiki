Run command on all hosts:

```
ansible all -a 'uname'
```

## Playbook

```yaml
---
- hosts: localhost
  tasks:
   - name: Install htop
     apt: pkg=htop state=present
```

ansible-playbook --become playbook.yml