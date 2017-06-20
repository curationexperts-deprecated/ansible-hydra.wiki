These pages offer an introduction to using Ansible for building and maintaining Hydra servers. If you've never used Ansible, start here!

## Advantages of Ansible

At DCE we like Ansible because it offers flexible, streamlined deployment automation. Ansible is:  
* Agentless - works from any machine to any machine via ssh, no master server necessary, no client necessary on target machines
* Simple and legible - written in yaml to allow coders and non-coders to understand
* Sequentially executed - tasks run in linear order
* Well documented - see docs.ansible.com
* Well integrated - works with Vagrant, EC2, Rackspace, etc.
* Well extended - popular open-source database and utility connections are included in Ansible core, rather than community add-ons

## The Simplest Ansible Playbook

The basic unit of Ansible work is a playbook. A playbook is a yaml file that instructs Ansible to execute tasks on hosts. A playbook can be very simple. Here's one:

``` yaml
---
- name: simplest playbook
  hosts: web

  tasks:
    - name: restart web server
      become: yes
      service: name=apache2 state=restarted
```
The playbook starts with three dashes (indicating it's written in YAML). It has a single play, with a name, an entry for hosts (more on that later), and a single task.

The three lines of the `restart web server` task tell us:
* the name of the task (we're going to restart the web server)
* the task is performed as a different user (`become` is Ansible for `su` and the default user to switch to is `root`)
* the module and its parameters (use the service module to set `apache2` to the restarted state)
In other words, this is the Ansible equivalent of `sudo service apache2 restart`

The Ansible documentation is thorough and well-maintained. Here's the page for the [service module](http://docs.ansible.com/ansible/service_module.html). 

To run the simplest playbook, save this content in a file called simplest_playbook.yml, then call the playbook with the `ansible-playbook` command and three flags:
* the user for the ssh connection
* the credentials (key) for the ssh connection
* the host(s) where we want the playbook to run - usually an inventory file (list of hosts), but can be a comma-separated host list

```
ansible-playbook simplest_playbook.yml --user=myuser --private-key=~/.ssh/my_key.pem -i server1.domain.ext,
```

To run this command against a real server, you'd need real values for the user, key, and server. But if you ran it against a server called `server1.domain.ext`, the output would look like this:
```
PLAY [simplest playbook] *********************************************************

TASK [setup] *******************************************************************
ok: [server1.domain.ext]

TASK [restart web server] ******************************************************
changed: [server1.domain.ext]

PLAY RECAP *********************************************************************
server1.domain.ext : ok=2    changed=1    unreachable=0    failed=0   
```
Ansible shows you the `-name` of the play first, then the ssh connection to the host in the `setup` task, then the task from the `tasks` section of the playbook, then an overall recap. Ansible doesn't require a name for every task, but having task names is useful in following the output. Having unique task names is even better when creating, updating, or debugging a playbook.

This playbook will fail, though, if apache2 isn't installed. A slightly more complex Ansible playbook can make sure it is installed before restarting:

```yaml
---
- name: simpler playbook
  hosts: web

  tasks:
    - name: install & maintain web server
      become: yes
      package: name=apache2 state=latest

    - name: restart web server
      become: yes
      service: name=apache2 state=restarted
```
This play with two tasks will install or upgrade apache2, then restart it. Every time you run this playbook, it will check that apache2 is the latest version, then restart it. 

That's inefficient, though. You only need to restart the server when it's new or upgraded. To achieve this, put the restart task in a handler. Handlers only run if the task that calls them returns the value `changed`, so they're great for one-time setup tasks or occasional tasks like restarting. Using a handler for the server restart, the playbook would look like this:
```yaml
---
- name: simple playbook
  hosts: web

  tasks:
    - name: install & maintain web server
      become: yes
      package: name=apache2 state=latest
      notify:
        - restart web server

  handlers:
    - name: restart web server
      become: yes
      service: name=apache2 state=restarted
```
The first time you run this playbook on a bare-bones server, Ansible will install apache and restart it. The next time you run it, Ansible will check that the latest apache version is installed - if it is, the playbook will skip the restart.

This playbook is still limited - for one thing, it will not run on a CentOS server, which uses the name `httpd` for the apache web server. A variable lets us run this playbook on either OS - here's how variables look in Ansible:

```yaml
---
- name: simple playbook with a variable
  hosts: web

  vars:
    web_service_name: apache2

  tasks:
    - name: install & maintain web server
      become: yes
      package: name={{ web_service_name }} state=latest
      notify:
        - restart web server

  handlers:
    - name: restart web server
      become: yes
      service: name={{ web_service_name }} state=restarted
```
The `vars` section of this playbook provides the value for the `web_service_name` variable that works on Ubuntu. To use this playbook on a CentOS server, you can override that value at the command line when you call the playbook, like this:

```
ansible-playbook simple_playbook_with_var.yml --user=myuser --private-key=~/.ssh/my_key.pem -i server1.domain.ext, --extra-vars web_service_name=httpd
```
Alternatively, you could run the playbook on both CentOS and Ubuntu servers by removing the `vars` section from the playbook and providing values for the variable in your `hosts` file instead:

```
[web]
my.centos.webserver ansible_user=centos web_service_name=httpd
my.ubuntu.webserver ansible_user=ubuntu web_service_name=apache2
```
With so many places to define variables, you can end up with multiple values set for a single variable in different places. If this happens, Ansible's [variable precedence](http://docs.ansible.com/ansible/playbooks_variables.html#variable-precedence-where-should-i-put-a-variable) rule will determine which value gets used.

## A More Complex Playbook

Of course, most playbooks do more than simply install a single service and restart it. Here's a more complex playbook that uses files and templates as well as handlers and tasks. 
* files get copied unchanged from the local machine to the target machine, e.g. public keys
* templates are files with embedded variables, e.g. config files with passwords added

This slightly more complex playbook requires the file `pg_hba.conf` and the template `pg_backups.j2`as well as the tasks and handlers contained within the play. In this example, we're including the variable values in the playbook:
```yaml
---
# slightly more complex playbook
- name: install and configure postgresql on ubuntu
  hosts: all

  vars:
      db_pass: insecure_master
      hydra_db_user: hydra
      hydra_db_pass: insecure_hydra
      postgresql_packages:
        - postgresql
        - libpq-dev
        - python-psycopg2

  tasks:
    - name: install postgresql packages
      package: name={{ item }} state=present
      become: yes
      with_items: "{{ postgresql_packages }}"
      notify:
        - set postgres password
        - determine postgres directory
        - configure md5 security
        - restart postgres server

    - meta: flush_handlers

    - name: create db_backups directory
      become: yes
      file: owner=postgres group=postgres state=directory path=/opt/pg_backups

    - name: add pg_backups script
      become: yes
      template: src=pg_backups.j2 dest=/opt/pg_backups/pg_daily_double owner=root group=root mode=0755

    - name: add pg_backups cron job
      become: yes
      cron: name="backup pg db" user=postgres job="/opt/pg_backups/pg_daily_double" minute="0" hour="1" state=present

  handlers:
    - name: set postgres password
      become: yes
      become_user: postgres
      postgresql_user: name=postgres password={{ db_pass }}

    - name: determine postgres directory
      shell: ls /etc/postgresql
      register: postgres_version

    - name: configure md5 security Debian
      become: yes
      copy: src=pg_hba.conf dest=/etc/postgresql/{{ postgres_version.stdout }}/main/pg_hba.conf group=postgres owner=postgres backup=yes

    - name: restart postgres server
      become: yes
      service: name=postgresql enabled=yes state=restarted
```
This play uses quite a few [modules](http://docs.ansible.com/ansible/list_of_all_modules.html): [package](http://docs.ansible.com/ansible/command_module.html#package), [file](http://docs.ansible.com/ansible/command_module.html#file), [template](http://docs.ansible.com/ansible/command_module.html#template), [cron](http://docs.ansible.com/ansible/command_module.html#cron), [postgresql_user](http://docs.ansible.com/ansible/command_module.html#postgresql_user), and [copy](http://docs.ansible.com/ansible/command_module.html#copy), in addition to the familiar service module. Ansible includes core modules for most server build and maintenance tasks. This play also uses [shell](http://docs.ansible.com/ansible/command_module.html#shell) one of the modules for issuing unix commands directly. [Command](http://docs.ansible.com/ansible/command_module.html#command) is the no-frills version. Shell runs the command through your shell, so if your task relies on environment variables or comparisons like `<` or `>`, use the shell module.

Note that the file module is for executing file and directory commands on the target server, whereas the copy module is for files included in the role and copied from the local machine onto the target server.

Handlers are queued in the background if the task that notifies them returns the value "changed." By default all handlers are run at the end of the playbook. The `meta: flush_handlers` task tells Ansible to run the handlers immediately instead of queueing them to run at the end of the playbook.

A playbook can contain multiple plays, so playbooks can get long and complicated pretty quickly. To organize the various elements of playbooks and plays, and to make Ansible work more modular and shareable, Ansible introduced the concept of roles. 

## 
## Organizing Complex Playbooks: Using Roles

Roles organize the components of an Ansible play within a standard file-tree. In addition to the tasks, variables, files, templates and handlers used directly in playbooks, a role may contain default values for its variables. It can also contain dependencies on other roles, in a directory called meta.

The role file-tree looks like this:
```
roles
└── role_name
    ├── defaults
    ├── files
    ├── handlers
    ├── meta
    ├── tasks
    ├── templates
    └── vars
```
Within each sub-directory, any file named `main.yml` is automatically included when the role gets run. 

Here's a sample playbook with two plays using Ansible roles instead of keep tasks directly in the playbook:

```yaml
- hosts: localhost
  name: spin up a new ec2 box
  connection: local
  gather_facts: False
  vars_files:
    - centos_vars.yml
  roles:
    - launch_ec2

- hosts: newboxes
  name: configure an ec2 box
  user: centos
  vars_files:
    - centos_vars.yml
  gather_facts: true  
  roles:
    - { role: packages }
    - { role: mount_disks }
    - { role: set_timezone, timezone: America/Chicago }
    - { role: system_setup }
```
Note that playbooks can pass variables to roles directly, as the playbook above does in the `set_timezone` role. By convention, the playbook itself will live in the root directory of the project. The default location for a role is in the ansible-project/roles directory, though you can put the roles anywhere if you call them with a relative or absolute path.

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
