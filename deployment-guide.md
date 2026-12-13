# OpenStack 2026.2 (Kolla-Ansible) Deployment Guide & Runbook

**Date:** 2026-12-12  
**Cluster:** 3-Node OpenStack 2026.2 (Kolla-Ansible `23.0.0`, `ubuntu` containers) on ESXi + TrueNAS SCALE NFS  
**Management Subnet:** `172.31.0.0/24` (Gateway: `172.31.0.1`, MikroTik RouterOS)

---

## 1. Architecture & Inventory

| Role | Hostname | Mgmt IP (`ens192`) | External NIC (`ens224`) | Specs | OS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Controller / Network / Storage / Monitoring | `ctrl-01` | `172.31.0.15` | `UP`, no IPv4 | 4 vCPU, 16 GB RAM, 100 GB | Ubuntu 26.04.1 LTS |
| Compute 1 (Nested KVM) | `comp-01` | `172.31.0.18` | `UP`, no IPv4 | 8 vCPU, 16 GB RAM, 100 GB | Ubuntu 26.04.1 LTS |
| Compute 2 (Nested KVM) | `comp-02` | `172.31.0.19` | `UP`, no IPv4 | 8 vCPU, 16 GB RAM, 100 GB | Ubuntu 26.04.1 LTS |
| Internal VIP / Horizon | — | `172.31.0.10` | — | HAProxy + Keepalived | — |
| Storage (TrueNAS SCALE) | `truenas` | `172.31.0.9` | — | Pool `nvme` (~191 GiB free) | TrueNAS SCALE |

### IP Allocation (`172.31.0.0/24`)
- `172.31.0.1` — MikroTik gateway / DHCP server
- `172.31.0.9` — TrueNAS SCALE (static DHCP reservation)
- `172.31.0.10` — OpenStack `kolla_internal_vip_address` / Horizon (`http://172.31.0.10/`)
- `172.31.0.15`, `.18`, `.19` — `ctrl-01`, `comp-01`, `comp-02` (static DHCP reservations by `ens192` MAC)
- `172.31.0.100–172.31.0.159` — MikroTik dynamic DHCP pool
- `172.31.0.160–172.31.0.199` — OpenStack `public1` external flat network / floating IP pool

---

## 2. End-to-End Build Process

### Phase 1: ESXi Networking & VM Preparation
1. **ESXi `vSwitch0` Security:** Set **Promiscuous mode**, **MAC address changes**, and **Forged transmits** to **Accept** (required for Neutron virtual routers and floating IPs).
2. **Base VM & Cloning:** Built 3 Ubuntu 26.04.1 LTS VMs with hardware virtualization exposed (`vmx`/`svm` > 0, `/dev/kvm` present), 2× `vmxnet3` NICs (`ens192`, `ens224`), unique `/etc/machine-id`, and passwordless `sudo` for `ubuntu`.
3. **Networking & Host Config:**
   - Reserved static DHCP leases on MikroTik for `ens192` on all 3 nodes.
   - Configured `/etc/netplan/50-cloud-init.yaml` on all 3 nodes with `ens224` explicitly set to `dhcp4: false`, `dhcp6: false`, `optional: true`, and disabled cloud-init network management via `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` (`network: {config: disabled}`).
   - Populated `/etc/hosts` on all 3 nodes and set up key-based SSH from `ctrl-01` to `ctrl-01`, `comp-01`, and `comp-02`.
   - Installed base packages on all 3 nodes: `open-vm-tools`, `git`, `python3-pip`, `python3-venv`, `nfs-common`, `open-iscsi`.

### Phase 2: TrueNAS SCALE NFS Storage (`172.31.0.9`)
1. Created datasets under pool `nvme` (Generic preset):
   - `/mnt/nvme/openstack/glance`
   - `/mnt/nvme/openstack/cinder`
   - `/mnt/nvme/openstack/nova`
