<!-- AIR:tour -->

# Cumulus Linux Automation Workshop

## NVUE API
NVUE is an object-oriented, schema driven model of a complete Cumulus Linux system (hardware and software) providing a robust API that allows for multiple interfaces to both view (show) and configure (set and unset) any element within a system running the NVUE software.

The NVUE object model definition uses the [OpenAPI specification(OAS)]("https://github.com/OAI/OpenAPI-Specification"). Like other systems that use OpenAPI, the NVUE OAS schema defines the endpoints (paths) exposed as RESTful APIs. With these REST APIs, you can perform various create, retrieve, update, delete, and eXecute (CRUDX) operations. The OAS schema also describes the API inputs and outputs (data models).

You can use the NVUE object model in the following ways:
- With the NVUE CLI, where you configure, monitor, and manage the Cumulus Linux network elements. The CLI commands translate to their equivalent REST APIs, which Cumulus Linux then runs on the NVUE object model.
- With the NVUE REST API, where you run the GET, PATCH, DELETE, and other REST APIs on the NVUE object model endpoints to configure, monitor, and manage the switch. Because of the large user community and maturity of OAS, you can work with several popular tools and libraries to create client-side bindings to use the NVUE REST API. You can view the NVUE REST API documentation using Swagger [here]("https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-57/api/index.html").

## NVUE Ansible Modules and Roles
[The NVIDIA NVUE Collection]("https://galaxy.ansible.com/nvidia/nvue") includes Ansible modules and roles to help you interact with NVIDIA devices managed by NVUE. The modules and roles are developed and validated using Ansible 2.11 and Python 3.6, and are supported on Cumulus Linux 5.x.
The collection includes high-level wrapper modules and object specific modules as listed below:

**High-level modules**
 - nvidia.nvue.command - A wrapper around the NVUE command line tool with added templating and automated dialog prompting.
 - nvidia.nvue.api – A wrapper around the NVUE REST API to send and retrieve NVUE configuration.

**Object specific modules**
 - nvidia.nvue.acl - ACL rules with the REST API.
 - nvidia.nvue.bridge - Bridge configuration with the REST API.
 - nvidia.nvue.config – Revisions with the REST API
 - nvidia.nvue.evpn - EVPN configuration with the REST API.
 - nvidia.nvue.interface - Interface configuration with the REST API.
 - nvidia.nvue.mlag - MLAG configuration with the REST API.
 - nvidia.nvue.qos - QoS configuration via REST API.
 - nvidia.nvue.router - Router configuration with the REST API.
 - nvidia.nvue.service - Service configuration with the REST API.
 - nvidia.nvue.system – System configuration with the REST API.
 - nvidia.nvue.vrf - VRF configuration with the REST API.
 - nvidia.nvue.vxlan - VXLAN configuration with the REST API.

For REST API endpoints that are not covered by the object-specific modules or for sub-paths within the object specific modules (for example, `/interface/<id>/qos/roce/counters`), you can leverage the `nvidia.nvue.api` module and specify the endpoint in the `path` parameter.

Additionally, the roles leverge the modules in the collection and are as listed below:

**Roles**
- nvidia.nvue.bgp - Role to setup BGP settings across the NVIDIA switches.
- nvidia.nvue.interface - Role to setup interface settings across the NVIDIA switches.
- nvidia.nvue.mlag - Role to setup MLAG settings across the NVIDIA switches.
- nvidia.nvue.system - Role to setup system settings across the NVIDIA switches.

## Features and Services

This workshop includes demos of the following features:

 * Working with NVUE API
 * Using the Ansible modules - both high level and low level to fetch information
 * Using Ansible roles
 * Setting up system, interface, and bridge configurations
 * Setting up MLAG L2 server redundancy
 * BGP underlay fabric

<!-- AIR:page -->

## Demo Topology Information 

### Devices

The workshop uses a simple topology consisting of 3 switches running Cumulus Linux 5.13.1, and 1 Ubuntu server. This can be extended to more complex scenarios.

| __Leaf__ | __Spine__ | __Server__ | 
| -------- | --------- | ---------- | 
| leaf01   | spine01   | server01   | 
| leaf02   |           |            |

<!-- AIR:page -->

### IPAM

#### Hosts

| __Hostname__| __Interface__ | __VRF__ | __VLAN__ | __IP Address__    |
| ---------   | ------------- | ------- | -------- | ----------------- |
| server01    | eth0          | mgmt.   |          | 192.168.200.5/24  |

#### Switches

| __Hostname__| __Interface__ | __VRF__ | __VLAN__ | __IP Address__    |
| ---------   | ------------- | ------- | -------- | ----------------- |
| leaf01      | eth0          | mgmt.   |          | 192.168.200.2/24  |
|             | lo            | default |          | 10.10.10.1/32     |
| leaf02      | eth0          | mgmt.   |          | 192.168.200.3/24  |
|             | lo            | default |          | 10.10.10.2/32     |
| spine01     | eth0          | mgmt.   |          | 192.168.200.4/24  |
|             | lo            | default |          | 10.10.10.101/32   |

### Physical Connectivity

__Hostname__| __Local Port__ | __Remote Port__ | __Remote Device__ |
----------- | -------------- | --------------- | ----------------- |
| leaf01    | swp1           | eth1(uplink)    | server01          |
|           | swp49          | swp49           | leaf02            |
|           | swp50          | swp50           | leaf02            |
|           | swp51          | swp1            | spine01           |
| leaf02    | swp1           | eth2(uplink)    | server01          |
|           | swp49          | swp49           | leaf01            |
|           | swp50          | swp50           | leaf01            |
|           | swp51          | swp2            | spine01           |
<!-- AIR:page -->

## Demo Environment Access

All environment devices access are done via the jump server - `oob-mgmt-server`.

Use the default access credentials to login the `oob-mgmt-server`:
 - Username: ***ubuntu***
 - Password: ***nvidia***

***Note:*** *Once you first login, you must change the default password.*

