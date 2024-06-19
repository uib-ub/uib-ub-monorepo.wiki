# Ansible sets up MircoCeph 3-node cluster as storage for MicroK8s

In [microk8s-NREC-deployment](https://github.com/uib-ub/microk8s-NREC-deployment) repo, an Ansible role "microceph" is implemented to set up [Microceph](https://canonical-microceph.readthedocs-hosted.com/en/reef-stable/tutorial/multi-node/) cluster on 3 NREC instance nodes.

## "microceph" role 

In `microceph/defaults/main.yml`, the user can give a disk name, eg.:

```
disk: sdb
```

In `microceph/task/main.yml`, the user can see the main structure of the role with all runtime variables defined to run the role:

```
- include_tasks: setup-firewall-ports-microceph.yml
  when: configure_firewall_ports | default (false) | bool

- include_tasks: install-microceph.yml
  when: install_microceph | default (false) | bool

- include_tasks: setup-cluster.yml
  when: create_microceph_cluster | default (false) | bool
```

## Ansible inventory

Here is an example of Ansible inventory file to define a group of instances to set up microceph cluster, and this group is defined in `./inventory/hostfile`

```
[hono_api_prod]
hono-api-prod-01 ansible_host=xxx.xxx.xxx.xxx ansible_user=rocky
hono-api-prod-02 ansible_host=xxx.xxx.xxx.xxx ansible_user=rocky
hono-api-prod-03 ansible_host=xxx.xxx.xxx.xxx ansible_user=rocky
```

## Playbook `setup-microceph.yml`

The user of the role "microceph" can create a playbook, eg. `setup-microceph.yml` having:

```
- name: "Playbook for setting up microceph"
  hosts: "hono_api_{{ group }}"

  tasks:
    - import_role:
        name: "microceph"
```

# Run playbook and microceph role

We suggest running the playbook with the runtime options step by step, eg.
(note: the vault pass (file) "api" used to run the ansible playbook is stored as a repository variable (ANSIBLE_API_VAULTPASS) in Github [Settings](https://github.com/uib-ub/microk8s-NREC-deployment/settings/variables/actions) of [microk8s-NREC-deployment](https://github.com/uib-ub/microk8s-NREC-deployment) repo):

1. configure firewall ports for MicroCeph cluster

```
ansible-playbook setup-microceph.yml --vault-id ../secrets/api -e group=prod -i inventory/hostfile -e configure_firewall_ports=true
```

2. install MicroCeph on NREC instances

```
ansible-playbook setup-microceph.yml --vault-id ../secrets/api -e group=prod -i inventory/hostfile -e install_microceph=true
```

3. create MicroCeph cluster

```
ansible-playbook setup-microceph.yml --vault-id ../secrets/api -e group=prod -i inventory/hostfile -e create_microceph_cluster=true
```

# References

1. [MicroCeph Multi-node install](https://canonical-microceph.readthedocs-hosted.com/en/reef-stable/tutorial/multi-node/)