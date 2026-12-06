# Curriculum Build Plan: `cloud_devops_basic/infra`

> Owner: `teacher-orchestrator`. This file is the **manifest** for the infrastructure track: storage (RAID, LVM, ZFS, NAS/SAN, Ceph), server hardware and bare metal, virtualization (KVM/libvirt, Podman hosts), data-center and software-defined networking (Linux host networking, OVS, OVN, HA services), OpenStack private cloud, Infrastructure as Code (Ansible, Terraform) and Linux security hardening.
> Goal of the learner: a **Systems Infrastructure Engineer (Linux, Cloud & Platform)** role on an on-prem platform that is moving to a self-hosted OpenStack cloud with Ceph storage and OVN networking.
> It is a plan, not curriculum. Nothing in it is a verified technical fact. Scope bullets in section 4 are **topics to cover, not claims**.
> **Process (05-12-2026)**: lessons are written and closed by authors only (`.agents/rules/05-verification-gates.md` section 2). A `verifier` runs **only when the learner asks** (section 4 of that rule). Where this plan mentions verification, it applies to that on-demand path.
> The plans `cloud_devops_basic-plan.md` and `cloud_devops_basic-container-plan.md` do not apply to this track, except where this file links to them.
> Drafted 03-12-2026.

---

## 1. Target Layout

```text
cloud_devops_basic/infra/
├── README.md                                   # track roadmap (created by the SCAFFOLD run, partial edits after that)
├── CHECKLIST.md                                # LEARNER self-assessment (created by SCAFFOLD, the squad never ticks it)
├── .evidence/verify/WRITE-INF-<id>-V<k>.md     # Verify Ledgers, only if the learner asks for a verification
└── 10 Domain 10 - Storage Systems/
    └── 10_2 RAID/
        ├── README.md                           # topic README (created by SCAFFOLD: scope + lab definitions)
        ├── 10_2_1 RAID Levels and Parity.md    # lesson file
        └── labs/lab-10_2_1-mdadm-raid-failure-and-rebuild/   # lab folder (LAB runs only)
```

Domain folders (exact names):

| Domain | Folder |
| :--- | :--- |
| 9 | `9 Domain 9 - Infrastructure as Code with Ansible and Terraform` |
| 10 | `10 Domain 10 - Storage Systems` |
| 11 | `11 Domain 11 - Server Hardware and Bare Metal` |
| 12 | `12 Domain 12 - Virtualization with KVM and libvirt` |
| 13 | `13 Domain 13 - Data Center and Software-Defined Networking` |
| 14 | `14 Domain 14 - OpenStack Private Cloud` |
| 15 | `15 Domain 15 - Linux Security Hardening` |

Domain 9 was reserved for Ansible under `cloud_devops_basic/data-platform/9 Domain 9 - Ansible/` (an empty folder). This track owns Domain 9 now. The squad does not delete or move that empty folder; the learner removes it.

Naming rules: English names. Use ` - ` and never `:`. Use `and` instead of `&`. No `/`, backticks, `?`, or `'` in names. File names in section 4 are final; use them exactly.

Totals: **133 lesson files** in 27 topics (expanded 05-12-2026: GPUs, host monitoring, delivery to customer sites, Python).

### 1.1 Rules specific to this track
1. **Topic READMEs do not exist yet.** The `SCAFFOLD` run creates them from section 4: one `### N_M_P <Lesson Title>` heading per lesson with the scope bullets copied **verbatim**, plus a `## 🧪 Labs` section with the lab definitions from section 4. A SCAFFOLD author adds no technical fact of its own.
2. **`infra/CHECKLIST.md` belongs to the learner.** The SCAFFOLD run creates it as "I can … without notes" checkpoints (3–6 per topic, derived from the scope bullets, no numbers or version facts). After that the squad **never** ticks or edits it.
3. **Scope bullets were not verified.** If the author knows a bullet is wrong or outdated, the lesson teaches the correct version, and the author corrects that one bullet in the topic README with a partial edit (listed in its report).
4. **Interview angle.** The learner is preparing for an English-language interview. Every lesson's section 6 has at least one question phrased as an interview question ("Explain…", "What happens when…", "How would you troubleshoot…").
5. **The squad does not run anything** on the learner's machine: no VMs, no pools, no clusters.

---

## 2. Run Types

| `RUN` value | Unit of work | Precondition |
| :--- | :--- | :--- |
| `SCAFFOLD` | Track README, learner CHECKLIST, and all 27 topic READMEs (scope + labs, from section 4). No lesson files. | none |
| `<D>_<M>` | All lessons of topic `<D>_<M>` | `SCAFFOLD` done |
| `<D>_<M>:<a>-<b>` | Lessons `<D>_<M>_<a>` to `<D>_<M>_<b>` of a large topic | `SCAFFOLD` done. The topic close runs only in the part that finishes the topic. |
| `LAB <D>_<M>` | All lab folders of topic `<D>_<M>` | every lesson of the topic is written |

Recommended order (interview priority for this role first, foundations before what builds on them):

```text
SCAFFOLD
10_2 → 10_1 → 10_3 → 10_4                    storage on one host, then shared storage
11_1                                          hardware the storage sits on
12_1 → 12_2                                   KVM / libvirt
13_1 → 13_3 → 13_4                            Linux host networking → OVS → OVN
10_5                                          Ceph
14_1 → 14_2 → 14_3 → 14_4 → 14_5              OpenStack
13_5 → 13_2                                   HA services, data-center network design
12_3 → 12_4 → 11_2 → 11_3                     VM performance, Podman hosts, bare-metal provisioning and health
15_1:1-4 → 15_1:5-8                           hardening
9_1 → 9_2 → 9_3 → 9_4                        Ansible, Terraform and Python (the learner already uses Ansible and Terraform at work)
then LAB runs in the same topic order
```

IDs: scaffold `WRITE-INF-SCAFFOLD`, lessons `WRITE-INF-<lesson id>` (claim prefix `C<P>`, lesson `10_2_3` → `C3`), topic README edits `WRITE-INF-<topic>-README`, labs `LAB-INF-<lab id>`.

---

## 3. Per-Run Procedure

### 3.1 `SCAFFOLD`
One `author` small job (no `LESSON`, no claims):
1. `mkdir -p` every domain and topic folder from section 4.
2. Write each topic `README.md` with template 6.4: scope bullets and lab definitions copied verbatim from section 4.
3. Write `infra/README.md` with template 6.5 (roadmap Mermaid that mirrors the section 2 order, topic table with status `Định nghĩa`).
4. Write `infra/CHECKLIST.md` with template 6.6.
5. Run `check_curriculum.py cloud_devops_basic/infra` (offline). It must exit `0`.

The teacher then shows the learner the folder tree and the topic table, and stops.

### 3.2 Lesson runs (author only)
1. **Scope**: the lesson's `### N_M_P` heading and bullets in the topic README, section 4 overlap rules, section 5 claims for the topic.
2. **Author (parallel, one fresh `author` per lesson, no research)**: mechanisms (on-disk layouts, data paths, state machines, control/data plane split, request flows) **and** exact commands, flags, config keys, defaults, limits, and version currency (kernel, distro family and version, OpenZFS, Ceph release, libvirt/QEMU, OVS/OVN, OpenStack release, Ansible core, Terraform/OpenTofu). 12–25 claim ids. Tags `<!-- ev: C<P>.<m> -->`. Hard limit 24 KB. Header `Trạng thái: Đã viết (WRITE-INF-<id>, <dd-mm-yyyy>)`.
3. **G1 + G2** in the same author task: draft check, `--online` link check, header. No verifier, no ledger.
4. **Close** (run that finishes the topic): one `author` small job adds the lessons table (template 6.3) to the topic README before `## 🧪 Labs`, updates the topic README header and the topic row in `infra/README.md`, and runs the checker on `cloud_devops_basic/infra` with `--online`. It must exit `0`.

### 3.3 `LAB` runs
Same as `cloud_devops_basic-container-plan.md` section 3.1, with these differences:
- Author only: each lab closes like a lesson (draft check, `--online` link check). No verifier.
- Target environment: **nested lab VMs** on the learner's Fedora workstation with KVM/libvirt. Lab VMs run a stated RHEL-family or Ubuntu LTS release; each lab names the image and version. Extra virtual disks (`qcow2` files) stand in for physical drives in storage labs.
- `setup/` creates the lab VMs or disks only inside a libvirt network and storage pool named `selflearn-lab`; `cleanup.sh` removes only what the lab created.
- The squad does not run the labs. Header: `> **Trạng thái kiểm chứng**: Chưa chạy thử (squad không thực thi)`.