You can use the web intergrated console or create an SSH service to access the `oob-mgmt-server` using any SSH client.  
For more information and step-by-step instructions, check out NVIDIA Air [Quick Start](https://docs.nvidia.com/networking-ethernet-software/guides/nvidia-air/Quick-Start/) guide.

Once you login the `oob-mgmt-server`, you can access any device in the topology using its hostname.

Login to the servers and firewalls using just the hostname - `ssh <hostname>` (all have the same username - `ubuntu`, which is identical to the `oob-mgmt-server` username).

Default server credentials are:  
 - Username: ***ubuntu***
 - Password: ***nvidia*** 

```bash
ubuntu@oob-mgmt-server:~$ ssh server01
```
Login to the switches using `cumulus` username - `ssh cumulus@<hostname>`. To ease the access, `cumulus` username was set to passwordless authentication from `oob-mgmt-server`. 

```bash
ubuntu@oob-mgmt-server:~$ ssh cumulus@leaf01
```
When logging in from other environment devices, use `ssh cumulus@<ip-address>`.

Default switch credentials are:  
 - Username: ***cumulus***
 - Password: ***Cumu1usLinux!*** 

<!-- AIR:page -->

## Workshop

### Setup and Installation

1. Login to the `oob-mgmt-server`
2. Enter to the `workshop` folder:
```bash
ubuntu@oob-mgmt-server:~$ cd workshop
```
3. Make sure you are on the `cumulus-linux-513-automation-workshop` branch:
```bash
ubuntu@oob-mgmt-server:~/workshop$ git status | grep cumulus-linux-513-automation-workshop
On branch cumulus-linux-513-automation-workshop
Your branch is up to date with 'origin/cumulus-linux-513-automation-workshop'.
```
*To make sure all the latest updates from the `cumulus-linux-513-automation-workshop` branch is available on the system, use the `git pull` command*
```bash
ubuntu@oob-mgmt-server:~/workshop$ git pull
```
*In case you are on other branch, use the `git checkout` command to move the `cumulus-linux-513-automation-workshop` branch*
```bash
ubuntu@oob-mgmt-server:~/workshop$ git checkout cumulus-linux-513-automation-workshop
```
4. Install the NVIDIA NVUE collection with the Ansible Galaxy CLI:
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-galaxy collection install nvidia.nvue
```
5. Verify the installation:
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-galaxy collection list | grep nvidia.nvue
nvidia.nvue                   1.2.9
```
6. Verify connectivity to the switches using the `ping` module:
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible switches -m ping -i hosts
leaf02 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.11"
    },
    "changed": false,
    "ping": "pong"
}
leaf01 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.11"
    },
    "changed": false,
    "ping": "pong"
}
spine01 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.11"
    },
    "changed": false,
    "ping": "pong"
}
```
### Setting up NVUE API Access

In Cumulus Linux 5.13, the NVUE REST API is enabled by default. 

There is a sample playbook that verifies the NVUE REST API connectivity across all of the switches under `playbooks`.
 
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook playbooks/check-nvue-api.yml -i hosts

PLAY [Verify REST API connectivity on all the switches] **************************************************************

TASK [Gathering Facts] ***********************************************************************************************
Friday 25 July 2025  18:03:54 +0000 (0:00:00.036)       0:00:00.036 ***********
ok: [spine01]
ok: [leaf02]
ok: [leaf01]

TASK [Test API Connectivity] *****************************************************************************************
Friday 25 July 2025  18:03:57 +0000 (0:00:02.785)       0:00:02.822 ***********
ok: [leaf01]
ok: [spine01]
ok: [leaf02]

TASK [debug] *********************************************************************************************************
Friday 25 July 2025  18:03:58 +0000 (0:00:01.405)       0:00:04.228 ***********
ok: [leaf01] =>
  apioutput:
    changed: false
    connection: close
    content_length: '3422'
    content_type: application/json
    cookies: {}
    cookies_string: ''
    date: Fri, 25 Jul 2025 18:03:58 GMT
    elapsed: 0
    failed: false
    json:
      '1':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_1_apply_1
          date: '2025-05-01 18:17:56'
          reason: Config update
          rev_id: '1'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '2':
        additional-data:
          parent-revision-id: '1'
        last-apply:
          apply-id: rev_2_apply_1
          date: '2025-05-01 18:21:54'
          reason: Config update
          rev_id: '2'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '3':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_3_apply_1
          date: '2025-05-01 18:28:05'
          reason: Config update
          rev_id: '3'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '4':
        additional-data:
          parent-revision-id: '3'
        last-apply:
          apply-id: rev_4_apply_1
          date: '2025-05-01 18:29:37'
          reason: Config update
          rev_id: '4'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '5':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_5_apply_1
          date: '2025-07-25 17:42:04'
          reason: Config update
          rev_id: '5'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      applied:
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_5_apply_1
          date: '2025-07-25 17:42:04'
          reason: Config update
          rev_id: '5'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied
        transition:
          issue: {}
          progress: ''
      empty:
        additional-data:
          parent-revision-id: ''
        state: inactive
        transition:
          issue: {}
          progress: ''
      startup:
        additional-data:
          parent-revision-id: ''
        last-apply:
          apply-id: rev_startup_apply_3
          date: '2025-07-25 17:41:45'
          reason: Config update
          rev_id: startup
          state_controls:
            check-health: skip
            reload: skip
          type: null
          user: root
        message: Config update by root
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
    msg: OK (3422 bytes)
    redirected: false
    server: nginx
    status: 200
    strict_transport_security: max-age=31536000; includeSubDomains
    url: https://127.0.0.1:8765/nvue_v1/revision
ok: [leaf02] =>
  apioutput:
    changed: false
    connection: close
    content_length: '3422'
    content_type: application/json
    cookies: {}
    cookies_string: ''
    date: Fri, 25 Jul 2025 18:03:58 GMT
    elapsed: 0
    failed: false
    json:
      '1':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_1_apply_1
          date: '2025-05-01 18:17:56'
          reason: Config update
          rev_id: '1'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '2':
        additional-data:
          parent-revision-id: '1'
        last-apply:
          apply-id: rev_2_apply_1
          date: '2025-05-01 18:21:54'
          reason: Config update
          rev_id: '2'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '3':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_3_apply_1
          date: '2025-05-01 18:28:05'
          reason: Config update
          rev_id: '3'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '4':
        additional-data:
          parent-revision-id: '3'
        last-apply:
          apply-id: rev_4_apply_1
          date: '2025-05-01 18:29:37'
          reason: Config update
          rev_id: '4'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '5':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_5_apply_1
          date: '2025-07-25 17:42:04'
          reason: Config update
          rev_id: '5'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      applied:
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_5_apply_1
          date: '2025-07-25 17:42:04'
          reason: Config update
          rev_id: '5'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied
        transition:
          issue: {}
          progress: ''
      empty:
        additional-data:
          parent-revision-id: ''
        state: inactive
        transition:
          issue: {}
          progress: ''
      startup:
        additional-data:
          parent-revision-id: ''
        last-apply:
          apply-id: rev_startup_apply_3
          date: '2025-07-25 17:41:45'
          reason: Config update
          rev_id: startup
          state_controls:
            check-health: skip
            reload: skip
          type: null
          user: root
        message: Config update by root
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
    msg: OK (3422 bytes)
    redirected: false
    server: nginx
    status: 200
    strict_transport_security: max-age=31536000; includeSubDomains
    url: https://127.0.0.1:8765/nvue_v1/revision
ok: [spine01] =>
  apioutput:
    changed: false
    connection: close
    content_length: '3422'
    content_type: application/json
    cookies: {}
    cookies_string: ''
    date: Fri, 25 Jul 2025 18:03:58 GMT
    elapsed: 0
    failed: false
    json:
      '1':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_1_apply_1
          date: '2025-05-01 18:17:56'
          reason: Config update
          rev_id: '1'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '2':
        additional-data:
          parent-revision-id: '1'
        last-apply:
          apply-id: rev_2_apply_1
          date: '2025-05-01 18:21:54'
          reason: Config update
          rev_id: '2'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '3':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_3_apply_1
          date: '2025-05-01 18:28:05'
          reason: Config update
          rev_id: '3'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '4':
        additional-data:
          parent-revision-id: '3'
        last-apply:
          apply-id: rev_4_apply_1
          date: '2025-05-01 18:29:37'
          reason: Config update
          rev_id: '4'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      '5':
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_5_apply_1
          date: '2025-07-25 17:42:04'
          reason: Config update
          rev_id: '5'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
      applied:
        additional-data:
          parent-revision-id: startup
        last-apply:
          apply-id: rev_5_apply_1
          date: '2025-07-25 17:42:04'
          reason: Config update
          rev_id: '5'
          state_controls: {}
          type: CLI
          user: root
        message: 'Password sync for user: cumulus'
        state: applied
        transition:
          issue: {}
          progress: ''
      empty:
        additional-data:
          parent-revision-id: ''
        state: inactive
        transition:
          issue: {}
          progress: ''
      startup:
        additional-data:
          parent-revision-id: ''
        last-apply:
          apply-id: rev_startup_apply_3
          date: '2025-07-25 17:41:45'
          reason: Config update
          rev_id: startup
          state_controls:
            check-health: skip
            reload: skip
          type: null
          user: root
        message: Config update by root
        state: applied_and_saved
        transition:
          issue: {}
          progress: ''
    msg: OK (3422 bytes)
    redirected: false
    server: nginx
    status: 200
    strict_transport_security: max-age=31536000; includeSubDomains
    url: https://127.0.0.1:8765/nvue_v1/revision

PLAY RECAP ***********************************************************************************************************
leaf01                     : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
leaf02                     : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
spine01                    : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Friday 25 July 2025  18:03:59 +0000 (0:00:00.448)       0:00:04.676 ***********
===============================================================================
Gathering Facts ----------------------------------------------------------------------------------------------- 2.79s
Test API Connectivity ----------------------------------------------------------------------------------------- 1.41s
debug --------------------------------------------------------------------------------------------------------- 0.45s
```

