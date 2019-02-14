Run command on all hosts:

```
ansible localhost -a 'uname'
```

## Inline

```
ansible localhost --become -m apt -a 'pkg=htop state=present'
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