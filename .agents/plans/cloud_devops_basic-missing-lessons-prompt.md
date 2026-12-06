@teacher-orchestrator

RUN: 3_6
<!-- One RUN per NEW conversation. Change only this value, in this order.
     A RUN is one or more units separated by spaces (≤ 12 lessons in total).
     "SCAFFOLD" creates the infra track folders and topic READMEs (no lessons).
     Counts in brackets = lessons.

      1. 3_6                [6]   Linux: VFS, inodes, mounts, quotas, udev
      2. SCAFFOLD           [0]   infra track skeleton
      3. 10_2 10_1          [8]   RAID, LVM and filesystems
      4. 10_3 10_4          [11]  ZFS, NAS/SAN, backups
      5. 3_7                [7]   Linux: boot, systemd, GRUB, modules, rescue
      6. 11_1 11_3          [11]  server hardware, hardware health, host monitoring
      7. 3_9                [10]  Linux: diagnostics, perf/eBPF, crash dumps, scenarios
      8. 12_1 12_2          [9]   KVM, libvirt, cloud-init
      9. 13_1 13_3          [9]   Linux host networking, Open vSwitch
     10. 13_4 10_5          [12]  OVN, Ceph
     11. 14_1 14_2          [10]  OpenStack architecture, Nova
     12. 14_3 14_4          [10]  Neutron, storage integration
     13. 14_5 13_5          [12]  OpenStack operations, HA services
     14. 3_1 3_5            [10]  Linux: shell, scripting, packages; memory
     15. 3_2 3_4            [9]   Linux: users, ACLs, PAM, capabilities; signals, IPC
     16. 3_3 3_8 13_2       [11]  Linux: processes, cgroups; data-center network design
     17. 12_3 12_4          [8]   VM performance, Podman hosts, customer delivery
     18. 15_1               [8]   hardening
     19. 9_1 9_2            [10]  Ansible
     20. 11_2 9_3 9_4       [10]  bare-metal provisioning, Terraform, Python
     21. 6_2:5-11           [7]   container image engineering (container track)
     22. 4_1 4_2 4_3 4_4    [11]  Windows (not needed for the infrastructure interview)
     23. 4_5 4_6 4_7        [11]  Windows

     Unit syntax: "3_6" = whole module/topic; "6_2:5-11" = lessons 6_2_5 to 6_2_11. -->

## Mission

Write **every lesson that is still missing** in `cloud_devops_basic/`, one RUN at a time, with **one new `author` per lesson**, all in parallel. Missing on 05-12-2026: Linux Domain 3 (48), the infrastructure track Domains 9–15 (133), container topic 6_2 lessons 6_2_5 to 6_2_11 (7), and Windows Domain 4 (22).

I am preparing for a **Systems Infrastructure Engineer (Linux, Cloud & Platform)** interview in English: Linux administration, storage and RAID, ZFS, Ceph, libvirt, Podman, OVN/Open vSwitch, overlay networks, NAT, DNS, PCI/SATA/SAS, Ansible, Terraform, and a self-hosted private cloud. Lessons must be accurate and practical, and explain mechanisms well enough for "explain how…" and "how would you troubleshoot…" questions.

**Process (05-12-2026)**: author only. Each author writes, checks and closes its own lesson. **Do not start any `verifier`** in this run (`.agents/rules/05-verification-gates.md` section 2). Do not audit or change the status of existing lessons.

This run covers **exactly the `RUN` value above**. When it is done, report and **stop**. I will open a new conversation for the next one.

## Read before you start (once, with `read_file`)
- `AGENTS.md`, `.agents/rules/01`, `03`, `05`, and `.agents/agents/author.md` (so your contracts match what the author expects).
- The manifest for each unit of this RUN:

| Unit | Course | Manifest (read these sections) | Scope of each lesson | `TARGET_FILE` folder |
| :--- | :--- | :--- | :--- | :--- |
| `3_*` (Linux) | `cloud_devops_basic` | `.agents/plans/cloud_devops_basic-plan.md`: override note at the top, 1, 4.3 (names, overlap rules, **OS theory links**), 5 (rows of the module), 6.1–6.4 (`linux` variant), 7 (Linux row) | the item text in `cloud_devops_basic/CHECKLIST.md` + the module section in `cloud_devops_basic/linux/README.md` | `cloud_devops_basic/linux/3 Domain 3 - Linux Systems Realization and Diagnostics/<module folder>/` |
| `4_*` (Windows) | `cloud_devops_basic` | same plan: 1, 4.4, 5, 6.1–6.4 (`windows` variant), 7 (Windows row) | `CHECKLIST.md` item + `cloud_devops_basic/windows/README.md` | `cloud_devops_basic/windows/4 Domain 4 - Windows Systems Realization and Diagnostics/<module folder>/` |
| `9_*` … `15_*` (infra) | `cloud_devops_basic/infra` | `.agents/plans/cloud_devops_basic-infra-plan.md`: 1, 1.1, 3, 4 (names, scope bullets, overlap rules), 5, 6, 7 | the `### N_M_P` bullets in the topic README (created by SCAFFOLD) | path from infra plan sections 1 and 4 |
| `6_2:*` (container) | `cloud_devops_basic/container` | `.agents/plans/cloud_devops_basic-container-plan.md`: override note, 1.1, 4, 5 (6_2 rows), 6, 7 | the `### 6_2_P` bullets in the topic README | `cloud_devops_basic/container/6 Domain 6 - Containers and Kubernetes/6_2 Container Image Engineering/` |

List each target folder once to copy exact names. Do not guess paths.

## Pre-flight
One `author` small job runs `python3 .agents/skills/curriculum-verify/scripts/check_curriculum.py cloud_devops_basic` (offline) and reports errors grouped by folder. Stop and show me only errors inside the folders or `CHECKLIST.md` this RUN will touch. Other errors (on 05-12-2026: 14 missing `container/shared/` files) are pre-existing: list them in the report and continue.

## What to do for this RUN

### `SCAFFOLD`
One `author` small job (`WRITE-INF-SCAFFOLD`) follows infra plan section 3.1: all domain and topic folders, every topic `README.md` (template 6.4, scope bullets and lab definitions copied verbatim), `infra/README.md` (6.5), `infra/CHECKLIST.md` (6.6), then `check_curriculum.py cloud_devops_basic/infra`. It must exit `0`. Show me the tree and the topic table in Vietnamese, then stop.

### Lesson units
1. **Scope**: in your first message, list every lesson file of this RUN (exact path), its scope source, and the manifest section 5 rows that touch it.
2. **Dispatch**: start **one new `author` per lesson**, all at once (`WRITE-CDB-<id>` for Linux/Windows, `WRITE-INF-<id>` for infra, `WRITE-CTR-<id>` for container). Contract (`.agents/agents/teacher-orchestrator.md` section 2), `MODE: new`:
   - `ACCEPTANCE_CRITERIA` as questions the lesson must answer: the mechanism (data structures, on-disk or in-memory layout, data path, state machine, failure and recovery sequence), the commands, flags, config keys and defaults a practitioner uses, and the versions they apply to (kernel, distro family and release, systemd, OpenZFS, Ceph, libvirt/QEMU, OVS/OVN, OpenStack, ansible-core, Terraform/OpenTofu, Podman/Docker, PowerShell edition).
   - The manifest section 5 rows for this lesson, with the instruction: do not copy them as written; state the version, avoid absolute wording, leave out numbers you are not sure of, and list them under "Uncertain claims".
   - `PEDAGOGICAL_BLUEPRINT`: an analogy from something a beginner knows, plus the core message.
   - Links the lesson must contain, as relative paths when the file exists (otherwise the ID only): for Linux, the OS theory lessons from the "Lộ Trình Gộp OS + Linux" table in `cloud_devops_basic/linux/README.md`; for every course, the overlap links from the manifest. Name the owner of shared facts in `OUT_OF_SCOPE`.
   - `CLAIM_PREFIX: C<P>`, `CLAIMS: 12-25`, `SIZE_BUDGET: hard limit 24 KB`, `AUTHORIZED_SOURCES` from the manifest's section 7, `CURRICULUM_DOMAIN: DevOps`, the exact `TARGET_FILE`.
   - `CHECKLIST_FILE`: `cloud_devops_basic/CHECKLIST.md` for Linux and Windows; `none` for infra and container (those checklists belong to me).
   - Section 4 variant from the manifest (distro and versions stated, `> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)`, data-destruction warning where relevant, code-policy labels).
   - Section 6: 2–3 scenario questions, at least one phrased as an English interview question.
   - The author closes the lesson itself (`author.md` section 3): draft check, `--online` link check, header `Đã viết (<WRITE id>, <dd-mm-yyyy>)`, checklist tick if `CHECKLIST_FILE` is set.