---

## 4. Lesson Manifest

Each lesson covers exactly its scope bullets. A bullet the author cannot cover inside 24 KB is listed as out of scope with a reason, and reported.

### 4.1 Domain 10 — Storage Systems (26 lessons)

**`10_1 Linux Block Storage LVM and Filesystems`** — Lab: `lab-10_1_1-lvm-grow-snapshot-and-thin-pool` (add disks, build VG, grow LV and filesystem online, snapshot, thin pool overcommit warning).
- `10_1_1 Linux Block Layer and IO Schedulers`: block device stack from filesystem to driver; device naming (`sdX`, `nvmeXnY`, `vdX`) and stable names (`/dev/disk/by-id`, `by-uuid`, WWN); multi-queue block layer; I/O schedulers available and how to see/change them; `/sys/block/<dev>/queue`; the classic disk scheduling algorithms (FCFS, SSTF, SCAN/elevator) as background, absorbed from the former OS lesson 1_8_3, and why they matter less on SSD/NVMe.
- `10_1_2 Logical Volume Manager LVM`: PV, VG, LV, PE; create, extend, reduce, move (`pvmove`); growing a filesystem after `lvextend`; LVM metadata backups; `lvs`/`vgs`/`pvs` reading.
- `10_1_3 LVM Snapshots Thin Provisioning and Device Mapper`: device-mapper as the layer under LVM; classic snapshot vs thin snapshot; thin pool data/metadata, overcommit and what happens when it fills; `dmsetup` basics.
- `10_1_4 Choosing a Filesystem ext4 XFS and Btrfs`: journaling; ext4 vs XFS vs Btrfs features (grow/shrink, snapshots, checksums, quotas); distro defaults; `xfs_repair` vs `fsck`; mount options that matter (`noatime`, `discard` vs `fstrim`).

**`10_2 RAID`** — Lab: `lab-10_2_1-mdadm-raid-failure-and-rebuild` (RAID 1 and RAID 5 on virtual disks, fail a disk, replace, watch resync).
- `10_2_1 RAID Levels and Parity`: RAID 0, 1, 5, 6, 10 layout; how XOR parity reconstructs data; usable capacity and how many disk failures each survives; nested RAID (10 vs 01, 50, 60).
- `10_2_2 RAID Performance Rebuild and Failure Risks`: read/write performance and the RAID 5/6 write penalty; stripe size/chunk; degraded mode; rebuild time and risk on large disks (URE, second failure); write hole; hot spares; RAID is not a backup.
- `10_2_3 Software RAID with mdadm`: md driver; `mdadm --create/--detail/--manage/--fail/--remove/--add`; `/proc/mdstat`; `mdadm.conf` and initramfs; bitmap; write-hole mitigations (journal, PPL); monitoring and email alerts.
- `10_2_4 Hardware RAID Controllers HBA and IT Mode`: hardware RAID vs software RAID vs HBA; battery/flash-backed write cache; JBOD vs IT mode; why ZFS and Ceph want direct disk access; vendor CLIs as a concept (`storcli`-style) without vendor-specific facts unless sourced.

**`10_3 ZFS`** — Lab: `lab-10_3_1-zfs-pool-snapshots-and-replication` (mirror and raidz pools on virtual disks, scrub, inject failure, snapshot, `send`/`recv` to a second pool).
- `10_3_1 ZFS Architecture Pools and Vdevs`: pooled storage model; vdev types (single, mirror, raidz1/2/3, draid, special, log, cache, spare); striping across vdevs; why the pool fails if one vdev fails; `ashift`.
- `10_3_2 Copy-on-Write Checksums Scrub and Resilver`: COW and the transaction group model; end-to-end checksums and self-healing; scrub vs resilver; `zpool status` error columns.
- `10_3_3 ARC L2ARC ZIL and SLOG`: ARC and its interaction with Linux memory; L2ARC; ZIL, sync vs async writes, SLOG device and when it helps; `sync` property; special vdev.
- `10_3_4 Datasets Zvols Snapshots and Replication`: datasets and properties inheritance (`compression`, `recordsize`, `atime`, `quota`, `reservation`); zvols for block; snapshots and clones; `zfs send`/`recv` incremental replication.
- `10_3_5 ZFS Pool Design and Operations on Linux`: choosing vdev layout for capacity vs IOPS; expanding pools (adding vdevs, replacing disks with larger ones, raidz expansion if supported); licensing and how ZFS ships on Linux (DKMS/kmod); monitoring (`zpool events`, ZED).

**`10_4 Networked Storage NAS SAN and Data Protection`** — Lab: `lab-10_4_1-nfs-export-and-iscsi-lun` (NFS export with root squash; iSCSI target with LIO `targetcli`, initiator login, multipath on two paths).
- `10_4_1 DAS NAS and SAN Compared`: file vs block vs object storage; DAS, NAS, SAN; protocols per type (NFS, SMB, iSCSI, FC, NVMe-oF); where each fits for VM disks, shared datasets, backups.
- `10_4_2 NFS Server and Client`: NFSv3 vs NFSv4.x (state, ports, locking, idmapping); `/etc/exports` options (`root_squash`, `sync`, `no_subtree_check`); client mount options (`hard`/`soft`, `timeo`, `nconnect`); `D`-state hangs on a dead server (link Linux `3_3_3`).
- `10_4_3 iSCSI Targets and Initiators`: IQN, target, LUN, portal, initiator; LIO and `targetcli`; `iscsiadm` discovery and login; CHAP; persistent device naming.
- `10_4_4 Multipath IO`: why multiple paths; `dm-multipath`, `multipath -ll`, active/active vs active/passive; ALUA concept; `find_multipaths`; what happens on path loss.
- `10_4_5 Storage Performance IOPS Throughput and Latency`: IOPS vs throughput vs latency; queue depth; random vs sequential; `fio` job basics; `iostat -x` fields (link Linux `3_9_3`); benchmarking pitfalls (page cache, `direct=1`).
- `10_4_6 Backups Snapshots and Recovery Objectives`: snapshot vs backup vs replication; RPO and RTO; 3-2-1 rule; restore testing; application-consistent vs crash-consistent.

**`10_5 Ceph Distributed Storage`** — Lab: `lab-10_5_1-three-node-ceph-with-cephadm` (three lab VMs, cephadm bootstrap, OSDs on virtual disks, RBD pool, stop an OSD and read `ceph health detail`).
- `10_5_1 Ceph Architecture RADOS MON OSD and MGR`: RADOS; MON quorum and maps; OSD; MGR and dashboard; MDS and RGW roles; client talks to OSDs directly; public vs cluster network.
- `10_5_2 CRUSH Maps and Placement Groups`: object → PG → OSD mapping; CRUSH hierarchy (host, rack) and failure domains; rules; PG count and the autoscaler; why rebalancing happens when OSDs change.
- `10_5_3 Pools Replication and Erasure Coding`: replicated pools `size`/`min_size`; erasure-coded pools `k`/`m`; capacity and performance trade-offs; which workloads may use EC.
- `10_5_4 RBD CephFS and RGW`: RBD images, snapshots, clones (VM disks); CephFS with MDS; RGW S3/Swift API; which OpenStack service uses which (link `14_4_2`).
- `10_5_5 BlueStore and OSD Hardware Planning`: BlueStore vs FileStore; WAL/DB on fast devices; one OSD per disk; RAM per OSD target; why no RAID under OSDs (link `10_2_4`); network bandwidth for recovery.
- `10_5_6 Ceph Health and Troubleshooting`: `ceph -s`, `ceph health detail`, `ceph osd tree`, `ceph df`, `ceph pg stat`; PG states (active+clean, degraded, undersized, peering, stuck, inconsistent); nearfull/full ratios; clock skew; slow ops; `noout` during maintenance.
- `10_5_7 Deploying and Upgrading Ceph with cephadm`: cephadm and the orchestrator; bootstrap; adding hosts and OSD service specs; containerized daemons (Podman); rolling upgrade; other deployment options and their status.

