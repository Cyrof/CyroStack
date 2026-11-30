# K3s Cluster Maintenance

Ansible playbook for performing rolling operating system
and Kubernetes maintenance on the CyroStack K3s cluster.

## Features

- Full operating system package upgrades.
- Automatic reboot when required.
- Optional K3s version upgrades.
- Master-first maintenance.
- Sequential worker maintenance.
- Kubernetes node cordon and drain.
- SHA256 verification of K3s release binaries.
- Existing K3s binary backup.
- Post-maintenance service and node validation.
- Automatic termination on maintenance failure.

## Inventory

This playbook uses the existing global inventory:

    ansible/hosts

Required inventory groups:

- k3s_server
- k3s_agents

No additional inventory is required.

## Prerequisites

- Ansible installed on the management host.
- SSH connectivity to all targeted cluster nodes.
- Sudo privileges on all cluster nodes.
- Debian-based operating systems.
- Internet access to APT repositories.
- Internet access to GitHub for K3s upgrades.
- Standard K3s systemd installation.
- Healthy Kubernetes API and targeted nodes.
- Verified cluster and application backups.

## Execution Order

1. Validate all targeted nodes.
2. Perform maintenance on the master.
3. Validate master readiness.
4. Perform maintenance on each worker sequentially.
5. Validate and uncordon each worker before proceeding.

## Usage

Execute all commands from the repository root.

### Validate connectivity

```bash
ansible -i ansible/hosts \
  'k3s_server:k3s_agents' \
  -m ping
```

### Validate playbook syntax

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  --syntax-check
```

### List targeted hosts

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  --list-hosts
```

### Perform OS upgrade only

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml
```

### Perform OS upgrade with forced reboot

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  -e os_force_reboot=true
```

### Perform OS and K3s upgrade

Replace TARGET_VERSION with the desired K3s release.

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  -e perform_k3s_upgrade=true \
  -e k3s_target_version=TARGET_VERSION
```

### Perform K3s upgrade only

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  -e perform_os_upgrade=false \
  -e perform_k3s_upgrade=true \
  -e k3s_target_version=TARGET_VERSION
```

### Perform OS maintenance on master only

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  --limit k3s_server
```

### Perform OS maintenance on all workers

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  --limit k3s_agents
```

### Perform OS maintenance on a specific worker

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  --limit knode1
```

### Allow draining pods using emptyDir storage

```bash
ansible-playbook -i ansible/hosts \
  ansible/k3s-maintenance/playbook.yml \
  -e drain_delete_emptydir_data=true
```

WARNING: This may result in loss of temporary pod data.

### Sudo authentication

Append -K to any command if sudo requires a password.

## Configuration

Maintenance configuration is stored in:

    vars/main.yml

OS upgrades are enabled by default.

K3s upgrades are disabled by default and require an
explicit target version.

## K3s Upgrade Policy

- Upgrade the master before upgrading workers.
- Do not skip Kubernetes minor versions.
- Do not perform automatic downgrades.
- Review release notes before upgrading.
- Back up the K3s datastore and server token before upgrading.
- Back up application persistent data separately.

## Failure Handling

The playbook stops subsequent node maintenance if an
upgrade or validation task fails.

A failed worker may remain cordoned.

Inspect the affected node before returning it to service.

### Check node status

```bash
kubectl get nodes -o wide
```

### Check K3s server logs

```bash
sudo journalctl -u k3s -n 100 --no-pager
```

### Check K3s agent logs

```bash
sudo journalctl -u k3s-agent -n 100 --no-pager
```

### Return a recovered node to service

```bash
kubectl uncordon NODE_NAME
```

Previous K3s binaries are retained in:

    /var/backups/k3s/

A binary backup is not a substitute for a datastore backup.

## Limitations

This playbook assumes a standard single-server K3s cluster.

Temporary Kubernetes API downtime is expected during
master reboots and K3s service restarts.

Node readiness validation does not guarantee that every
application has recovered.

Application-level validation should be performed after
cluster maintenance.

The playbook is not intended for Ansible check-mode execution.
