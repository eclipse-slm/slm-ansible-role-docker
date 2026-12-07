Role Name
=========

Installs (`state: present`) or uninstalls (`state: absent`) Docker on Linux hosts and Docker Desktop on Windows 10.

Supported platforms
-------------------

The role is run with ansible-core 2.22 (execution environments of the Eclipse SLM capabilities), which requires
**Python 3.9 or newer on the target hosts**.

| Platform | Installation | Tested (molecule) |
|---|---|---|
| Ubuntu 22.04, 24.04 | Docker apt repository | Jenkins (`install-ubuntu2204/2404`, `uninstall-*`) |
| Debian 11, 12, 13 | Docker apt repository | Jenkins (`install-debian11/12/13`, `uninstall-*`) |
| CentOS Stream 9, 10 | Docker yum repository | Jenkins (`install-centos9/10`, `uninstall-*`) |
| Raspberry Pi OS 64-bit (bookworm, trixie) | Docker apt repository (Debian arm64, same path as Debian) | KubeVirt (`install-raspios-bookworm/trixie`), not in the `Jenkinsfile` |
| Raspberry Pi OS 32-bit (Raspbian, armhf) | convenience script `get.docker.com` (Docker's Raspbian repository; Docker Engine 28 is the last major version for it) | not tested |
| Windows 10 | Docker Desktop (WSL 2) | `install-win10-*` scenarios, not in the `Jenkinsfile` |

Raspbian is detected by `ID=raspbian` in `/etc/os-release` or `lsb_release -i` = `Raspbian`
(`tasks/helper/detect_raspbian.yml`); Ansible itself reports these hosts as distribution `Debian`. Ubuntu 18.04/20.04
and CentOS 7/8 ship Python < 3.9 and are no longer supported targets (the molecule scenarios and `tasks/prepare.yml` for
them are kept but not tested).

Requirements
------------

Any pre-requisites that may not be covered by Ansible itself or the role should be mentioned here. For instance, if the role uses the EC2 module, it may be a good idea to mention in this section that the boto package is required.

Role Variables
--------------

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role. Any variables that are read from other roles and/or the global scope (ie. hostvars, group vars, etc.) should be mentioned here as well.

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

License
-------

BSD

Author Information
------------------

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
