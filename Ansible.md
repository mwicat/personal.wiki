## Limit to group of hosts

```
ansible-playbook site.yml --limit webservers
```

or

```
ansible-playbook webservers.yml
```

## Dry-run

```
ansible-playbook --check -i production site.yml --limit host1,host2
```

## Debug

```
ansible-playbook --check -i production site.yml -vvvv
```

## Limit to hosts

```
ansible-playbook -i production site.yml --limit host1,host2
```

## Use inventory

```
ansible-playbook -i production site.yml --tags ntp --limit webservers
```

```
ansible -i production webservers -a 'hostname -f'
```

## List hosts

```
ansible-inventory --list
```

## Run command on host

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

```
ansible-playbook --become playbook.yml --check
```

```
ansible-playbook --become playbook.yml
```

## Run specific task

```
ansible-playbook --become playbook.yml --step --start-at-task=taskname
```

## Galaxy install role

```
ansible-galaxy install geerlingguy.apache,v1.0.0
```

```
ansible-galaxy list
```