**Overlap rules (Domain 10)**: `10_1` links to Linux `3_6_1` (VFS, inodes, ext4 layout), `3_6_3` (lsblk, mount, fstab), `3_6_5` (quotas) and `3_6_6` (udev, persistent names) and does not re-teach them. `10_4_2` owns the NFS server; Linux `3_6_4` teaches autofs as a client. `10_2_4` owns hardware RAID vs HBA; `11_1_4` and `10_5_5` link to it. `10_5` owns Ceph; `14_4_2` teaches only the OpenStack integration. `10_4_5` links to Linux `3_9_3` for `iostat`.

### 4.2 Domain 11 — Server Hardware and Bare Metal (15 lessons)

**`11_1 Server Hardware Architecture`** — Lab: `lab-11_1_1-hardware-inventory-from-the-os` (read CPU/NUMA/PCIe/disk/memory topology inside a VM and compare with the libvirt domain XML; commands only, no real hardware needed).
- `11_1_1 CPU Sockets Cores Threads and NUMA`: sockets, cores, SMT threads; NUMA nodes and local vs remote memory; `lscpu`, `numactl --hardware`; why NUMA matters for VMs and storage daemons (link `12_3_1`).
- `11_1_2 Server Memory ECC and DIMM Population`: ECC (correctable vs uncorrectable); registered DIMMs; channels and population for bandwidth; how memory errors appear in Linux (link `11_3_2`); `dmidecode -t memory`.
- `11_1_3 PCI Express Lanes Slots and Topology`: lanes, link width, generations and bandwidth per lane; slots vs CPU/chipset lanes; bifurcation; `lspci -tv`, `lspci -vv` link status (negotiated speed/width); IOMMU groups (link `12_3_3`).
- `11_1_4 Storage Interfaces SATA SAS and NVMe`: SATA vs SAS (protocol, full duplex, dual-port, expanders, SATA drives on SAS controllers); AHCI vs NVMe queues; U.2/M.2 form factors; backplanes; HDD vs SSD endurance (DWPD/TBW).
- `11_1_5 Server Networking Hardware NICs and Offloads`: NIC speeds and ports; offloads (checksum, TSO, GRO, RSS); `ethtool -i/-k/-S`; ring buffers; firmware/driver versions; DAC vs optics at a concept level.
- `11_1_6 GPUs in Servers and Containers`: GPU placement on PCIe and power/cooling as a sizing concern; installing the vendor driver (packaged vs DKMS, Secure Boot signing — link Linux `3_7_6`, `11_2_2`); `nvidia-smi` health and utilization; giving containers GPU access (NVIDIA Container Toolkit, CDI with Podman); GPU passthrough to VMs (link `12_3_3`). Vendor-specific facts cite the vendor's official docs and are labelled vendor-specific.

**`11_2 Out-of-Band Management and Provisioning`** — Lab: `lab-11_2_1-pxe-and-unattended-install` (PXE/HTTP boot a VM from a libvirt network and install it unattended with Kickstart or Ubuntu autoinstall).
- `11_2_1 BMC IPMI and Redfish`: BMC role, out-of-band network; IPMI and its security problems; Redfish REST API (DMTF); `ipmitool` power, SEL, SOL, sensors; why the BMC network must be isolated.
- `11_2_2 UEFI Firmware Boot and Secure Boot`: BIOS vs UEFI, ESP, boot entries (`efibootmgr`); Secure Boot chain (shim, signed kernel, MOK) and what breaks out-of-tree modules such as ZFS or GPU drivers; firmware updates (`fwupd`). Link Linux `3_7_1`.
- `11_2_3 PXE and Network Boot`: DHCP options, TFTP vs HTTP boot, iPXE; boot flow sequence; typical failures.
- `11_2_4 Unattended OS Installation`: Kickstart (RHEL family) and autoinstall (Ubuntu) concepts; partitioning/RAID/LVM in the answer file; post-install handoff to Ansible (link `9_2_4`).

**`11_3 Hardware Health and Diagnostics`** — Lab: `lab-11_3_1-hardware-triage-runbook` (write a triage runbook and a read-only health-collection script; no faults injected).
- `11_3_1 Disk Health with SMART and NVMe Logs`: SMART attributes and self-tests (`smartctl -a/-t`); NVMe SMART/health log (`nvme smart-log`); which values predict failure; `smartd` monitoring.
- `11_3_2 Hardware Errors in the Kernel MCE EDAC and AER`: machine check exceptions; EDAC memory error counters; PCIe AER; `rasdaemon`; where they appear in `dmesg`/journal (link Linux `3_9_6`).
- `11_3_3 Hardware Inventory and Sensors`: `lshw`, `lspci`, `lsblk -o`, `dmidecode`, `sensors`, `ipmitool sdr`; serial numbers and firmware versions for RMA tickets.
- `11_3_4 Bare-Metal Troubleshooting Scenarios`: server does not POST / no network / disk missing / degraded link speed / thermal throttling / kernel panic on boot; a layered method from BMC → firmware → kernel → service.
- `11_3_5 Monitoring Hosts VMs and Storage with Prometheus Exporters`: node_exporter (CPU, memory, disk, filesystem, network, PSI), SMART and IPMI exporters, libvirt metrics, Ceph MGR Prometheus module, ZFS metrics; alert rules for disk failure, filesystem fill and memory pressure; where it differs from Kubernetes monitoring (link container `6_8_4`, `6_8_5`).

**Overlap rules (Domain 11)**: `11_1_3` explains IOMMU groups only as hardware topology; VFIO and SR-IOV are owned by `12_3_3` and `12_3_4`. `11_2_4` links to `12_2_6` for cloud-init. `11_1_4` links to `10_2_4`.

### 4.3 Domain 12 — Virtualization with KVM and libvirt (17 lessons)

**`12_1 Virtualization Fundamentals`** — no lab (concepts; practised in `12_2`).
- `12_1_1 Hypervisors and Hardware-Assisted Virtualization`: type 1 vs type 2 and where KVM sits; trap-and-emulate; Intel VT-x / AMD-V; EPT/NPT; checking support (`/proc/cpuinfo` flags, `/dev/kvm`); nested virtualization. Link OS `1_1_2` (privilege modes) and container `6_1_1`.
- `12_1_2 KVM and QEMU Architecture`: KVM kernel module vs QEMU user-space process; one QEMU process per VM, vCPU threads; device emulation; how a VM shows up in `ps`/`top`.
- `12_1_3 Paravirtualization and virtio`: emulated vs paravirtual devices; virtio-net, virtio-blk, virtio-scsi; vhost-net; guest drivers; why virtio matters for performance.

**`12_2 Managing VMs with libvirt`** — Lab: `lab-12_2_1-libvirt-vm-lifecycle` (define a VM from a cloud image with cloud-init, bridge networking, snapshot, live-migrate between two nested hosts).
- `12_2_1 libvirt Architecture and virsh`: libvirt API, connection URIs (`qemu:///system` vs `qemu:///session`); monolithic vs modular daemons; `virsh` core commands; `virt-install`; Cockpit/virt-manager as front ends.
- `12_2_2 Domain XML and VM Lifecycle`: domain XML sections (cpu, memory, devices, disks, interfaces); define vs create; start/shutdown/destroy/undefine; autostart; console access; editing safely with `virsh edit`.
- `12_2_3 Storage Pools Volumes and Disk Formats`: pool types (dir, logical, netfs, iscsi, rbd); volumes; qcow2 vs raw (backing files, snapshots, thin allocation, performance); `qemu-img` create/info/convert/resize; disk cache modes.
- `12_2_4 VM Networking NAT Bridge and macvtap`: default NAT network and `virbr0`; dnsmasq; bridged networking to the LAN; macvtap modes and the host-to-guest limitation; isolated networks; link `13_1_3`.
- `12_2_5 Snapshots and Live Migration`: internal vs external snapshots; live migration requirements (shared or copied storage, CPU model compatibility, network); `virsh migrate` options; post-copy vs pre-copy concept.
- `12_2_6 Cloud Images and cloud-init`: cloud images vs installer ISOs; cloud-init datasources (NoCloud, ConfigDrive, OpenStack metadata); user-data, meta-data, network-config; first-boot stages; debugging with `cloud-init status` and logs.