<!-- AIR:page -->

### Running your first NVUE API Call

You can use any tool that can run API calls. In this workshop, the sample implementation uses curl. First, SSH into leaf01 followed by running the curl call:
```bash
ubuntu@oob-mgmt-server:~/workshop$ ssh cumulus@leaf01
Linux leaf01 5.10.0-cl-1-amd64 #1 SMP Debian 5.10.189-1+cl5.7.0u10 (2023-11-15) x86_64

Welcome to NVIDIA Cumulus VX (TM)

NVIDIA Cumulus VX (TM) is a community supported virtual appliance designed
for experiencing, testing and prototyping NVIDIA Cumulus' latest technology.
For any questions or technical support, visit our community site at:
https://www.nvidia.com/en-us/support

The registered trademark Linux (R) is used pursuant to a sublicense from LMI,
the exclusive licensee of Linus Torvalds, owner of the mark on a world-wide
basis.
cumulus@leaf01:mgmt:~$ curl -k -u cumulus:Cumu1usLinux! 'https://127.0.0.1:8765/nvue_v1/interface/eth0'
{
  "ifindex": 2,
  "ip": {
    "address": {
      "192.168.200.5/24": {},
      "fe80::4ab0:2dff:fe1d:de32/64": {}
    },
    "vrf": "mgmt"
  },
  "link": {
    "admin-status": "up",
    "auto-negotiate": "off",
    "duplex": "full",
    "flag": {
      "broadcast": {},
      "lower-up": {},
      "multicast": {},
      "up": {}
    },
    "mac-address": "48:b0:2d:1d:de:32",
    "mtu": 1500,
    "oper-status": "up",
    "oper-status-last-change": "2025/07/25 17:41:48.575",
    "protodown": "disabled",
    "speed": "1G",
    "state": {
      "up": {}
    },
    "stats": {
      "carrier-down-count": 1,
      "carrier-transitions": 2,
      "carrier-up-count": 1,
      "in-bytes": 2898739,
      "in-drops": 0,
      "in-errors": 0,
      "in-pkts": 4925,
      "out-bytes": 1489596,
      "out-drops": 0,
      "out-errors": 0,
      "out-pkts": 3742
    }
  },
  "lldp": {
    "application-tlv": {},
    "dcbx-ets-config-tlv": "off",
    "dcbx-ets-recomm-tlv": "off",
    "dcbx-pfc-tlv": "off",
    "neighbor": {
      "oob-mgmt-switch": {
        "age": "1736",
        "bridge": {
          "vlan": {}
        },
        "chassis": {
          "capability": {
            "is-bridge": {},
            "is-router": {}
          },
          "chassis-id": "48:b0:2d:40:58:f8",
          "management-address-ipv4": "192.168.200.2",
          "management-address-ipv6": "fe80::4ab0:2dff:fe00:1",
          "system-description": "Cumulus Linux version 5.5.1 running on QEMU Standard PC (i440FX + PIIX, 1996)",
          "system-name": "oob-mgmt-switch"
        },
        "lldp-med": {
          "capability": {
            "capabilities": {},
            "inventory": {},
            "location": {},
            "mdi-pd": {},
            "mdi-pse": {},
            "policy": {}
          },
          "device-type": "Network Connectivity Device",
          "inventory": {}
        },
        "port": {
          "description": "swp4",
          "name": "swp4",
          "pmd-autoneg": {
            "advertised": {},
            "autoneg": {},
            "mau-oper-type": "1000BaseTFD - Four-pair Category 5 UTP, full duplex mode"
          },
          "ttl": 120,
          "type": "ifname"
        }
      }
    },
    "state": "enabled"
  },
  "parent": "mgmt",
  "ptp": {
    "enable": "off"
  },
  "type": "eth"
}
cumulus@leaf01:mgmt:~$ exit
logout
Connection to leaf01 closed.
ubuntu@oob-mgmt-server:~/workshop$
```
<!-- AIR:page -->

## Sample playbooks
1. The `gather-config.yml` uses the high-level `api` module to fetch the root configuration and the object-level `interface` module to fetch interface configuration.
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook playbooks/gather-config.yml -i hosts

PLAY [NVUE API] ******************************************************************************************************

TASK [Get the current config] ****************************************************************************************
Friday 25 July 2025  18:12:10 +0000 (0:00:00.036)       0:00:00.037 ***********
ok: [leaf01]