2. Exported all 3 datasets over NFS to `172.31.0.0/24` with **Maproot User = `root`** and **Maproot Group = `wheel`**.
3. Enabled the TrueNAS NFS service (**Running** + **Start Automatically**).
4. Verified exports from `ctrl-01` with `showmount -e 172.31.0.9`.
5. Mounted NFS shares persistently via `/etc/fstab` (`defaults,_netdev`):
   - `ctrl-01`: `172.31.0.9:/mnt/nvme/openstack/glance` → `/mnt/openstack/glance`
   - `comp-01` & `comp-02`: `172.31.0.9:/mnt/nvme/openstack/nova` → `/mnt/openstack/nova`
   - Cinder NFS is mounted directly by `cinder_volume` / `nova_compute` via `/etc/kolla/config/nfs_shares`.

### Phase 3: Kolla-Ansible Deployment (on `ctrl-01`)
1. **Install Kolla-Ansible & OpenStack CLI:**
   ```bash
   sudo apt-get update && sudo apt-get install -y python3-dev libffi-dev gcc libssl-dev
   python3 -m venv ~/kolla-venv
   source ~/kolla-venv/bin/activate
   pip install -U pip
   pip install 'kolla-ansible==23.0.0' python-openstackclient
   kolla-ansible install-deps
   ```
2. **Initialize `/etc/kolla/`:**
   ```bash
   sudo mkdir -p /etc/kolla && sudo chown ubuntu:ubuntu /etc/kolla
   cp -r ~/kolla-venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla/
   cp ~/kolla-venv/share/kolla-ansible/ansible/inventory/multinode /etc/kolla/multinode
   kolla-genpwd
   ```
3. **Inventory (`/etc/kolla/multinode`):**
   - `[control]`, `[network]`, `[monitoring]`, `[storage]`: `ctrl-01`
   - `[compute]`: `comp-01`, `comp-02`
   - `[deployment]`: `localhost ansible_connection=local`
4. **Cinder NFS Shares (`/etc/kolla/config/nfs_shares`):**
   ```text
   172.31.0.9:/mnt/nvme/openstack/cinder
   ```
5. **Global Configuration (`/etc/kolla/globals.yml`):**
   ```yaml
   ---
   workaround_ansible_issue_8743: yes
   kolla_base_distro: "ubuntu"
   openstack_release: "2026.2"
   kolla_internal_vip_address: "172.31.0.10"
   network_interface: "ens192"
   neutron_external_interface: "ens224"
   enable_neutron_provider_networks: "yes"
   enable_cinder: "yes"
   enable_cinder_backend_nfs: "yes"
   glance_file_datadir_volume: "/mnt/openstack/glance"
   nova_compute_extra_volumes:
     - "/mnt/openstack/nova:/var/lib/nova/instances:shared"
   nova_libvirt_extra_volumes:
     - "/mnt/openstack/nova:/var/lib/nova/instances:shared"
   nova_ssh_extra_volumes:
     - "/mnt/openstack/nova:/var/lib/nova/instances:shared"
   prechecks_enable_host_os_checks: false
   ```
6. **Bootstrap, Prechecks, Deploy, and Post-Deploy:**
   ```bash
   source ~/kolla-venv/bin/activate
   ansible -i /etc/kolla/multinode all -m ping
   kolla-ansible bootstrap-servers -i /etc/kolla/multinode
   kolla-ansible prechecks -i /etc/kolla/multinode --use-test-images
   kolla-ansible deploy -i /etc/kolla/multinode
   kolla-ansible post-deploy -i /etc/kolla/multinode
   ```