**`12_3 VM Performance and Device Assignment`** — Lab: `lab-12_3_1-cpu-pinning-and-hugepages` (pin vCPUs, back a VM with hugepages, compare with `virsh vcpuinfo` and `numastat`).
- `12_3_1 CPU Models Pinning and NUMA Tuning`: CPU models (host-passthrough vs named models) and migration trade-off; `vcpupin`, `emulatorpin`; NUMA-aware placement; overcommit ratios.
- `12_3_2 Hugepages and Memory Backing`: why hugepages help (link OS `1_7_4` TLB); 2 MiB vs 1 GiB pages; runtime vs boot-time allocation; memory ballooning and KSM trade-offs.
- `12_3_3 PCI Passthrough with VFIO and the IOMMU`: IOMMU and DMA remapping; enabling it on the kernel command line; IOMMU groups; binding to `vfio-pci`; GPU passthrough use case; what you give up (live migration).
- `12_3_4 SR-IOV`: physical vs virtual functions; creating VFs (`sriov_numvfs`); attaching VFs to VMs; trade-offs vs virtio/vhost and OVS.

**`12_4 Running Containers on Production Hosts with Podman`** — Lab: `lab-12_4_1-podman-quadlet-service` (run a container as a systemd service with Quadlet, rootless, with auto-update and a health check).
- `12_4_1 Podman as a systemd Service with Quadlet`: Quadlet unit files (`.container`, `.volume`, `.network`, `.pod`); generator and `daemon-reload`; rootless vs rootful units; restart policy via systemd. Link container `6_1_6`, `6_1_8`.
- `12_4_2 Podman Auto-Update Health Checks and Rollback`: `podman auto-update` and labels; health checks; rollback behaviour; image pinning by digest.
- `12_4_3 Troubleshooting VM and Container Hosts`: layered checklist: host resources → hypervisor/runtime → guest/container → application; reading QEMU logs (`/var/log/libvirt/qemu/`), `virsh domstats`, `podman logs/inspect/events`, journald for both.
- `12_4_4 Delivering Software to Customer Sites Including Air-Gapped Networks`: packaging a multi-container application for on-prem customers (Quadlet units or Compose files plus images); moving images without a registry (`podman save`/`load`, OCI archives) or through a mirror registry; pinning by digest and verifying signatures; offline OS packages (link Linux `3_1_7`); an install/upgrade script that is idempotent and checks prerequisites (CPU, RAM, disk, GPU, ports); collecting a support bundle from a customer site.

**Overlap rules (Domain 12)**: `12_4_4` uses Linux `3_1_5` (Bash scripting) and `3_1_7` (offline repos) and does not re-teach them. `12_2_6` owns cloud-init; `11_2_4` and `14_2_4` link to it. `12_2_4` teaches libvirt's network objects only; Linux bridge mechanics belong to `13_1_3`. `12_4` does not re-teach namespaces, cgroups or runtimes (container `6_1`).

### 4.4 Domain 13 — Data Center and Software-Defined Networking (24 lessons)

**`13_1 Linux Host Networking`** — Lab: `lab-13_1_1-bond-bridge-and-vlan` (two virtual NICs bonded with active-backup, VLAN sub-interfaces on top, a Linux bridge per VLAN, all with `nmcli`; fail one link).
- `13_1_1 Network Configuration with NetworkManager and nmcli`: connection profiles vs devices; keyfile format and legacy ifcfg; `nmcli con add/mod/up`; netplan on Ubuntu as a front end; making changes without losing the SSH session.
- `13_1_2 Bonding and LACP`: bonding modes (active-backup, balance-xor, 802.3ad, etc.) and which need switch support; LACP and hashing policies (`xmit_hash_policy`); `miimon`; `/proc/net/bonding/<bond>`; teaming status.
- `13_1_3 Linux Bridges and VLAN Interfaces`: Linux bridge as a software switch (FDB, STP option); VLAN sub-interfaces vs VLAN-aware bridge (`bridge vlan`); connecting VMs/containers via tap/veth. Link `2_2_3`, `2_2_4`.
- `13_1_4 veth tap and Network Namespaces`: veth pairs, tap/tun devices; `ip netns`; how VMs (tap) and containers (veth) attach to a bridge or OVS; tracing a packet path with `ip`, `bridge`, `tcpdump -i`. Link container `6_1_9`.
- `13_1_5 Policy Routing and Multiple Routing Tables`: `ip rule`, multiple tables, source-based routing for multi-homed hosts (management vs storage vs tenant networks); reverse path filtering (`rp_filter`) pitfalls. Link `2_4_8`.

**`13_2 Data Center Network Design`** — no lab (design; practised as a whiteboard exercise in the module review).
- `13_2_1 Spanning Tree and Layer 2 Loops`: why loops are fatal in L2; STP/RSTP roles and states; BPDU guard / port fast concepts; why modern data centers limit L2 domains.
- `13_2_2 Spine-Leaf Topology and ECMP`: three-tier vs spine-leaf; equal-cost multipath; oversubscription; where storage and compute nodes attach; MLAG concept for dual-homed servers.
- `13_2_3 BGP Fundamentals for Infrastructure Engineers`: eBGP vs iBGP; AS numbers (private ranges); path attributes at a basic level; BGP in the data center (routing to the host) and why OpenStack/K8s networking sometimes uses it. RFC 4271.
- `13_2_4 MTU Planning for Storage and Overlay Networks`: jumbo frames end to end; overlay overhead (VXLAN/Geneve) and tenant MTU; symptoms of MTU mismatch; testing with `ping -M do -s`. Link `2_4_10`, `2_8_2`.
- `13_2_5 Network Segmentation for a Private Cloud`: separate networks for management, BMC, storage public/cluster, tenant overlay, provider/external; VLAN plan; firewalling between them.

**`13_3 Open vSwitch`** — Lab: `lab-13_3_1-ovs-bridge-vlans-and-geneve-tunnel` (two lab VMs, OVS bridges, VLAN tagged ports, a Geneve tunnel between them, `ofproto/trace` a packet).
- `13_3_1 Open vSwitch Architecture`: `ovsdb-server`, `ovs-vswitchd`, kernel datapath vs userspace (DPDK); fast path vs slow path; OVSDB as configuration database.
- `13_3_2 OVS Bridges Ports and VLANs`: `ovs-vsctl` add-br/add-port; internal ports; access vs trunk ports (`tag`, `trunks`); patch ports; bonds in OVS.
- `13_3_3 OpenFlow Tables and Flow Debugging`: flow tables, match/action, priorities; `ovs-ofctl dump-flows`; `ovs-appctl ofproto/trace`; `ovs-dpctl dump-flows` / `dpctl/dump-flows`; reading counters.
- `13_3_4 Overlay Tunnels VXLAN and Geneve in OVS`: tunnel ports; VNI/key; Geneve vs VXLAN (extensible options); MTU effects; RFC 7348 and RFC 8926. Link `2_8_2`.

**`13_4 OVN`** — Lab: `lab-13_4_1-ovn-logical-switch-router-and-nat` (central node + two chassis; two logical switches, one logical router, SNAT and a floating IP-style DNAT, ACLs; `ovn-trace`).
- `13_4_1 OVN Architecture`: northbound DB, `ovn-northd`, southbound DB, `ovn-controller` per chassis; logical vs physical flows; chassis and encapsulation; HA of the databases (RAFT clustering).
- `13_4_2 Logical Switches and Logical Routers`: logical switch ports, addresses, port security; logical routers, router ports, static routes; distributed routing; `ovn-nbctl` basics.
- `13_4_3 NAT Gateways and External Connectivity`: SNAT, DNAT, dnat_and_snat (floating IP); gateway chassis and HA chassis groups; distributed vs centralized NAT; localnet ports to provider networks.
- `13_4_4 ACLs Port Groups and Address Sets`: stateful ACLs (`allow-related`), priorities, directions; port groups and address sets; how security groups map onto them (link `14_3_5`).
- `13_4_5 OVN Troubleshooting`: `ovn-nbctl show`, `ovn-sbctl show`, `ovn-trace`, `ovn-appctl` on `ovn-controller`; checking chassis registration and tunnels; logical flow → OpenFlow mapping; common failures.