3. **Review**: on each report check `DONE`, draft check exit `0`, 0 untagged lines, 12–25 claims, `--online` exit `0`, header and checklist as required. Send a gap back to the same author once. Do not judge facts yourself, and do not start verifiers.
4. **Unit close** (only when this RUN completes a whole module or topic):
   - Linux / Windows module: one `author` small job writes `<module folder>/README.md` from template 6.3 of `cloud_devops_basic-plan.md` (no new facts beyond the module's lessons), adds the 6.4 link line under the module heading in `linux/README.md` or `windows/README.md`, and runs `check_curriculum.py cloud_devops_basic` (no `--only`).
   - Infra topic: one `author` small job adds the lessons table (infra plan 6.3) before `## 🧪 Labs` in the topic README, updates the topic README header and its row in `infra/README.md`, and runs `check_curriculum.py cloud_devops_basic/infra --online`.
   - Container 6_2: one `author` small job adds the lessons section (container plan 6.3) before `## 🧪 Labs` in the 6_2 topic README and updates the topic row in `container/README.md`.
   - Each must report no new `ERROR` caused by this RUN.
5. **Teach**, in Vietnamese with English technical terms: for each module/topic of the RUN the core idea, the analogy, a Mermaid map, and 3 active-recall questions (at least 1 in English as an interview question). For infra and container, tell me which of my `CHECKLIST.md` checkpoints to try ticking myself. **Then stop.**

## Hard rules
- You never search the web and never write files. Authors write.
- **No `verifier` in this run.** If I ask a question about a fact during the run, answer from the lesson; start one verifier only if I explicitly ask you to check it (`.agents/rules/05-verification-gates.md` section 4).
- Cost rules (`.agents/rules/04-squad-orchestration.md` section 2.1): one fresh `author` per lesson, paths instead of pasted content, no polling, stop at the end of the RUN.
- Lessons are in Vietnamese with standard English technical terms. File and folder names are in English, exactly as in the manifests.
- 100% relative links, never `file://` or `/home/...`. Paths contain spaces: use `](<...>)`.
- Existing files (`CHECKLIST.md`, course and topic READMEs) get partial edits only. Never overwrite them, never remove or rename a heading. Never touch `infra/CHECKLIST.md` (after SCAFFOLD) or `container/CHECKLIST.md`.
- Do not change the `Trạng thái` header or checklist ticks of lessons that already exist.
- Do not name the company I am applying to in any file.
- Do not run labs, create VMs, or install anything. Do not run any `git` command.
- If a run cannot finish, stop and report which lessons are done, pending or failed, so the next conversation can resume with the same `RUN`.

## Final report
| Lesson file | WRITE id | Status | Size KB | Claims | Draft check | `--online` | Checklist |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

Then:
- **Uncertain claims** from all authors, grouped by lesson (id + one line). I decide whether to ask for a verification.
- Unit close results, pre-existing checker errors (not fixed), scope bullets an author corrected, and the next `RUN` value from the list above.
