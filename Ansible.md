# \**UNDER CONSTRUCTION*\*
Ansible is a automation tool to remotely manage large amounts of computers from a single control system. Lists of hosts with different tags can be stored in inventories and scripts to deploy software, manage settings, and configure applications are called playbooks. 
# Installing Ansible
## Steps
* Make deployer users
* Create an SSH key pair on the controller
* Install the Ansible Packages
* TEST! <-- (IMPORTANT) 
* Profit
### Make Deployer Users
On each system that you want to Ansibleize, create a user named ``deployer`` and make them a sudoer. To save a step, you could even modify configs to make pass wordless elevation by adding a file to ``/etc/sudoers.d`` like the one below. 
```
deployer    ALL=(ALL)    NOPASSWD: ALL
``` 

### Create an SSH Key Pair
Create an RSA SSH key pair on the controller and copy the keys over to the deployer accounts on every system that will be controlled with Ansible. See [[SSH]] to learn how to do this.

### Installing Ansible

# Playbooks
# Inventories
# Ansible Galaxy
## Forking Galaxy Roles