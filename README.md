# ERA switch automation using NVIDIA NVUE Collection

This repository contains the files to setup ERA configuration on the core switches. You can change the values in the inventory files to customize the variables.

Ensure that the OOB server has connectivity via the management port to the core switches.

## Setting up the configuration

Ensure that you have the NVIDIA NVUE Ansible collection installed on the OOB server running Ansible:

```
$ ansible-galaxy collection install nvidia.nvue
```

To configure the core switches, run the playbook as shown below:

```
$ ansible-playbook playbooks/era-config.yaml -i inventories/hosts
```