**`13_5 High Availability and Core Infrastructure Services`** — Lab: `lab-13_5_1-keepalived-haproxy-vip` (two nodes, keepalived VIP, HAProxy in front of two web backends, fail a node; plus an internal DNS zone with split horizon).
- `13_5_1 VRRP and keepalived`: virtual IP failover; VRRP priority, preemption, advertisements; split brain; health-check scripts; RFC 5798.
- `13_5_2 HAProxy for Infrastructure Services`: frontends, backends, health checks, TCP vs HTTP mode; balancing algorithms; stats/runtime API; HAProxy + keepalived as the common control-plane pattern.
- `13_5_3 Running Internal DNS Servers`: authoritative vs recursive servers in practice (BIND or Unbound/NSD); zone files, SOA serial, forward and reverse zones; split horizon; forwarding; dynamic updates for infra. Link `2_7_1`, `2_7_6`.
- `13_5_4 Time Synchronization with chrony`: why time matters (Ceph MONs, Galera, TLS, Kerberos, logs); NTP strata; `chronyc sources/tracking`; local NTP servers; step vs slew.
- `13_5_5 Cluster Quorum and Fencing`: quorum and why odd member counts; split brain; fencing/STONITH concept; Pacemaker/Corosync at a concept level; how Ceph MON, Galera and RabbitMQ handle quorum (link `10_5_1`, `14_1_4`).

**Overlap rules (Domain 13)**: VLAN tagging (`2_2_4`), NAT (`2_4_9`), VXLAN (`2_8_2`), MTU (`2_4_10`), firewalls (`2_8_1`) and capture tools (`5_1`) are taught in the network course; link, do not re-teach. `13_4` owns OVN; `14_3_3` teaches only the Neutron ML2/OVN mapping. `13_5_1`/`13_5_2` own keepalived/HAProxy; `14_5_3` links to them.

### 4.5 Domain 14 — OpenStack Private Cloud (27 lessons)

**`14_1 OpenStack Architecture and Identity`** — Lab: `lab-14_1_1-all-in-one-openstack` (single-node Kolla-Ansible or DevStack in a large lab VM; create project, user, role; read the service catalog).
- `14_1_1 Private Cloud Concepts and Where OpenStack Fits`: IaaS characteristics (self-service, multi-tenancy, API, metering); on-prem virtualization vs private cloud; OpenStack vs alternatives at a one-sentence level each; what makes running it hard (many services, upgrades, networking).
- `14_1_2 OpenStack Service Map and Release Cycle`: core services and their roles (Keystone, Nova, Neutron, Glance, Cinder, Placement, Horizon, Swift, Heat, Octavia, Ironic); API endpoints and the service catalog; release naming and cadence including SLURP.
- `14_1_3 Keystone Identity Projects Roles and Tokens`: domains, projects, users, groups, roles, role assignments; scoped tokens; token providers; application credentials; `openstack` CLI auth (`clouds.yaml`, `OS_*` variables); quotas per project.
- `14_1_4 Shared Infrastructure MariaDB Galera RabbitMQ and Memcached`: why every service uses a SQL DB and a message queue; Galera multi-primary and quorum; RabbitMQ (oslo.messaging, RPC vs notifications); memcached for tokens/cache; what breaks when each fails.
- `14_1_5 Request Flow of Booting an Instance`: end-to-end `openstack server create`: Keystone auth → nova-api → conductor → scheduler/Placement → nova-compute → Glance image → Neutron port → Cinder volume (if boot-from-volume) → libvirt. Diagram-heavy.

**`14_2 Compute and Images`** — Lab: `lab-14_2_1-flavors-aggregates-and-migration` (flavors with extra specs, host aggregate, live-migrate an instance between two compute VMs).
- `14_2_1 Nova Architecture and Cells`: nova-api, conductor, scheduler, compute, novncproxy; cells v2 (cell0, cell1) and the API vs cell databases; nova-compute → libvirt driver (link `12_2`).
- `14_2_2 Placement and Scheduling`: resource providers, inventories, allocations, traits; scheduler filters and weighers; allocation ratios (CPU/RAM/disk overcommit); why "No valid host was found".
- `14_2_3 Flavors Extra Specs and Host Aggregates`: flavors; extra specs (CPU pinning, hugepages, NUMA — link `12_3`); host aggregates vs availability zones; GPU/PCI flavors at a concept level.
- `14_2_4 Glance Images and Metadata`: image formats and container formats; image properties (`hw_*`, `os_*`); backends (file, Ceph RBD); image cache; uploading images built for cloud-init (link `12_2_6`).
- `14_2_5 Live Migration Evacuation and Host Maintenance`: live migration vs cold migration vs evacuate; shared storage vs block migration; disabling a compute service; draining a hypervisor for maintenance.

**`14_3 Networking with Neutron`** — Lab: `lab-14_3_1-provider-and-self-service-networks` (provider network, tenant network, router, floating IP, security group; trace in OVN).
- `14_3_1 Neutron Architecture and ML2`: neutron-server, plugins, ML2 type drivers (flat, vlan, vxlan, geneve) and mechanism drivers (OVN, OVS, others and their status); agents vs OVN's agentless model.
- `14_3_2 Provider Networks and Self-Service Networks`: provider (flat/VLAN to physical network, physnet mapping) vs self-service (tenant overlay + router); external network; when to use which in a private cloud.
- `14_3_3 Neutron with the OVN Backend`: how Neutron objects map to OVN NB objects (network → logical switch, router → logical router, port → LSP, security group → ACL/port group); OVN metadata agent; DHCP in OVN.
- `14_3_4 Routers Floating IPs and NAT`: tenant router, SNAT for outbound, floating IP DNAT; distributed vs centralized floating IPs; gateway chassis (link `13_4_3`).
- `14_3_5 Security Groups and Port Security`: rules, defaults, remote group; stateful behaviour; port security and allowed address pairs (needed for VRRP VIPs inside tenants).
- `14_3_6 Neutron Troubleshooting`: instance has no IP / cannot reach metadata / floating IP not reachable / MTU problems; method: port status → OVN NB/SB → chassis → tunnel → host interfaces; `openstack port show`, `ovn-trace` (link `13_4_5`).

**`14_4 Storage Integration`** — Lab: `lab-14_4_1-openstack-on-ceph` (Glance, Cinder and Nova ephemeral on Ceph RBD in the lab cloud; boot from volume; snapshot).
- `14_4_1 Cinder Block Storage`: cinder-api, scheduler, volume, backup; volume types and backends; attach flow (os-brick, iSCSI vs RBD); boot from volume vs ephemeral disk.
- `14_4_2 Ceph as the Backend for Glance Cinder and Nova`: RBD pools per service; cephx users and keyrings; copy-on-write clones from images; Nova ephemeral on RBD and what it enables (fast boot, live migration without shared FS).
- `14_4_3 Object Storage Swift and Ceph RGW`: object storage model; Swift architecture at a concept level; RGW with Keystone integration; S3 vs Swift APIs.
- `14_4_4 Shared Filesystems with Manila`: what Manila provides; CephFS and NFS backends; when tenants need shared filesystems (shared datasets).

**`14_5 Deployment and Operations`** — Lab: `lab-14_5_1-multinode-kolla-ansible` (multinode inventory: 3 controllers with VIP, 2 computes, Ceph external; reconfigure a service; run a minor upgrade in the lab).
- `14_5_1 Deployment Tools Kolla-Ansible and OpenStack-Ansible`: containerized vs LXC/bare deployments; official deployment projects and their status; how each uses Ansible; choosing one.
- `14_5_2 Kolla-Ansible Deployment Workflow`: `globals.yml`, `passwords.yml`, multinode inventory; bootstrap-servers, prechecks, deploy, post-deploy; reconfigure; where configs and logs live on hosts; container runtime used.
- `14_5_3 Control Plane High Availability`: three controllers, VIP with keepalived + HAProxy (link `13_5`), Galera quorum, RabbitMQ clustering/quorum queues; what is stateless vs stateful; failure of one controller.
- `14_5_4 Upgrades and Release Management`: supported upgrade paths, SLURP skip-level upgrades; rolling upgrades of compute; database migrations; testing upgrades in a staging cloud.
- `14_5_5 Monitoring Logging and Capacity of an OpenStack Cloud`: what to monitor (API latency/errors, RabbitMQ queues, Galera status, hypervisor capacity, Ceph health); log aggregation; capacity planning with Placement data. Link container `6_8_4`, `6_8_5`.
- `14_5_6 OpenStack Troubleshooting Scenarios`: "No valid host", instance stuck in BUILD/ERROR, volume stuck attaching/detaching, Keystone 401s, RabbitMQ partitions, Galera out of sync; using request IDs to follow a request across service logs.
- `14_5_7 Bare-Metal Provisioning with Ironic`: Ironic concepts (nodes, drivers, deploy interface, IPMI/Redfish management — link `11_2_1`); when to use it; inspection; relation to Nova.