TASK [Print current config] ******************************************************************************************
Friday 25 July 2025  18:12:11 +0000 (0:00:00.933)       0:00:00.970 ***********
ok: [leaf01] =>
  msg:
    changed: false
    failed: false
    message:
      acl:
        acl-default-dos:
          rule:
            '100':
              action:
                recent: {}
              match:
                ip:
                  connection-state:
                    new: {}
                  recent-list:
                    action: set
                    name: acl_test
                  tcp:
                    dest-port:
                      '22': {}
            '110':
              action:
                deny: {}
              match:
                ip:
                  connection-state:
                    new: {}
                  recent-list:
                    action: update
                    hit-count: 100
                    name: acl_test
                    update-interval: 60
                  tcp:
                    dest-port:
                      '22': {}
            '120':
              action:
                deny: {}
              match:
                ip:
                  hashlimit:
                    burst: 2
                    expire: 30000
                    mode: src-ip
                    name: TCPRST
                    rate-above: 5/min
                    source-mask: 32
                  protocol: tcp
                  tcp:
                    flags:
                      rst: {}
                    mask:
                      rst: {}
            '130':
              action:
                deny: {}
              match:
                ip:
                  connection-state:
                    new: {}
                  hashlimit:
                    burst: 30
                    expire: 30000
                    mode: src-ip
                    name: TCPGENERAL
                    rate-above: 50/second
                    source-mask: 32
                  protocol: tcp
            '30':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    related: {}
                  protocol: tcp
            '40':
              action:
                deny: {}
              match:
                ip:
                  connection-state:
                    new: {}
                  protocol: tcp
                  tcp:
                    flags:
                      ack: {}
                    mask:
                      ack: {}
                      fin: {}
                      rst: {}
                      syn: {}
            '50':
              action:
                deny: {}
              match:
                ip:
                  fragment: {}
            '60':
              action:
                deny: {}
              match:
                ip:
                  protocol: tcp
                  tcp:
                    flags:
                      all: {}
                    mask:
                      all: {}
            '70':
              action:
                deny: {}
              match:
                ip:
                  protocol: tcp
                  tcp:
                    flags:
                      none: {}
                    mask:
                      all: {}
            '80':
              action:
                deny: {}
              match:
                ip:
                  connection-state:
                    invalid: {}
                  protocol: tcp
            '90':
              action:
                deny: {}
              match:
                ip:
                  connection-state:
                    new: {}
                  protocol: tcp
                  tcp:
                    all-mss-except: 536-65535
          type: ipv4
        acl-default-whitelist:
          rule:
            '10':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      bgp: {}
            '100':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      bfd: {}
            '105':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      bfd-multihop: {}
            '110':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      '4789': {}
            '115':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      '319': {}
            '120':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      '320': {}
            '125':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      '9339': {}
            '130':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      '31980': {}
                      '31982': {}
            '135':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      '639': {}
            '140':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    source-port:
                      '53': {}
            '145':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      '9999': {}
            '15':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      ldap: {}
            '150':
              action:
                permit: {}
              match:
                ip:
                  protocol: ospf
            '155':
              action:
                permit: {}
              match:
                ip:
                  protocol: pim
            '160':
              action:
                permit: {}
              match:
                ip:
                  protocol: vrrp
            '165':
              action:
                permit: {}
              match:
                ip:
                  protocol: igmp
            '170':
              action:
                permit: {}
              match:
                ip:
                  protocol: icmp
            '175':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      clag: {}
            '180':
              action:
                permit: {}
              match:
                ip:
                  protocol: 47
            '20':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      '8765': {}
            '25':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      https: {}
            '30':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      clag: {}
            '35':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    source-port:
                      '49': {}
            '40':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      dhcp-client: {}
            '45':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      dhcp-server: {}
            '5':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: tcp
                  tcp:
                    dest-port:
                      ssh: {}
            '50':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      ntp: {}
            '55':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      '323': {}
            '60':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      snmp: {}
            '65':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      tftp: {}
            '70':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      ldap: {}
            '75':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    source-port:
                      '1812': {}
            '80':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    source-port:
                      '1813': {}
            '85':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      '6343': {}
            '90':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      '6344': {}
            '95':
              action:
                permit: {}
              match:
                ip:
                  connection-state:
                    established: {}
                    new: {}
                  protocol: udp
                  udp:
                    dest-port:
                      '514': {}
            '9999':
              action:
                log:
                  level: 5
                  log-prefix: 'IPTables-Dropped-<Domain>:'
                  rate: 1
              match: {}
          type: ipv4
      bridge:
        domain:
          br_default:
            ageing: 1800
            encap: 802.1Q
            mac-address: auto
            multicast:
              snooping:
                enable: 'off'
            stp:
              force-protocol-version: rstp
              mode: rstp
              priority: 32768
              state:
                up: {}
              vlan: {}
            type: vlan-aware
            untagged: 1
            vlan:
              '1':
                multicast:
                  snooping:
                    querier:
                      source-ip: 0.0.0.0
                ptp:
                  enable: 'off'
                vni: {}
            vlan-vni-offset: 0
      evpn:
        enable: 'off'
      header:
        model: vx
        nvue-api-version: nvue_v1
        rev-id: 1.0
        version: Cumulus Linux 5.13.0
      interface:
        eth0:
          acl: {}
          ip:
            address:
              dhcp: {}
            gateway: {}
            ipv4:
              forward: 'off'
            ipv6:
              enable: 'on'
              forward: 'off'
            vrf: mgmt
          link:
            auto-negotiate: 'on'
            duplex: full
            fec: auto
            mtu: 9216
            speed: auto
            state:
              up: {}
          neighbor:
            ipv4: {}
            ipv6: {}
          sflow:
            state: enabled
          type: eth
        lo:
          ip:
            address: {}
            igmp:
              enable: 'off'
            ipv4:
              forward: 'on'
            ipv6:
              enable: 'on'
              forward: 'on'
          neighbor:
            ipv4: {}
            ipv6: {}
          router:
            ospf:
              enable: 'off'
            ospf6:
              enable: 'off'
            pim:
              enable: 'off'
          sflow:
            state: enabled
          type: loopback
      maintenance:
        unit: {}
      mlag:
        enable: 'off'
      nve:
        vxlan:
          enable: 'off'
      platform:
        pulse-per-second:
          in:
            channel-index: 0
            logging-level: info
            pin-index: 0
            signal-polarity: rising-edge
            signal-width: 500000000
            state: disabled
            timestamp-correction: 0
          out:
            channel-index: 0
            frequency-adjustment: 1000000000
            phase-adjustment: 0
            pin-index: 1
            signal-width: 500000000
            state: disabled
      qos:
        advance-buffer-config:
          default-global:
            egress-lossy-buffer:
              multicast-switch-priority:
                '0':
                  service-pool: '0'
                '1':
                  service-pool: '0'
                '2':
                  service-pool: '0'
                '3':
                  service-pool: '0'
                '4':
                  service-pool: '0'
                '5':
                  service-pool: '0'
                '6':
                  service-pool: '0'
                '7':
                  service-pool: '0'
              traffic-class:
                '0':
                  service-pool: '0'
                '1':
                  service-pool: '0'
                '2':
                  service-pool: '0'
                '3':
                  service-pool: '0'
                '4':
                  service-pool: '0'
                '5':
                  service-pool: '0'
                '6':
                  service-pool: '0'
                '7':
                  service-pool: '0'
            egress-service-pool:
              '0':
                memory-percent: 100
                mode: dynamic
            ingress-lossy-buffer:
              priority-group:
                bulk:
                  service-pool: '0'
                  switch-priority:
                    '0': {}
                    '1': {}
                    '2': {}
                    '3': {}
                    '4': {}
                    '5': {}
                    '6': {}
                    '7': {}
            ingress-service-pool:
              '0':
                memory-percent: 100
                mode: dynamic
        congestion-control:
          default-global:
            traffic-class:
              '0':
                ecn: enable
                max-threshold: 1500000
                min-threshold: 150000
                probability: 100
                red: disable
        egress-queue-mapping:
          default-global:
            switch-priority:
              '0':
                traffic-class: 0
              '1':
                traffic-class: 1
              '2':
                traffic-class: 2
              '3':
                traffic-class: 3
              '4':
                traffic-class: 4
              '5':
                traffic-class: 5
              '6':
                traffic-class: 6
              '7':
                traffic-class: 7
        egress-scheduler:
          default-global:
            traffic-class:
              '0':
                bw-percent: 12
                mode: dwrr
              '1':
                bw-percent: 13
                mode: dwrr
              '2':
                bw-percent: 12
                mode: dwrr
              '3':
                bw-percent: 13
                mode: dwrr
              '4':
                bw-percent: 12
                mode: dwrr
              '5':
                bw-percent: 13
                mode: dwrr
              '6':
                bw-percent: 12
                mode: dwrr
              '7':
                bw-percent: 13
                mode: dwrr
        egress-shaper: {}
        link-pause: {}
        mapping:
          default-global:
            pcp:
              '0':
                switch-priority: 0
              '1':
                switch-priority: 1
              '2':
                switch-priority: 2
              '3':
                switch-priority: 3
              '4':
                switch-priority: 4
              '5':
                switch-priority: 5
              '6':
                switch-priority: 6
              '7':
                switch-priority: 7
            port-default-sp: 0
            trust: l2
        pfc: {}
        pfc-watchdog:
          polling-interval: 100
          robustness: 3
        remark:
          default-global: {}
        roce:
          enable: 'off'
        traffic-pool:
          default-lossy:
            memory-percent: 100
            switch-priority:
              '0': {}
              '1': {}
              '2': {}
              '3': {}
              '4': {}
              '5': {}
              '6': {}
              '7': {}
      router:
        adaptive-routing:
          enable: 'off'
        bgp:
          enable: 'off'
        igmp:
          enable: 'off'
        nexthop:
          group: {}
        ospf:
          enable: 'off'
        ospf6:
          enable: 'off'
        password-obfuscation: disabled
        pbr:
          enable: 'off'
        pim:
          enable: 'off'
        policy:
          as-path-list: {}
          community-list: {}
          ext-community-list: {}
          large-community-list: {}
          prefix-list: {}
          route-map: {}
        ptm:
          enable: 'off'
        vrr:
          enable: 'off'
        vrrp:
          enable: 'off'
      service:
        control: {}
        dhcp-relay: {}
        dhcp-relay6: {}
        dhcp-server: {}
        dhcp-server6: {}
        dns: {}
        lldp:
          application-tlv: {}
          dot1-tlv: 'off'
          lldp-med-inventory-tlv: 'off'
          mode: default
          state: enabled
          tx-hold-multiplier: 4
          tx-interval: 30
        ntp:
          mgmt:
            listen: eth0
            pool: {}
            server:
              0.cumulusnetworks.pool.ntp.org:
                iburst: 'on'
              1.cumulusnetworks.pool.ntp.org:
                iburst: 'on'
              2.cumulusnetworks.pool.ntp.org:
                iburst: 'on'
              3.cumulusnetworks.pool.ntp.org:
                iburst: 'on'
        ptp:
          '1':
            acceptable-master: {}
            domain: 0
            enable: 'off'
            ignore-source-id: 'off'
            ip-dscp: 46
            ipv6-scope: global
            logging-level: info
            monitor:
              max-offset-threshold: 50
              max-timestamp-entries: 100
              max-violation-log-entries: 4
              max-violation-log-sets: 2
              min-offset-threshold: -50
              path-delay-threshold: 200
              violation-log-interval: 1
            priority1: 128
            priority2: 128
            profile:
              default-1588:
                announce-interval: 1
                announce-timeout: 3
                delay-mechanism: end-to-end
                delay-req-interval: 0
                domain: 0
                priority1: 128
                priority2: 128
                profile-type: ieee-1588
                sync-interval: 0
                transport: ipv4
                two-step: 'on'
              default-itu-8275-1:
                announce-interval: -3
                announce-timeout: 3
                clock-local-priority: 128
                delay-mechanism: end-to-end
                delay-req-interval: -4
                domain: 24
                local-priority: 128
                priority1: 128
                priority2: 128
                profile-type: itu-g-8275-1
                sync-interval: -4
                transport: '802.3'
                two-step: 'on'
              default-itu-8275-2:
                announce-interval: 0
                announce-timeout: 3
                clock-local-priority: 128
                delay-mechanism: end-to-end
                delay-req-interval: -6
                domain: 44
                local-priority: 128
                priority1: 128
                priority2: 128
                profile-type: itu-g-8275-2
                sync-interval: -6
                transport: ipv4
                two-step: 'on'
            servo: auto
            two-step: 'on'
            unicast-master: {}
            utc-offset: disabled
      system:
        aaa:
          authentication-order: {}
          class:
            nvapply:
              action: allow
              command-path:
                /:
                  permission: all
            nvshow:
              action: allow
              command-path:
                /:
                  permission: ro
            sudo:
              action: allow
              command-path:
                /:
                  permission: all
          ldap:
            base-dn: ou=users,dc=example,dc=com
            bind-dn: ''
            port: 389
            referrals: 'off'
            scope: sub
            server: {}
            ssl:
              cert-verify: enabled
              crl-file: none
              mode: none
              port: 636
              tls-ciphers: all
            timeout-bind: 5
            timeout-search: 5
            version: 3
            vrf: mgmt
          radius:
            accounting:
              send-records: all
              state: disabled
            debug: disabled
            port: 1812
            privilege-level: 15
            require-message-authenticator: disabled
            retransmit: 0
            server: {}
            timeout: 5
            vrf: mgmt
          role:
            nvue-admin:
              class:
                nvapply: {}
            nvue-monitor:
              class:
                nvshow: {}
            system-admin:
              class:
                nvapply: {}
                sudo: {}
          tacacs:
            accounting:
              send-records: all
              state: disabled
            authentication:
              mode: pap
              per-user-homedir: 'off'
            authorization: {}
            debug-level: 0
            exclude-user: {}
            port: 49
            server: {}
            timeout: 5
            vrf: mgmt
          user:
            cumulus:
              full-name: cumulus,,,
              hashed-password: '*'
              role: system-admin
              spiffe-id: {}
              ssh:
                authorized-key: {}
                cert-auth:
                  principals: {}
                  state: disabled
              state: enabled
        acl:
          mode: atomic
        api:
          certificate: self-signed
          listening-address: {}
          port: 8765
          state: enabled
        cli:
          pagination:
            pager: less
            state: disabled
        config:
          apply:
            ignore: {}
            overwrite: all
          auto-save:
            state: enabled
          snippet: {}
        control-plane:
          acl:
            acl-default-dos:
              inbound: {}
            acl-default-whitelist:
              inbound: {}
          policer:
            acl-log:
              burst: 100
              rate: 100
              state: 'on'
            arp:
              burst: 800
              rate: 800
              state: 'on'
            bfd:
              burst: 2000
              rate: 2000
              state: 'on'
            bgp:
              burst: 2000
              rate: 2000
              state: 'on'
            catch-all:
              burst: 100
              rate: 100
              state: 'on'
            clag:
              burst: 2000
              rate: 2000
              state: 'on'
            dhcp:
              burst: 2000
              rate: 2000
              state: 'on'
            eapol:
              burst: 2000
              rate: 2000
              state: 'on'
            icmp-def:
              burst: 40
              rate: 100
              state: 'on'
            icmp6-def-mld:
              burst: 100
              rate: 300
              state: 'on'
            icmp6-neigh:
              burst: 500
              rate: 500
              state: 'on'
            igmp:
              burst: 1000
              rate: 1000
              state: 'on'
            ip2me:
              burst: 1000
              rate: 1000
              state: 'on'
            l3-local:
              burst: 100
              rate: 400
              state: 'on'
            lacp:
              burst: 2000
              rate: 2000
              state: 'on'
            lldp-ptp:
              burst: 2500
              rate: 2500
              state: 'on'
            nat:
              burst: 200
              rate: 200
              state: 'on'
            pim-ospf-rip:
              burst: 2000
              rate: 2000
              state: 'on'
            rpvst:
              burst: 2000
              rate: 2000
              state: 'on'
            sflow:
              burst: 1000
              rate: 1000
              state: 'on'
            span-cpu:
              burst: 100
              rate: 100
              state: 'on'
            ssh:
              burst: 1000
              rate: 1000
              state: 'on'
            stp:
              burst: 2000
              rate: 2000
              state: 'on'
            unknown-ipmc:
              burst: 1000
              rate: 1000
              state: 'on'
          trap: {}
        counter:
          polling-interval:
            logical-interface: 5
            physical-interface: 2
          rates:
            load-interval: 60
        dot1x:
          dynamic-vlan: disabled
          max-stations: 6
          radius:
            server: {}
          reauth-timeout-ignore: 'no'
          reauthentication-interval: 0
        forwarding:
          ecmp-hash:
            destination-ip: 'on'
            destination-port: 'on'
            gtp-teid: 'off'
            ingress-interface: 'off'
            inner-destination-ip: 'off'
            inner-destination-port: 'off'
            inner-ip-protocol: 'off'
            inner-ipv6-label: 'off'
            inner-source-ip: 'off'
            inner-source-port: 'off'
            ip-protocol: 'on'
            ipv6-label: 'on'
            source-ip: 'on'
            source-port: 'on'
          ecmp-weight-normalisation:
            max-hw-weight: 32
            mode: enabled
          host-route-preference: route
          lag-hash:
            destination-ip: 'on'
            destination-mac: 'on'
            destination-port: 'on'
            ether-type: 'on'
            gtp-teid: 'off'
            ip-protocol: 'on'
            source-ip: 'on'
            source-mac: 'on'
            source-port: 'on'
            vlan: 'on'
          programming:
            log-level: info
        global:
          anycast-id: none
          anycast-mac: none
          arp:
            base-reachable-time: auto
          fabric-id: 1
          fabric-mac: none
          nd:
            base-reachable-time: auto
          reserved:
            routing-table:
              pbr:
                begin: 10000
                end: 4294966272
            vlan:
              internal:
                range: 3725-3999
              l3-vni-vlan:
                begin: 4000
                end: 4064
          system-mac: auto
        gnmi-server:
          certificate: self-signed
          listening-address: {}
          port: 9339
          state: disabled
        grpc-tunnel:
          server: {}
        hostname: cumulus
        link:
          flap-protection:
            interval: 10
            threshold: 5
        log:
          component: {}
        message:
          post-login: |-
            Welcome to NVIDIA Cumulus (R) Linux (R)
            For support and online technical documentation, visit https://www.nvidia.com/en-us/support
            The registered trademark Linux (R) is used pursuant to a sublicense from LMI, the exclusive licensee of Linus Torvalds, owner of the mark on a world-wide basis.
          pre-login: Welcome to NVIDIA Cumulus (R) Linux (R)
        packages:
          repository: {}
          use-vrf: mgmt
        port-mirror:
          session: {}
        reboot:
          mode: cold
        security:
          encryption:
            db:
              state: enabled
          password-hardening:
            digits-class: enabled
            expiration: 180
            expiration-warning: 15
            history-cnt: 10
            len-min: 8
            lower-class: enabled
            reject-user-passw-match: enabled
            special-class: enabled
            state: enabled
            upper-class: enabled
        sflow:
          agent:
            interface: eth0
          collector: {}
          dropmon: {}
          sampling-rate:
            default: 400
            speed-100g: 100000
            speed-100m: 100
            speed-10g: 10000
            speed-1g: 1000
            speed-200g: 200000
            speed-25g: 25000
            speed-400g: 400000
            speed-40g: 40000
            speed-50g: 50000
            speed-800g: 800000
          state: disabled
        snmp-server:
          state: disabled
        ssh-server:
          allow-users: {}
          authentication-retries: 6
          deny-users: {}
          inactive-timeout: 15
          login-record-period: 1
          login-timeout: 120
          max-sessions-per-connection: 10
          max-unauthenticated:
            session-count: 100
            throttle-percent: 30
            throttle-start: 10
          permit-root-login: prohibit-password
          pka-only: disabled
          port:
            '22': {}
          state: enabled
          strict: enabled
          trusted-ca-keys: {}
          vrf: {}
        synce:
          enable: 'off'
        syslog: {}
        telemetry:
          adaptive-routing-stats:
            export:
              state: disabled
            sample-interval: 1
          buffer-stats:
            export:
              state: disabled
            sample-interval: 1
          control-plane-stats:
            export:
              state: disabled
            sample-interval: 1
          enable: 'off'
          export:
            otlp:
              grpc:
                destination: {}
                insecure: disabled
                port: 4317
              state: disabled
            vrf: default
          hft:
            profile:
              standard:
                counter:
                  rx-byte: {}
                  tc-occupancy: {}
                  tx-byte: {}
                sample-interval: 5000
                traffic-class:
                  '3': {}
          histogram:
            counter:
              bin-min-boundary: 100000
              histogram-size: 10000000
              sample-interval: 1024
            egress-buffer:
              bin-min-boundary: 960
              histogram-size: 12288
              sample-interval: 1024
            export:
              state: disabled
            ingress-buffer:
              bin-min-boundary: 960
              histogram-size: 12288
              sample-interval: 1024
            latency:
              bin-min-boundary: 320
              histogram-size: 5440
            temporality: delta
          interface-stats:
            class:
              phy:
                state: disabled
            egress-buffer:
              traffic-class: {}
            export:
              state: disabled
            ingress-buffer:
              priority-group: {}
            sample-interval: 1
            switch-priority: {}
          label: {}
          lldp:
            export:
              state: disabled
            sample-interval: 5
          platform-stats:
            class:
              cpu:
                sample-interval: 60
                state: enabled
              disk:
                sample-interval: 60
                state: enabled
              environment-sensor:
                sample-interval: 60
                state: enabled
              file-system:
                sample-interval: 60
                state: enabled
              memory:
                sample-interval: 60
                state: enabled
              transceiver-info:
                sample-interval: 60
                state: enabled
            export:
              sample-interval: 60
              state: disabled
          router:
            bgp:
              export:
                state: disabled
            export:
              state: disabled
            rib:
              export:
                state: disabled
            sample-interval: 30
            vrf: {}
          snapshot:
            port-group: {}
          snapshot-file:
            count: 64
            name: /var/run/cumulus/histogram_stats
          snapshot-interval: 1
          software-stats:
            systemd:
              active-profile: default
              export:
                state: disabled
              process-level: disabled
              sample-interval: 60
              unit-profile:
                default:
                  unit:
                    asic-monitor.service: {}
                    frr.service: {}
                    hostapd.service: {}
                    hw-management-sync.service: {}
                    netq-agent.service: {}
                    netqd.service: {}
                    nginx.service: {}
                    ntpsec.service: {}
                    nv-telemetry.service: {}
                    nvued.service: {}
                    prometheus-node-exporter.service: {}
                    prometheus-sdk-stats.service: {}
                    ptp4l.service: {}
                    snmpd.service: {}
                    switchd.service: {}
                    sx_sdk.service: {}
                    wd_keepalive.service: {}
          stats-group: {}
        wjh:
          channel:
            forwarding:
              trigger:
                l2: {}
                l3: {}
                tunnel: {}
          enable: 'on'
      vrf:
        default:
          evpn:
            enable: 'off'
          ptp:
            enable: 'on'
          router:
            bgp:
              enable: 'off'
            nexthop-tracking: {}
            ospf:
              enable: 'off'
            ospf6:
              enable: 'off'
            pim:
              enable: 'off'
            rib: {}
            static: {}
          table: auto
        mgmt:
          evpn:
            enable: 'off'
          loopback:
            ip:
              address:
                127.0.0.1/8: {}
                127.0.1.1/8: {}
                ::1/128: {}
          ptp:
            enable: 'on'
          router:
            bgp:
              enable: 'off'
            nexthop-tracking: {}
            ospf:
              enable: 'off'
            ospf6:
              enable: 'off'
            rib: {}
            static: {}
          table: auto