### Step 8: Base Lab Resources & End-to-End Verification
1. Uploaded CirrOS `0.6.3` (`x86_64`) qcow2 image to Glance (`cirros`, stored on TrueNAS NFS).
2. Created flavors: `m1.tiny` (512 MB / 1 vCPU / 1 GB), `m1.small` (2 GB / 1 vCPU / 20 GB), `m1.medium` (4 GB / 2 vCPU / 40 GB).
3. Created SSH keypair `lab-key` from `~/.ssh/openstack_node_id_ed25519.pub` and added ICMP + TCP/22 rules to the `admin` project's `default` security group.
4. Created Neutron networks & router:
   - External flat network `public1` (`physnet1`, `172.31.0.0/24`, gateway `172.31.0.1`, `--no-dhcp`, allocation pool `172.31.0.160–172.31.0.199`)
   - Tenant network `demo-net` (`10.0.0.0/24`, DNS `1.1.1.1`, `8.8.8.8`)
   - Router `demo-router` linking `demo-subnet` to `public1` (external gateway `172.31.0.181`)
5. Launched `test-vm` (on `comp-01`), created 1 GB Cinder NFS volume `test-vol`, attached it as `/dev/vdb`, and associated floating IP `172.31.0.163`.
6. Verified:
   - Ping to `172.31.0.163`: `0%` packet loss, `~0.77 ms` RTT
   - SSH port 22 reachable on `172.31.0.163`
   - VM console log confirmed `/dev/vdb` (`1073741824` bytes) and Nova metadata (`test-vm.novalocal`)

---

## 3. Issues Encountered & Fixes

### Issue 1: `ens224` Pulled a DHCP IPv4 Address & Duplicate Default Route
- **Symptom:** On all 3 nodes, `ens224` obtained DHCP leases (`172.31.0.196`, `.194`, `.192`) and added duplicate default routes on `172.31.0.0/24`.
- **Root Cause:** Because `ens224` was omitted from `/etc/netplan/50-cloud-init.yaml`, `systemd-networkd` fell back to `/run/systemd/network/zzzz-dracut-default.network` and ran DHCPv4 on it.
- **Fix:** Explicitly declared `ens224` in `/etc/netplan/50-cloud-init.yaml` with `dhcp4: false`, `dhcp6: false`, `optional: true`, and disabled cloud-init network management in `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`.

### Issue 2: `kolla-ansible install-deps` Failed with `No such file or directory: 'ansible-galaxy'`
- **Symptom:** Running `~/kolla-venv/bin/kolla-ansible install-deps` directly failed when spawning `ansible-galaxy`.
- **Root Cause:** `~/kolla-venv/bin` was not on `PATH`.
- **Fix:** Activated the virtual environment first (`source ~/kolla-venv/bin/activate`) before invoking `kolla-ansible`.

### Issue 3: Ubuntu 26.04 (`resolute`) Host OS Precheck Rejection
- **Symptom:** Kolla-Ansible `23.0.0` `prechecks/vars/main.yml` only lists `Ubuntu: ["noble"]` (24.04) under `host_os_distributions`.
- **Root Cause:** Ubuntu 26.04 (`resolute`) was not yet added to Kolla-Ansible's host OS allowlist, even though Docker's official APT repository already publishes `resolute` packages (`HTTP 200`).
- **Fix:** Set `prechecks_enable_host_os_checks: false` in `/etc/kolla/globals.yml`. `bootstrap-servers` installed Docker cleanly on Ubuntu 26.04.

### Issue 4: Kolla-Ansible 23.0.0 CLI Syntax & `--use-test-images` Guard
- **Symptom:**
  1. `kolla-ansible -i /etc/kolla/multinode bootstrap-servers` failed with unrecognized command.
  2. `kolla-ansible prechecks` failed with `Kolla images from quay.io/openstack.kolla namespace are meant only for testing purposes...`.
  3. Passing `--use-test-images` to `kolla-ansible deploy` failed with unrecognized argument.
- **Root Cause:** Kolla-Ansible `23.0.0` uses a `cliff`-based CLI requiring subcommands before `-i`, and enforces `--use-test-images` only on `prechecks`.
- **Fix:** Ran `kolla-ansible prechecks -i /etc/kolla/multinode --use-test-images` and `kolla-ansible deploy -i /etc/kolla/multinode`.

