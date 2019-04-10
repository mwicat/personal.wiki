## Show running machines

```
vagrant global-status --prune
```

## Turn off machine

```
vagrant halt ID
```

## Enable ssh from host

```
vagrant ssh-config >> ~/.ssh/config
```

## Show forwarded ports

```
vagrant port
```

## Create machine from vagrantfile

```
vagrant up
```

## Destroy machinef

```
vagrant destroy
```

## List vms

```
vagrant box list
```


## Start shell

```
vagrant ssh
```

## Configure with ansible

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.require_version ">= 1.7.0"

Vagrant.configure(2) do |config|

  config.vm.define "server1"
  config.vm.box = "debian/jessie64"
  config.vm.network "forwarded_port", guest: 80, host: 8586

  # Disable the new default behavior introduced in Vagrant 1.7, to
  # ensure that all Vagrant machines will use the same SSH key pair.
  # See https://github.com/hashicorp/vagrant/issues/5005
  config.ssh.insert_key = false

  config.vm.provision "ansible" do |ansible|
    ansible.become = true
    ansible.verbose = "v"
    ansible.playbook = "../ansible/site.yml"
    ansible.groups = {
      "webservers" => ["server1"]
    }
  end

end
```