TASK [Get the current interface config] ******************************************************************************
Friday 25 July 2025  18:12:12 +0000 (0:00:00.609)       0:00:01.579 ***********
ok: [leaf01]

TASK [Print current interface] ***************************************************************************************
Friday 25 July 2025  18:12:13 +0000 (0:00:00.875)       0:00:02.454 ***********
ok: [leaf01] =>
  msg:
    changed: false
    failed: false
    message:
      eth0:
        acl: {}
        ip:
          address:
            dhcp: {}
          gateway: {}
          ipv4:
            forward: 'off'
          ipv6:
            enable: 'on'
            forward: 'off'
          vrf: mgmt
        link:
          auto-negotiate: 'on'
          duplex: full
          fec: auto
          mtu: 9216
          speed: auto
          state:
            up: {}
        neighbor:
          ipv4: {}
          ipv6: {}
        sflow:
          state: enabled
        type: eth
      lo:
        ip:
          address: {}
          igmp:
            enable: 'off'
          ipv4:
            forward: 'on'
          ipv6:
            enable: 'on'
            forward: 'on'
        neighbor:
          ipv4: {}
          ipv6: {}
        router:
          ospf:
            enable: 'off'
          ospf6:
            enable: 'off'
          pim:
            enable: 'off'
        sflow:
          state: enabled
        type: loopback

