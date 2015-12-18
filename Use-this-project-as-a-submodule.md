You may want to keep your own playbooks set of playbooks in a different repository. Or you may need to maintain a hosts file and your own set of group_vars files in a private repo (and/or protected by ansible-vault).

To use this project and its roles with your own playbooks and hosts, try including it as a [git submodule](https://git-scm.com/docs/git-submodule). Here's a [public example](https://github.com/curationexperts/sufia-prod-ubuntu-vagrant) of what that looks like.

Brief walkthrough of setting this up:

1. Create your repo with your playbooks / hosts file / whatever you like
1. Add this repo as a git submodule.

    ```
    $ git submodule add git@github.com:curationexperts/ansible-hydra.git
    $ cd ansible-hydra/
    $ git checkout desired-commit-hash-or-branch-or-tag
    $ cd ..
    ```

1. Create an ansible.cfg containing
   ```
   [defaults]
   roles_path = ./ansible-hydra/roles
   ```

Then if you pull your 'superproject' repo somewhere else: 
```
$ cd [your wrapper repo]
$ git submodule update --init
```