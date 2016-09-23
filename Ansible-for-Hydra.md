These pages offer an introduction to using Ansible for building and maintaining Hydra servers. If you've never used Ansible, start here!

Why use Ansible?

Agentless - works from any machine to any machine via ssh, no master server necessary, no client necessary on target machines
Simple and legible - written in yaml to allow coders and non-coders to understand
Well documented - see docs.ansible.com
Well integrated - works with Vagrant, EC2, Rackspace, etc.
Well extended - most database and utility connections are included in Ansible core, rather than community add-ons

What does an Ansible project look like?

The basic unit of Ansible work is called a playbook. A playbook is a yaml file that instructs Ansible to execute tasks on hosts. A playbook can be simple. Here's one that will run all by itself:

``` yaml
---
- name: simple playbook
  hosts: all

  tasks:
    - name: restart web server
      become: yes
      service: name=httpd state=restarted
```

To run this simple playbook, we need three more data points:
* the host where we want the playbook to run, or the inventory file (list of hosts) 
* the user for the ssh connection
* the credentials (key) for the ssh connection

You can pass all of these at the command line:
```
ansible-playbook simple_playbook.yml --user=myuser --private-key=~/.ssh/my_key.pem -i server1.domain.ext,
```

If you want to run the playbook on more than one host, it's much easier to create a hostfile:
