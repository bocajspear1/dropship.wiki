Welcome to the dropship wiki!

# Commander VM

Dropship needs to be able to access the other VMs it configures on the same network, thus it needs to be in its own VM. This VM is called the **commander** VM. Dropship is tested on an instance of Alpine Linux with a Python 3 venv.

## Commander Requirements

* Needs to have `ip_forward` enabled.
* Needs to have `sudo` installed with the following rules (replace `<DROPSHIP_USER>` with the user that will run Dropship):
```
<DROPSHIP_USER> ALL=(ALL) NOPASSWD: /usr/sbin/dnsmasq
<DROPSHIP_USER> ALL=(ALL) NOPASSWD: /sbin/ip
```
* Needs to have `dnsmasq` installed.
* Needs to have Python 3 installed with venv support. Run pip with `pip3 install -r requirements` to install the Python dependencies.

# General Design

## Modules

Modules consist of a Python class, Ansible task files, and templates.

> All Ansible files are expected to be a list of importable tasks using `include_tasks`