PLAY RECAP ***********************************************************************************************************
leaf01                     : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Friday 25 July 2025  18:12:13 +0000 (0:00:00.563)       0:00:03.017 ***********
===============================================================================
Get the current config ---------------------------------------------------------------------------------------- 0.93s
Get the current interface config ------------------------------------------------------------------------------ 0.88s
Print current config ------------------------------------------------------------------------------------------ 0.61s
Print current interface --------------------------------------------------------------------------------------- 0.56s
```
2. The `api.yml` uses the high-level `api` module to setup a pre-login message on `leaf01`.
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook -v playbooks/api.yml -i hosts
```
3. The `interface.yml` uses the object-level `interface` module to setup interfaces on `leaf01`.
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook -v playbooks/interface.yml -i hosts
```
4. The `bridge.yml` uses the object-level `bridge` module to setup bridge domain `br_default` on `leaf01`.
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook -v playbooks/bridge.yml -i hosts
```
<!-- AIR:page -->

### BGP and MLAG
1. Clear the configuration on the switches to avoid any MLAG configuration inconsistencies:
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook -v playbooks/clean-switches.yml -i hosts
```
2. To setup MLAG between the 2 leaf switches, you can use the playbooks in the `playbooks/MLAG/` directory:
```bash
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook -v playbooks/MLAG/mlag-role-leaf.yml -i inventories/mlag-bgp/hosts
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook -v playbooks/MLAG/mlag-role-spine.yml -i inventories/mlag-bgp/hosts
```
3. Verify MLAG operational state on switch `leaf01`:
```bash
ubuntu@oob-mgmt-server:~/workshop$ ssh cumulus@leaf01
cumulus@leaf01:mgmt:~$ nv show mlag
                operational                applied            pending
