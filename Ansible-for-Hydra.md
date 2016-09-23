These pages offer an introduction to using Ansible for building and maintaining Hydra servers. If you've never used Ansible, start here!

## Advantages of Ansible

At DCE we like Ansible because it offers flexible, streamlined deployment automation. Ansible is:  
* Agentless - works from any machine to any machine via ssh, no master server necessary, no client necessary on target machines
* Simple and legible - written in yaml to allow coders and non-coders to understand
* Well documented - see docs.ansible.com
* Well integrated - works with Vagrant, EC2, Rackspace, etc.
* Well extended - popular open-source database and utility connections are included in Ansible core, rather than community add-ons

## A Simple Ansible Playbook

The basic unit of Ansible work is a playbook. A playbook is a yaml file that instructs Ansible to execute tasks on hosts. A playbook can be simple. Here's one:

``` yaml
---
- name: simple playbook
  hosts: web

  tasks:
    - name: restart web server
      become: yes
      service: name=httpd state=restarted
```
The playbook starts with three dashes (indicating it's written in YAML). It has a single play, with a name, an entry for hosts (more on that later), and a single task.

The three lines of the `restart web server` task tell us:
* the name of the task (we're going to restart the web server)
* the task is performed as a different user (`become` is Ansible for `su` and the default user to switch to is `root`)
* the module and its parameters (use the service module to set `httpd` to the restarted state)
In other words, this is the Ansible equivalent of `sudo service httpd restart`

To run this simple playbook, save this content in a file called simple_playbook.yml, then call the playbook with the `ansible-playbook` command and three flags:
* the user for the ssh connection
* the credentials (key) for the ssh connection
* the host(s) where we want the playbook to run - usually an inventory file (list of hosts), but can be a comma-separated host list

```
ansible-playbook simple_playbook.yml --user=myuser --private-key=~/.ssh/my_key.pem -i server1.domain.ext,
```

To run this command on a real server, you'd need real values in for the user, key, and server. But if you ran it against a server called `server1.domain.ext`, the output would look like this:
```
PLAY [simple playbook] *********************************************************

TASK [setup] *******************************************************************
ok: [server1.domain.ext]

TASK [restart web server] ******************************************************
changed: [server1.domain.ext]

PLAY RECAP *********************************************************************
server1.domain.ext : ok=2    changed=1    unreachable=0    failed=0   
```
You see the `-name` from the top of the playbook first, then the ssh connection to the host in the `setup` task, then the name of the playbook's only task, then an overall recap. 

Easy, right?

## A Slightly More Complex Playbook

A playbook can contain multiple plays, each of which can run on different hosts. Each play can use variables, defaults, metadata, files, templates, and handlers as well as tasks. 

## Roles

Roles organize the components of an Ansible play into a standard file-tree.

## Multiple Hosts: Using an Inventory File

It's easy to pass the hostname on the command line if you're only operating on one machine. But the power of Ansible is in automating changes on multiple machines. Here's a simple inventory file:
```
[web]
web-prod.domain.ext
web-stage.domain.ext
test.domain.ext

[solr]
solr-prod.domain.ext
solr-stage.domain.ext
test.domain.ext
```
When you pass an inventory file with `ansible-playbook`, Ansible matches the `hosts` setting in the playbook to a group name (in brackets) in the inventory file. If there's a match, the playbook will run on the machines in that group. If `hosts` is set to `all`, the playbook will run on every machine in the inventory file. This is useful for truly global tasks like replacing an ssh key.

If you have variables that apply to certain hosts or certain groups of hosts, you can set those in the inventory file: 
```
[fedora]
fedora-prod.domain.ext, ansible_user=fcrepo
fedora-stage.domain.ext, ansible_user=stage
test.domain.ext

[service]
ldap.domain.ext
nagios.domain.ext

[service:vars]
ansible_port=2222
```
If you're orchestrating a server farm, your Ansible inventory can include a complex web of files and settings, including group_vars files for group-specific configuration, groups of groups (e.g. `solr_prod` and `solr_staging` groups with a parent `solr` group), and more. You can use inventory to slice and dice your servers by function, location, OS, etc.