**Overlap rules (Domain 14)**: `14_2_1` links to `12_2` for libvirt; `14_2_3` links to `12_3`. `14_3` links to `13_4` and does not re-teach OVN objects. `14_4_2` links to `10_5`. `14_5_3` links to `13_5`.

### 4.6 Domain 15 — Linux Security Hardening (8 lessons)

**`15_1 Linux Host Hardening`** — Lab: `lab-15_1_1-openscap-scan-and-remediate` (scan a lab VM against a SCAP Security Guide profile, remediate with the generated Ansible playbook, re-scan).
- `15_1_1 Hardening Baselines and Compliance Scanning`: CIS Benchmarks and DISA STIG as baselines; SCAP, OpenSCAP and the SCAP Security Guide (ComplianceAsCode); generating Ansible remediation; tracking exceptions.
- `15_1_2 SSH Hardening Bastions and Certificates`: hardening `sshd_config` beyond the basics; key types; SSH certificates and a user CA; bastion/jump hosts (`ProxyJump`); MFA options. Link Linux `3_2_4` and network `2_7_5`.
- `15_1_3 SELinux in Practice`: enforcing/permissive/disabled; contexts and types; booleans; file context labeling (`semanage fcontext`, `restorecon`); reading AVC denials (`ausearch`, `sealert`); custom ports; never "just disable it".
- `15_1_4 Host Firewalls with firewalld and nftables`: zones, services, rich rules, direct nftables; firewalld backend; persistence; protecting management interfaces. Link `2_8_1`, `5_1_12`.
- `15_1_5 Auditing with auditd`: audit rules (file watches, syscalls), `ausearch`/`aureport`; immutable rules; shipping audit logs centrally.
- `15_1_6 Patch and Vulnerability Management`: errata/advisories, `dnf updateinfo`/`unattended-upgrades`; kernel live patching concept; reboot planning; CVE triage; staged rollout with Ansible (`serial`).
- `15_1_7 Disk Encryption with LUKS`: LUKS2, `cryptsetup` basics, keyslots; unlocking at boot (`/etc/crypttab`, TPM2 or network-bound with Clevis/Tang); encryption at rest in Ceph and ZFS (native encryption) at a pointer level.
- `15_1_8 Internal PKI and Certificate Management`: internal CA, issuing and renewing host and service certificates; trust store on RHEL and Debian; automating with an ACME-capable internal CA or Ansible; certificate expiry monitoring. Link `2_7_4`.

### 4.7 Domain 9 — Infrastructure as Code with Ansible, Terraform and Python (16 lessons)

**`9_1 Ansible Fundamentals`** — Lab: `lab-9_1_1-ansible-role-for-a-storage-node` (role that partitions a data disk, builds LVM, mounts it, installs and configures NFS export; idempotency checked by a second run).
- `9_1_1 Ansible Architecture Inventory and Connections`: control node, managed nodes, agentless SSH; static inventory (INI/YAML), groups, `host_vars`/`group_vars`; `ansible.cfg` precedence; ad-hoc commands.
- `9_1_2 Playbooks Modules and Idempotency`: plays, tasks, modules; idempotency and `changed`; `command`/`shell` vs purpose-built modules; `become`.
- `9_1_3 Variables Facts and Jinja2 Templates`: variable precedence (summary); facts and `gather_facts`; `template` module; filters.
- `9_1_4 Handlers Conditionals Loops and Tags`: handlers and `notify`; `when`; `loop`; `block`/`rescue`/`always`; tags.
- `9_1_5 Roles and Collections`: role layout; `defaults` vs `vars`; Ansible Galaxy collections; `ansible-core` vs the `ansible` package; FQCN module names.
- `9_1_6 Ansible Vault and Secrets`: encrypting files and strings; vault IDs; integration with external secret stores at a concept level.

**`9_2 Ansible in Operations`** — Lab: `lab-9_2_1-rolling-patch-with-serial` (patch a group of lab VMs in batches with `serial`, `max_fail_percentage`, pre/post health checks).
- `9_2_1 Dynamic Inventory`: inventory plugins (OpenStack, libvirt, constructed); caching; grouping by metadata.
- `9_2_2 Check Mode Diff and Testing with Molecule and ansible-lint`: `--check`, `--diff`; ansible-lint; Molecule scenarios; testing roles against VMs/containers.
- `9_2_3 Rolling Changes Error Handling and Performance`: `serial`, `max_fail_percentage`, `any_errors_fatal`, `delegate_to`, `run_once`; strategies; forks; SSH pipelining; fact caching.
- `9_2_4 Provisioning and Configuring Servers End to End`: from unattended install (link `11_2_4`) to Ansible baseline (users, SSH, chrony, firewall, monitoring agent); bootstrap problem (Python on the host); ansible-pull vs push.

**`9_3 Terraform and OpenTofu`** — Lab: `lab-9_3_1-terraform-openstack-project` (Terraform/OpenTofu creates network, router, security group, keypair and instances in the lab OpenStack; remote state; drift detection).
- `9_3_1 Terraform Core Workflow and State`: init/plan/apply/destroy; state file purpose and contents; dependency graph; licensing change and the OpenTofu fork.
- `9_3_2 Providers Resources Data Sources and Modules`: providers and version constraints; resources vs data sources; variables/outputs/locals; modules and composition; `for_each`/`count`.
- `9_3_3 Remote State Locking Drift and Import`: backends and locking; `terraform import` / `import` blocks; drift and `plan -refresh-only`; `moved` blocks; workspaces vs separate state.
- `9_3_4 Terraform for OpenStack and libvirt`: OpenStack provider (auth via `clouds.yaml`), typical resources; libvirt provider (community, Tier-2); splitting responsibility between Terraform (create) and Ansible (configure).

**`9_4 Python for Infrastructure Automation`** — no lab (practised by rewriting one Bash script from Linux `3_1_5` in Python).
- `9_4_1 Python Scripting for Operations`: when to move from Bash to Python; virtual environments and packaging a tool; `subprocess` safely (no `shell=True` with user input), `pathlib`, `argparse`, `logging`, `json`/`yaml`; exit codes; calling REST APIs with `requests` (Redfish example, link `11_2_1`).
- `9_4_2 Infrastructure APIs from Python openstacksdk and libvirt`: `openstacksdk` with `clouds.yaml` (list servers, find a flavor, create a port); libvirt Python bindings (list domains, read state); writing an inventory or report script; idempotency and retries.

**Overlap rules (Domain 9)**: Bash scripting is owned by Linux `3_1_5`; `9_4_1` links to it. `9_2_4` links to `11_2_4` for unattended installs.

---

## 5. Claims to Verify (Hand to the Lesson's Author, Do Not Teach as Written)

Leads, not findings. Each one is version-dependent, popular-but-shaky, or easy to get wrong. The author **does not copy them as written**: it states the version, avoids absolute wording, leaves out any number it is not sure of, and lists the claim under "Uncertain claims" in its report. The learner may then ask for an on-demand verification.