--------------  -------------------------  -----------------  -------
enable          on                         on                 off
mac-address     44:38:39:be:ef:aa          44:38:39:BE:EF:AA
peer-ip         fe80::4ab0:2dff:fe99:9e83  linklocal
priority        1000                       1000
init-delay      100                        100
debug           off                        off
[backup]        10.10.10.2                 10.10.10.2
peer-priority   1000
backup-active   False
local-id        48:b0:2d:c9:dd:8c
peer-id         48:b0:2d:99:9e:83
local-role      secondary
peer-role       primary
peer-interface  peerlink.4094
peer-alive      True
backup-reason
```

Verify MLAG interfaces state:
```bash
cumulus@leaf01:mgmt:~$ clagctl
The peer is alive
     Our Priority, ID, and Role: 1000 48:b0:2d:c9:dd:8c secondary
    Peer Priority, ID, and Role: 1000 48:b0:2d:99:9e:83 primary
          Peer Interface and IP: peerlink.4094 fe80::4ab0:2dff:fe99:9e83 (linklocal)
                      Backup IP: 10.10.10.2 (active)
                     System MAC: 44:38:39:be:ef:aa

CLAG Interfaces
Our Interface      Peer Interface     CLAG Id   Conflicts              Proto-Down Reason
----------------   ----------------   -------   --------------------   -----------------
           bond1   -                  1         -                      -
