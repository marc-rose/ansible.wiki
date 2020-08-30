Sometimes ad-hoc commands are needed to test functionality when setting up or just verifying settings

The base commands reside in /usr/bin/ansible
- ansible
- ansible-playbook
- ansible-inventory

## ansible
Description:
Basic format:
```
$ ansible [pattern] -m [module] -a "[module options]"
```
Common modules:
|Name|Purpose|
|-|-|
|setup|Gathering Facts|
|copy|copy files between hosts|
|file|make/delete/change file/folder and permissions|
|yum|Managing Packages (CentOS)|
|user|Manage Users and Groups|
|service|Managing services|


## ansible-inventory
Description:

Used to display or dump the configured inventory as Ansible sees it

Basic format:
```
$ ansible-inventory [options]
```
Common options:
|Name|Purpose|
|-|-|
|`--list [--yaml]`|Display inventory as a list in JSON [or yaml if specified]|
|`--graph`|Display inventory as graph|


## ansible-config
Description:
Displays information about ansible configs
**NOTE:** the config file can be in multiple locations, and is found based on 
ANSIBLE_CONFIG (environment variable if set)
ansible.cfg (in the current directory)
~/.ansible.cfg (in the home directory)
/etc/ansible/ansible.cfg




Basic format:
```
$ ansible-config [options]
```
Common options:
|Name|Purpose|
|-|-|
|`--version`|show program’s version number, config file location, configured module search path, module location, executable location and exit|
|`--list`|list all current configs reading lib/constants.py and shows env and config file setting names|
|`--view`|Displays the current config file|