| Topic | Statement to check | Why |
| :--- | :--- | :--- |
| 10_1 | XFS cannot be shrunk | Check `xfs_growfs(8)` and current XFS docs. |
| 10_1 | Btrfs RAID 5/6 is not recommended for production | Check the Btrfs docs status page; state the kernel version. |
| 10_1 | Default I/O scheduler for NVMe is `none` | Distro/kernel dependent. Check docs.kernel.org block docs and state the source. |
| 10_2 | RAID 5 on large disks is unsafe because of URE rates (for example "1 in 10^14 bits") | URE figures come from drive datasheets, not a standard. Teach the reasoning; any number must cite a specific datasheet or be removed. |
| 10_2 | md RAID 5/6 has a write hole; `--consistency-policy=ppl` or a journal device closes it | Check `md(4)`, `mdadm(8)` and docs.kernel.org md pages. |
| 10_3 | RAIDZ expansion is available from OpenZFS 2.3 | Check the OpenZFS release notes (GitHub, Tier-2) and the `zpool-attach(8)` man page. |
| 10_3 | ZFS needs an HBA in IT mode, never a hardware RAID volume | Check the OpenZFS hardware documentation for the exact wording. |
| 10_3 | ARC defaults to half of RAM on Linux; a SLOG only helps synchronous writes | Check the OpenZFS module parameters page (`zfs_arc_max`) for the current default and version. |
| 10_3 | ZFS is not in the mainline kernel because of the CDDL licence | Check openzfs.github.io for how the project states it. Do not give legal opinions. |
| 10_4 | NFSv4 uses only TCP port 2049 and no rpcbind | Check `nfs(5)` / `nfsd(7)`; NFSv3 differs. |
| 10_5 | The current Ceph stable release name and number; cephadm is the recommended deployment tool; ceph-ansible status | Check docs.ceph.com releases and install pages at research time. |
| 10_5 | Replicated pool defaults `size=3`, `min_size=2`; PG autoscaler on by default; target PGs per OSD value | Check docs.ceph.com pool and PG pages; state the release. |
| 10_5 | FileStore was removed in a recent release; BlueStore is the default | Check the release notes for the release that removed FileStore. |
| 11_1 | Per-lane PCIe bandwidth per generation; SATA 6 Gb/s; SAS 12G/24G | PCI-SIG, T10 and SATA-IO specs are not freely openable (cite-only). Find an openable Tier-1 page (kernel docs, vendor-neutral spec summaries from the standards body) or mark `UNVERIFIED` with a label. |
| 11_1 | SAS controllers accept SATA drives but SATA controllers do not accept SAS drives | Find an openable source; otherwise remove. |
| 11_2 | IPMI 2.0 RAKP lets an attacker retrieve password hashes; Redfish is the DMTF successor | Check dmtf.org (Redfish) and a CVE/NVD entry for the IPMI issue. |
| 12_1 | KVM is a type-1 hypervisor | Classification is argued both ways. Teach how linux-kvm.org / Red Hat docs describe it, and say it is a classification debate. |
| 12_2 | Default libvirt network is NAT on `virbr0` with `192.168.122.0/24`; modular daemons (`virtqemud`) replaced `libvirtd` on recent distros | Check libvirt.org (networking, daemons pages) and the distro docs; state versions. |
| 12_3 | 1 GiB hugepages must be reserved at boot | Check docs.kernel.org `hugetlbpage`. |
| 11_1 | Podman supports CDI devices (`--device nvidia.com/gpu=all`) and the NVIDIA Container Toolkit generates the CDI spec | Version dependent. Check docs.podman.io and the NVIDIA Container Toolkit docs (vendor Tier-1 for its own product); state versions. |
| 12_4 | Quadlet is available from Podman 4.4 and is the recommended replacement for `podman generate systemd` | Check docs.podman.io `podman-systemd.unit(5)` and the `podman-generate-systemd` deprecation note. |
| 13_1 | RHEL 9 deprecated ifcfg files and network-scripts; NIC teaming is deprecated in favour of bonding | Check docs.redhat.com RHEL 9 and RHEL 10 release notes / networking guides. |
| 13_1 | Bonding mode 802.3ad needs LACP on the switch; active-backup needs no switch config | Check docs.kernel.org `networking/bonding`. |
| 13_2 | STP/RSTP behaviour from IEEE 802.1D/802.1Q | IEEE specs are cite-only. Prove from openable sources (kernel bridge docs, vendor-neutral docs) or mark `UNVERIFIED`. |
| 13_4 | OVN uses Geneve as its default encapsulation; OVN NB/SB databases support RAFT clustering | Check docs.ovn.org. |
| 13_5 | VRRPv3 (RFC 5798) and keepalived defaults (advert interval, preemption) | Check RFC 5798 and keepalived.org manual. |
| 14_1 | Current OpenStack release name/number, two releases per year, SLURP every other release | Check releases.openstack.org and governance.openstack.org at research time. |
| 14_1 | Fernet is the default Keystone token provider | Check docs.openstack.org/keystone for the current release. |
| 14_2 | Every Nova deployment uses cells v2 with `cell0` | Check docs.openstack.org/nova cells page. |
| 14_3 | ML2/OVN is the default backend in DevStack and the recommended one; the Linux bridge mechanism driver is deprecated or removed | Check Neutron docs and release notes; state the release. |
| 14_5 | Kolla-Ansible and OpenStack-Ansible are official deployment projects; TripleO was retired; supported host OS per release | Check governance.openstack.org and each project's support matrix. |
| 9_1 | `ansible-core` vs `ansible` package split; Python version needed on managed nodes | Check docs.ansible.com release and installation pages. |
| 9_3 | Terraform moved to BSL 1.1 in 2023 (from v1.6); OpenTofu is a Linux Foundation fork | Check hashicorp.com/blog (official) and opentofu.org. |
| 15_1 | CIS Benchmarks need registration to download; firewalld uses nftables as default backend | CIS is cite-only (registration); use SCAP Security Guide content as openable source. Check firewalld.org docs. |

---

## 6. File Templates

### 6.1 Lesson file: 7 sections

```markdown
# <N_M_P> <Lesson Title>

> **Khóa học**: Cloud DevOps Basic — Infrastructure (<Domain short name>)
> **Phân nhóm**: <Domain folder name> › <Topic folder name>
> **Chủ đề**: <one line>
> **Phiên bản áp dụng**: <for example RHEL 9 / Ubuntu 24.04, kernel 6.x, OpenZFS 2.x, Ceph <release>, libvirt x.y, OVN 2x.yy, OpenStack 20xx.x>
> **Trạng thái**: Đã viết (<WRITE id>, <dd-mm-yyyy>)   <!-- becomes "Đã kiểm chứng (verifier PASS, <date>)" only after an on-demand verification -->
> **Phạm vi**: [Topic README](./README.md#ANCHOR) · **Checkpoint của người học**: [CHECKLIST](<../../CHECKLIST.md#ANCHOR>)

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)
## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)
## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)
## 4. Thực Hành (Hands-on)
## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)
## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)
## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)
```

`AGENTS.md` section 5 describes an Azure-CLI lesson; this track uses the squad's 7-section template because it is not Azure.

### 6.2 Section 4 (Hands-on) for this track
- Linux CLI on a lab VM: `lsblk`, `lvm`, `mdadm`, `zpool`/`zfs`, `exportfs`, `targetcli`, `iscsiadm`, `multipath`, `fio`, `ceph`/`cephadm`, `virsh`/`virt-install`/`qemu-img`, `nmcli`, `ip`/`bridge`, `ovs-vsctl`/`ovs-ofctl`/`ovs-appctl`, `ovn-nbctl`/`ovn-sbctl`/`ovn-trace`, `openstack` CLI, `kolla-ansible`, `ansible-playbook`, `terraform`/`tofu`, `smartctl`, `ipmitool`, `oscap`, `semanage`, `firewall-cmd`.
- State the distro family and version when commands, packages or paths differ (RHEL family vs Debian/Ubuntu).
- Commands that change system state carry `> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)`. Commands that destroy data (`mdadm --create`, `zpool create`, `wipefs`, `mkfs`, `ceph osd purge`) also carry `> ⚠️ Xóa dữ liệu trên đĩa được chỉ định`.
- Prefer examples from Tier-1 pages (man7 `EXAMPLES`, OpenZFS, Ceph, libvirt, OVN, OpenStack docs) and cite the page.
- Point to the topic's lab.
- **Code policy**: the squad does not execute anything. Code not taken from a cited Tier-1 example carries `> ⚠️ Chưa chạy thử (not executed by the squad)`. Example output is marked illustrative.

### 6.3 Lessons section added to the topic README (partial edit, before `## 🧪 Labs`)

```markdown
## 📂 Bài Học Chi Tiết (Lessons)

| Bài | Mục tiêu một dòng | Trạng thái |
| :--- | :--- | :--- |
| [10_2_1 RAID Levels and Parity](<./10_2_1 RAID Levels and Parity.md>) | ... | Đã viết (dd-mm-yyyy) |
```

### 6.4 Topic README (SCAFFOLD)