```
Verify that no configuration conflicts exist between the two MLAG peers:
```bash
cumulus@leaf01:mgmt:~$ nv show mlag consistency-checker global
Parameter               LocalValue                 PeerValue                  Conflict  Summary
----------------------  -------------------------  -------------------------  --------  -------
anycast-ip              -                          -                          -
bridge-priority         32768                      32768                      -
bridge-stp-mode         rstp                       rstp                       -
bridge-stp-state        on                         on                         -
bridge-type             vlan-aware                 vlan-aware                 -
clag-pkg-version        1.6.0-cl5.13.0u3           1.6.0-cl5.13.0u3           -
clag-protocol-version   1.8.0                      1.8.0                      -
peer-ip                 fe80::4ab0:2dff:fe99:9e83  fe80::4ab0:2dff:fe99:9e83  -
peerlink-bridge-member  Yes                        Yes                        -
peerlink-mtu            9216                       9216                       -
peerlink-native-vlan    1                          1                          -
peerlink-vlans          1, 10                      1, 10                      -
redirect2-enable        yes                        yes                        -
system-mac              44:38:39:be:ef:aa          44:38:39:be:ef:aa          -
```
```bash
cumulus@leaf01:mgmt:~$  nv show interface --view=mlag-cc
Interface  Parameter         LocalValue         PeerValue          Conflict
---------  ----------------  -----------------  -----------------  --------
bond1      clag-id           1                  1                  -
           lacp-partner-mac  00:00:00:00:00:00  00:00:00:00:00:00  -
           lacp-actor-mac    44:38:39:be:ef:aa  44:38:39:be:ef:aa  -
           vlan-id           1, 10              1, 10              -
           native-vlan       1                  1                  -
           master            br_default         NOT-SYNCED         -
           mtu               9216               9216               -
           bridge-learning   yes                yes                -
           bpdu-guard        off                off                -
           restricted-role   no                 no                 -
```
On any MLAG configuration change, Cumulus Linux automatically validates the corresponding parameters on both MLAG peers and takes action based on the type of conflict it sees. For every conflict, the `/var/log/clagd.log` file records a log message. For more information about MLAG consistency-checker and other MLAG validations, check out the [MLAG Troubleshooting](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-57/Layer-2/Multi-Chassis-Link-Aggregation-MLAG/#troubleshooting) section in Cumulus Linux documentation.

4. To setup BGP, you can use the playbooks in the `playbooks/BGP/` directory:
```bash
cumulus@leaf01:mgmt:~$ exit
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook -v playbooks/BGP/bgp-role-leaf.yml -i inventories/mlag-bgp/hosts
ubuntu@oob-mgmt-server:~/workshop$ ansible-playbook -v playbooks/BGP/bgp-role-spine.yml -i inventories/mlag-bgp/hosts
```
5. Verify BGP peerings on switch `leaf01`:
```bash
ubuntu@oob-mgmt-server:~/workshop$ ssh cumulus@leaf01
cumulus@leaf01:mgmt:~$ sudo vtysh

Hello, this is FRRouting (version 8.4.3).
Copyright 1996-2005 Kunihiro Ishiguro, et al.

leaf01# show ip bgp summary

IPv4 Unicast Summary (VRF default):
BGP router identifier 10.10.10.1, local AS number 65101 vrf-id 0
BGP table version 4
RIB entries 7, using 1568 bytes of memory
Peers 2, using 40 KiB of memory

Neighbor        V         AS   MsgRcvd   MsgSent   TblVer  InQ OutQ  Up/Down State/PfxRcd   PfxSnt Desc
spine01(swp51)  4      65199        64        65        0    0    0 00:02:53            3        4 N/A
swp52           4          0         0         0        0    0    0    never         Idle        0 N/A

Total number of neighbors 2

leaf01# show ip route
Codes: K - kernel route, C - connected, S - static, R - RIP,
       O - OSPF, I - IS-IS, B - BGP, E - EIGRP, N - NHRP,
       T - Table, A - Babel, D - SHARP, F - PBR, f - OpenFabric,
       Z - FRR,
       > - selected route, * - FIB route, q - queued, r - rejected, b - backup
       t - trapped, o - offload failure

C>* 10.1.10.0/24 is directly connected, vlan10, 00:04:14
C>* 10.10.10.1/32 is directly connected, lo, 00:04:14
B>* 10.10.10.2/32 [20/0] via fe80::4ab0:2dff:fe3e:f0d8, swp51, weight 1, 00:03:39
B>* 10.10.10.101/32 [20/0] via fe80::4ab0:2dff:fe3e:f0d8, swp51, weight 1, 00:03:39

cumulus@leaf01:mgmt:~$ nv show vrf default router bgp neighbor

AS - Remote Autonomous System, PeerEstablishedTime - Peer established time in
UTC format, UpTime - Last connection reset time in days,hours:min:sec, Afi-Safi
- Address family, PfxSent - Transmitted prefix counter, PfxRcvd - Recieved
prefix counter

Neighbor  AS     State        PeerEstablishedTime   UpTime   MsgRcvd  MsgSent  Afi-Safi      PfxSent  PfxRcvd
--------  -----  -----------  --------------------  -------  -------  -------  ------------  -------  -------
swp51     65199  established  2025-07-25T18:46:36Z  0:04:44  90       91       ipv4-unicast  4        3
swp52            idle                               0:04:44  0        0        ipv4-unicast  0        0
```
<!-- AIR:page -->
## Additional Resources
- [NVUE modules on Gitlab](https://gitlab.com/nvidia-networking/systems-engineering/nvue/-/tree/main/examples/playbooks)
- [NVUE modules on Galaxy](https://galaxy.ansible.com/nvidia/nvue)
- [NVUE modules on Automation Hub](https://console.redhat.com/ansible/automation-hub/repo/published/nvidia/nvue/)
- [Data Center Network Automation Quick Start Guide](https://docs.nvidia.com/networking-ethernet-software/guides/Data-Center-Network-Automation-Quick-Start-Guide/)
- [Production Ready Automation Guide](https://docs.nvidia.com/networking-ethernet-software/guides/production-ready-automation/)
- [Automating Data Center Networks with NVIDIA Cumulus Linux](https://developer.nvidia.com/blog/automating-data-center-networks-with-nvidia-cumulus-linux/)
- [Automating Data Center Networks with NVIDIA NVUE and Ansible](https://developer.nvidia.com/blog/automating-data-center-networks-with-nvidia-nvue-and-ansible/)
<!-- AIR:tour -->