### Issue 5: `nova-compute` `compute_id` Collision on `comp-01`
- **Symptom:** During initial `deploy`, `comp-01` failed to register with:
  `InvalidConfiguration: My compute node 2a56cedd-502a-5e4e-a567-6017fd9ab953 has hypervisor_hostname comp-02 but virt driver reports it should be comp-01.`
- **Root Cause (2 parts):**
  1. Initially setting `nova_instance_datadir_volume: "/mnt/openstack/nova"` mounted the shared TrueNAS NFS directory to the entire `/var/lib/nova/` directory on both compute nodes. Both nodes shared `/var/lib/nova/compute_id`, and `comp-02` registered in Nova DB using `comp-01`'s UUID (`2a56cedd-...`).
  2. Kolla's `nova-compute` container copies `/etc/kolla/nova-compute/compute_id` to `/var/lib/nova/compute_id` on every container start, overwriting manual changes made only inside the Docker volume.
- **Fix:**
  1. Removed `nova_instance_datadir_volume` from `/etc/kolla/globals.yml` so `/var/lib/nova` uses a per-host `nova_compute` Docker volume, and mounted TrueNAS NFS specifically at `/var/lib/nova/instances:shared` via `nova_{compute,libvirt,ssh}_extra_volumes`.
  2. Copied `comp-02`'s registered `compute_id` into `comp-02`'s local `nova_compute` volume and removed the stray `compute_id` from `/mnt/openstack/nova/`.
  3. Assigned a unique UUID (`a5af1537-f33a-4137-bd0a-313ff4c07490`) to `/etc/kolla/nova-compute/compute_id` on `comp-01`, restarted `nova_compute`, and re-ran `kolla-ansible deploy -i /etc/kolla/multinode --tags nova-cell,neutron`.

### Issue 6: `/dev/kvm` Permission Denied When Booting Guest VMs
- **Symptom:** Launching `test-vm` failed on both compute nodes with:
  `Could not access KVM kernel module: Permission denied` (`qemu-system-x86_64: -accel kvm: failed to initialize kvm: Permission denied`).
- **Root Cause:** `/dev/kvm` on the Ubuntu 26.04 host (`crw-rw---- root:kvm`) had a different `kvm` GID than the Ubuntu 24.04 `nova_libvirt` container.
- **Fix:** Created a persistent udev rule on `comp-01` and `comp-02`:
  ```bash
  echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666"' | sudo tee /etc/udev/rules.d/99-kvm-perms.rules
  sudo chmod 666 /dev/kvm
  ```

### Issue 7: `lab-key` Keypair Filename Mismatch
- **Symptom:** `ssh cirros@172.31.0.163` returned `Permission denied` on first attempt because `ctrl-01`'s SSH key was named `~/.ssh/openstack_node_id_ed25519.pub` rather than `~/.ssh/id_*.pub`.
- **Fix:** Recreated the `lab-key` keypair explicitly from `~/.ssh/openstack_node_id_ed25519.pub`.

---

## 4. Operational Reference

- **Horizon Dashboard:** `http://172.31.0.10/`
  - User: `admin` (Domain: `Default`)
  - Password: stored in `/etc/kolla/admin-openrc.sh` (`OS_PASSWORD`) and `/etc/kolla/passwords.yml`
- **Using the OpenStack CLI on `ctrl-01`:**
  ```bash
  source ~/kolla-venv/bin/activate
  source /etc/kolla/admin-openrc.sh
  openstack compute service list
  openstack hypervisor list
  openstack network agent list
  openstack volume service list
  ```
- **Expected Notes:**
  - `cinder-backup` shows `down` because no backup backend (Swift/Ceph/NFS backup) was enabled.
  - All core services (`nova-scheduler`, `nova-conductor`, `nova-compute` on `comp-01`/`comp-02`, Neutron L3/DHCP/Metadata/OVS agents, `cinder-scheduler`, `cinder-volume@nfs-1`) are `enabled` and `up`.