```markdown
# <N_M> <Topic Title>

> **Khóa học**: Cloud DevOps Basic — Infrastructure · **Domain**: <Domain folder name>
> **Trạng thái**: Bài học: 0/<n>; Lab: Định nghĩa
> **Lộ trình track**: [infra README](<../../README.md>)

## Topic này dạy gì? (What & Why)        <- 2-4 sentences, why this matters for a private-cloud infrastructure role; no facts beyond the scope bullets
## Phạm vi từng bài (Lesson Scope)
### <N_M_P> <Lesson Title>
- <scope bullets copied verbatim from plan section 4>
## Liên kết với phần đã học (Overlap)    <- the overlap rules from plan section 4 as relative links
## 🧪 Labs
### <lab id>
- Mục tiêu / Các bước chính / Checkpoint, from the lab line in plan section 4. Trạng thái: Định nghĩa
```

### 6.5 Track README (SCAFFOLD)
Title, one paragraph on the target role (no company name), a Mermaid roadmap of the section 2 order, a table `Domain | Topic (linked) | Số bài | Trạng thái`, the lab environment description from section 3.3, and a link to `CHECKLIST.md`.

### 6.6 Learner CHECKLIST (SCAFFOLD)
One `## <N_M> <Topic Title>` heading per topic with 3–6 `- [ ] Tôi có thể …` checkpoints phrased as skills (explain, configure, troubleshoot), no numbers or version facts. A short note at the top: "File này do người học tự đánh dấu; squad không chỉnh sửa."

---

## 7. Source Policy for This Track

| Area | Tier-1 sources (open the page) |
| :--- | :--- |
| Linux kernel, block, md, bonding, bridge, hugepages, VFIO, IOMMU, EDAC | `docs.kernel.org`, `man7.org/linux/man-pages`. Tier-2: `git.kernel.org`, `github.com/torvalds/linux` |
| Distro administration (LVM, XFS, NetworkManager, SELinux, firewalld, multipath, iSCSI, Kickstart) | `docs.redhat.com` (RHEL product docs), `documentation.ubuntu.com/server`, `manpages.debian.org`, `networkmanager.dev` / NetworkManager man pages, `firewalld.org/documentation`, `github.com/SELinuxProject` (Tier-2) |
| Filesystems and storage | `openzfs.github.io/openzfs-docs` (Tier-2 for release notes: `github.com/openzfs/zfs`), `btrfs.readthedocs.io`, `xfs.wiki.kernel.org` / XFS man pages, `docs.ceph.com`, `fio.readthedocs.io`, `linux-nfs.org`, `www.smartmontools.org`, `nvmexpress.org` (openable specs only) |
| Hardware and firmware | `www.dmtf.org` (Redfish), `uefi.org/specifications`, `docs.kernel.org` (PCI, AER, EDAC). PCI-SIG, T10 (SAS), SATA-IO and IEEE specs are **cite-only**: a claim sourced only from them stays `UNVERIFIED` and is labelled. Vendor server manuals (Dell, HPE, Supermicro, Lenovo) may illustrate a concept and must be labelled vendor-specific. |
| Virtualization | `libvirt.org`, `www.qemu.org/docs`, `linux-kvm.org`, `cloudinit.readthedocs.io`, `docs.podman.io`, `github.com/containers/*` docs (Tier-2) |
| Networking | `docs.openvswitch.org`, `docs.ovn.org`, `www.rfc-editor.org` / `datatracker.ietf.org` (RFC 4271 BGP, 5798 VRRP, 7348 VXLAN, 8926 Geneve, 5905 NTP), `keepalived.org/manpage.html` and its docs, `docs.haproxy.org`, `bind9.readthedocs.io`, `unbound.docs.nlnetlabs.nl`, `chrony-project.org/documentation.html`, `clusterlabs.org/projects/pacemaker/doc` |
| OpenStack | `docs.openstack.org` (each service's admin and install guides, Kolla-Ansible, OpenStack-Ansible, DevStack), `releases.openstack.org`, `governance.openstack.org`. Tier-2: `opendev.org/openstack/*` |
| GPUs and monitoring | `docs.nvidia.com/datacenter/cloud-native/container-toolkit` and `docs.nvidia.com/deploy` (vendor Tier-1 for its own products, labelled vendor-specific), `prometheus.io/docs`. Tier-2: `github.com/prometheus/node_exporter`, `github.com/prometheus-community` exporters. |
| Python | `docs.python.org/3`, `docs.openstack.org/openstacksdk`, `libvirt.org/python.html`, `requests.readthedocs.io`. |
| IaC and compliance | `docs.ansible.com`, `ansible.readthedocs.io` (Molecule, ansible-lint), `developer.hashicorp.com/terraform`, `www.hashicorp.com/blog` (official), `opentofu.org/docs`, `registry.terraform.io` provider docs, `www.open-scap.org`, `github.com/ComplianceAsCode/content` (Tier-2), `gitlab.com/cryptsetup/cryptsetup` (Tier-2), `nvd.nist.gov` (CVE entries) |
| Not evidence | Blogs, Medium, dev.to, vendor marketing, Stack Overflow, Reddit, forums, AI summaries, search snippets. Arch Wiki and Red Hat Customer Portal solution articles only as labelled Tier-3 illustration. |

---

## 8. Out of Scope

- Kubernetes, Helm and GitLab CI (container track). Kubernetes appears only as a one-sentence comparison where useful.
- Public cloud services (Azure, AWS) beyond one comparison sentence in `14_1_1`.
- Vendor-specific switch configuration (Cisco, Arista, Juniper CLI). `13_2` stays vendor-neutral.
- Running labs, creating VMs, or installing anything on the learner's machine.
- Editing `infra/CHECKLIST.md` after SCAFFOLD, and touching `cloud_devops_basic/data-platform/9 Domain 9 - Ansible/`.
- Git and version control. The learner manages them.

---

## 9. Definition of Done and Metrics

A DoD item is a gate. A metric is reported but never blocks on its own. No item requires a verifier.

### 9.1 SCAFFOLD DoD
- [ ] All 7 domain folders and 27 topic folders exist with the exact names from sections 1 and 4.
- [ ] Each topic README follows 6.4, lists every lesson of section 4 with its bullets verbatim, and defines its lab (or says "no lab").
- [ ] `infra/README.md` (6.5) and `infra/CHECKLIST.md` (6.6) exist; every link resolves.
- [ ] No lesson file was created. The checker exits `0` on `cloud_devops_basic/infra`.

### 9.2 Lesson DoD (each of the 133 lesson files)
- [ ] Exact path and name from section 4. Header from 6.1 complete, including **Phiên bản áp dụng**; both header links resolve.
- [ ] All 7 sections present, in order, none empty.
- [ ] Every scope bullet is explained in section 1, or listed as out of scope with a reason.
- [ ] At least 1 analogy (section 2) and at least 1 Mermaid diagram (section 3).
- [ ] Section 4 has at least 1 command or config snippet, follows 6.2 and carries the code-policy labels.
- [ ] Section 5 has at least 2 production gotchas.
- [ ] Section 6 has 2 to 3 scenario questions with answers in `<details>`; at least one is an English interview-style question.
- [ ] Section 7 has at least 2 links to specific Tier-1 pages and no `generic homepage citation` warning.
- [ ] `evidence.py lesson <file>` (draft mode) exits `0`: ≤ 24 KB, 12–25 claim ids, 0 untagged factual lines.
- [ ] Header `Trạng thái` is `Đã viết (<WRITE id>, <date>)`.
- [ ] The checker exits `0` with `--online --only "<file>"`.
- [ ] Facts from cite-only specs (PCI-SIG, T10, SATA-IO, IEEE, CIS) are labelled as such inline.
- [ ] Every section 5 claim for the lesson is handled as section 5 says and listed in the report.

### 9.3 Topic DoD
- [ ] Every lesson meets 9.2.
- [ ] Topic README has the 6.3 lessons table and an updated header; any corrected scope bullet is reported.
- [ ] `infra/README.md` shows the new status. The checker exits `0` on `cloud_devops_basic/infra` with `--online`.
- [ ] The teacher taught the topic and posted the final report.

### 9.4 Lab DoD
Same as `cloud_devops_basic-container-plan.md` section 9.3, except the verifier item, with the environment rules of section 3.3 here.

### 9.5 Run Metrics

| Metric | Target |
| :--- | :--- |
| Lesson progress (run, and track-wide out of 133) | 100% of the run at close |
| Author send-backs at G1 | report only |
| Uncertain claims listed by authors | report only (the learner decides whether to verify) |
| Section 5 claims handled (run, and track-wide out of 34) | all claims of the run |
| Scope bullets corrected | report only |
| Checker result | exit 0, 0 errors |
