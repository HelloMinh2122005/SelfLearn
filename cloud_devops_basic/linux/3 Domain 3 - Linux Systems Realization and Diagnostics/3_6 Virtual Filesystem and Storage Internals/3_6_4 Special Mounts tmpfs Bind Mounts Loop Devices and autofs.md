# 3_6_4 Special Mounts: tmpfs, Bind Mounts, Loop Devices & autofs

> **Khóa học**: Cloud DevOps Basic — Linux Realization
> **Phân nhóm**: 3 Domain 3 - Linux Systems Realization and Diagnostics › 3_6 Virtual Filesystem and Storage Internals
> **Chủ đề**: Các kiểu mount đặc biệt trong Linux: `tmpfs`, bind mount & mount propagation, loop device và tự động gắn kết NFS theo nhu cầu (`autofs` / `systemd.automount`)
> **Trạng thái**: Đã viết (WRITE-CDB-3_6_4, 05-12-2026)
> **Checklist đối chiếu**: [3_6_4](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items)

Thông thường khi nhắc đến `mount`, ta nghĩ tới gắn phân vùng đĩa vật lý vào cây thư mục. Nhưng tầng **VFS (Virtual Filesystem)** của Linux còn cho phép gắn bộ nhớ RAM (`tmpfs`), gắn lại một nhánh thư mục có sẵn (`bind mount`), đọc tệp ảnh đĩa như ổ cứng thật (`loop device`), hoặc chỉ kết nối NFS khi có truy cập (`autofs` / `systemd.automount`).

> **Phạm vi**: Phân vùng đĩa và `/etc/fstab` cơ bản thuộc bài `3_6_3` (`./3_6_3 Block Devices Mounting and fstab.md`). NFS server và iSCSI thuộc bài `10_4` (ở đây chỉ xét client NFS). Mount namespace thuộc bài `3_8_2`.

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

### 1.1 `tmpfs` (và sự khác biệt với `ramfs`)

**`tmpfs`** là hệ thống tệp tạm trong bộ nhớ ảo (virtual memory): dữ liệu nằm trong **page cache** của kernel và có thể đẩy ra **swap** khi thiếu RAM vật lý. <!-- ev: C4.1 -->

- **Cấp phát động & giới hạn `size=`**: `tmpfs` chỉ cấp phát bộ nhớ theo dung lượng thực ghi; khi bỏ qua `size=`, giới hạn mặc định là **50% RAM vật lý**. <!-- ev: C4.2 -->
- **Khác biệt với `ramfs`**: `ramfs` cũng dùng page cache nhưng bỏ qua `size=` (không giới hạn dung lượng) và **không swap được**; ghi tràn `ramfs` có thể làm cạn kiệt toàn bộ RAM và treo hệ thống, trong khi `tmpfs` chặn ghi với lỗi `ENOSPC`. <!-- ev: C4.3 -->
- **Nơi dùng phổ biến**: Trên các distro dùng `systemd`, `tmpfs` thường được gắn ở `/run` (trạng thái runtime), `/dev/shm` (POSIX shared memory) và thường gặp ở `/tmp` tùy distro. <!-- ev: C4.4 -->

### 1.2 Bind Mounts (`mount --bind`) & Read-Only Remount

**Bind mount** gắn một nhánh thư mục (hoặc một tệp) đã có sẵn sang vị trí khác trên VFS để cùng dữ liệu xuất hiện ở hai đường dẫn. <!-- ev: C4.5 --> Khác với symlink vốn dễ gãy khi vào `chroot`/container, bind mount thao tác trực tiếp trên cấu trúc gắn kết của VFS. <!-- ev: C4.5 -->

- **`--bind` vs `--rbind`**: `mount --bind /src /dst` chỉ gắn thư mục `/src` mà không mang theo các submount lồng bên trong; `mount --rbind` sao chép đệ quy cả các submount con. <!-- ev: C4.7 -->
- **Khóa chỉ đọc (`ro`) trong 2 bước**: Trong syscall `mount(2)`, cờ `MS_BIND` bỏ qua cờ `MS_RDONLY` ở lần gắn đầu. <!-- ev: C4.6 --> Để khóa chỉ đọc riêng điểm đích mà không ảnh hưởng thư mục gốc, cần chạy hai bước: `mount --bind /src /dst` rồi `mount -o remount,ro,bind /dst` (một số bản `util-linux` mới tự tách hai bước khi truyền `-o bind,ro`, nhưng viết hai bước bảo đảm tương thích mọi hệ thống). <!-- ev: C4.6 -->

### 1.3 Mount Propagation (`shared`, `private`, `slave`, `unbindable`)

Khi nhiều bind mount hoặc container dùng chung cây thư mục, **Mount Propagation** quyết định việc gắn/tháo mount con có lan truyền sang các điểm gắn liên kết hay không, cấu hình bằng `mount --make-shared`, `--make-private`, `--make-slave`, `--make-unbindable` (và dạng đệ quy `--make-r*`). <!-- ev: C4.8 -->

<!-- ev: C4.9 -->
| Trạng thái | Cờ lệnh | Hướng lan truyền sự kiện mount | Ý nghĩa |
| :--- | :--- | :--- | :--- |
| **Shared** | `--make-shared` | Hai chiều trong **peer group** | Mount ở A thì B thấy và ngược lại. |
| **Private** | `--make-private` | Không lan truyền | Cô lập hoàn toàn giữa các điểm mount. |
| **Slave** | `--make-slave` | Một chiều Master $\rightarrow$ Slave | Nhận mount từ Master; mount trong Slave không đẩy ra Master. |
| **Unbindable** | `--make-unbindable` | Không lan truyền + cấm bind | Tránh lặp đệ quy khi bind thư mục cha. |

- **Kiểm tra trạng thái**: Kernel ghi nhãn `shared:<id>`, `master:<id>`, hoặc `unbindable` trong các trường tùy chọn của `/proc/self/mountinfo` (vắng nhãn là `private`). <!-- ev: C4.10 --> Lệnh `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS,PROPAGATION` hiển thị trực tiếp cột này. <!-- ev: C4.20 -->
- **Vì sao Container Runtime cần `shared` và `rslave`**: Trên hệ thống dùng `systemd`, `/` mặc định là `shared`; container thường cô lập bằng `rprivate`/`rslave`, nhưng plugin lưu trữ (CSI/FUSE trong Docker, Podman, Kubernetes) cần bind mount **`shared`/`rshared`** để mount bên trong container lan ra host và **`rslave`** cho pod sử dụng volume nhận mount từ host mà không phát tán ngược lại. <!-- ev: C4.11 -->

### 1.4 Loop Devices (`losetup`, `mount -o loop`)

**Loop device** (`/dev/loopN`) là thiết bị khối giả lập ánh xạ một tệp tin thường (`.iso`, `.img`) thành block device để kernel mount hệ thống tệp bên trong như đĩa vật lý. <!-- ev: C4.12 -->

- `mount -o loop image.iso /mnt` tự tìm `/dev/loopN` trống, gắn ảnh và mount lên `/mnt` (tự tháo loop khi `umount`). <!-- ev: C4.13 -->
- Với tệp ảnh có nhiều phân vùng, dùng `losetup -fP --show disk.img` để tìm thiết bị trống (`-f`), quét bảng phân vùng (`-P`) tạo các node `/dev/loopNp1`, `/dev/loopNp2`, và in tên thiết bị (`--show`). <!-- ev: C4.13 --> Sau khi `umount`, giải phóng thiết bị bằng `losetup -d /dev/loopN`. <!-- ev: C4.14 -->

### 1.5 On-Demand NFS Client Mounting: `autofs` vs `systemd.automount`

Gắn NFS tĩnh lúc boot dễ làm treo/chậm khởi động khi NFS server mất kết nối, còn tiến trình truy cập điểm NFS đứt kết nối dễ kẹt ở trạng thái `D`. <!-- ev: C4.15 --> On-demand mounting trì hoãn kết nối mạng tới đúng lúc có tiến trình truy cập thư mục. <!-- ev: C4.15 --> Cả `autofs` và `systemd.automount` đều đặt một trigger kernel `autofs` tại thư mục đích; khi tiến trình mở tệp, kernel tạm dừng tiến trình đó, gọi user-space gắn NFS thật rồi cho tiến trình chạy tiếp. <!-- ev: C4.18 -->

<!-- ev: C4.16 ev: C4.17 -->
| Tiêu chí | `autofs` (`/etc/auto.master`) | `systemd.automount` (`x-systemd.automount`) |
| :--- | :--- | :--- |
| **Điều phối** | Dịch vụ nền `autofs` (`automount`). | Tích hợp sẵn trong `systemd` qua `systemd-fstab-generator`. |
| **Cấu hình** | `/etc/auto.master` trỏ tới **indirect map** (nhiều thư mục con động) hoặc **direct map** (`/-`). | Thêm `noauto,x-systemd.automount` vào `/etc/fstab` (hoặc cặp unit `.mount`/`.automount`). |
| **Ngắt khi rảnh** | Cấu hình `--timeout` / `timeout=` để tự `umount`. | Dùng `x-systemd.idle-timeout=<giây>` (hoặc `TimeoutIdleSec=`). |

*Nâng cao: có thể bỏ qua ở lần đọc đầu* — Trong `/etc/fstab`, nên kết hợp `noauto,x-systemd.automount,nofail` rồi chạy `systemctl daemon-reload` và khởi động lại unit `.automount` tương ứng để áp dụng cấu hình mới. <!-- ev: C4.19 -->

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Hãy ví VFS của Linux như một **xưởng làm việc kỹ thuật** với 4 công cụ đặc biệt:

1. **`tmpfs` — Chiếc bảng trắng xóa sạch khi mất điện**: Viết cực nhanh và có khung giới hạn rõ ràng (`size=`); viết đầy bảng thì báo hết chỗ chứ không vẽ tràn ra cả sàn xưởng như `ramfs`. Tắt máy là mất sạch dữ liệu.
2. **Bind Mount & Propagation — Cánh cổng gương thông phòng**: Thay vì bê tủ hồ sơ từ Phòng A sang Phòng B, bạn mở cổng thông thẳng tới tủ (`mount --bind`). Khóa chỉ đọc (`remount,ro,bind`) giống lắp tấm kính bên Phòng B: xem được nhưng không sửa được, còn Phòng A vẫn sửa bình thường. Propagation quy định đặt thêm hộp ở Phòng A thì Phòng B có tự thấy không (`shared`, `private`, `slave`).
3. **Loop Device — Ổ đĩa CD ảo**: Tệp `.iso` hay `.img` giống bản thiết kế đĩa nén trong một tệp phẳng; `losetup` tạo ra ổ đọc ảo (`/dev/loopN`) để hệ điều hành đọc phân vùng bên trong như đĩa thật.
4. **`autofs` / `systemd.automount` — Đèn hành lang cảm biến**: Thay vì bật kết nối tới kho hàng NFS ngay từ lúc mở cầu dao (boot), cảm biến giữ cửa hành lang ở trạng thái chờ; chỉ khi có người bước vào mới bật kết nối, hết người qua lại thì tự tắt.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Sơ đồ kiến trúc bốn kiểu mount đặc biệt và luồng kích hoạt khi truy cập điểm gắn theo nhu cầu:

```mermaid
flowchart LR
    VFS["Linux VFS Mount Tree"] --> TMP["tmpfs (/run, /dev/shm)<br/>Page Cache + Swap, gioi han size="]
    VFS --> BIND["Bind Mount (/dst)<br/>Cung dentry/inode voi /src<br/>shared / private / slave"]
    VFS --> LOOP["Loop Mount (/mnt/iso)<br/>FS Driver -> /dev/loopN -> .iso/.img"]
    VFS --> AUTO["On-demand Mount (/mnt/nfs)<br/>Kernel autofs trigger -> NFS4"]
```

```mermaid
sequenceDiagram
    participant App as "Tien trinh (App)"
    participant VFS as "Kernel VFS + autofs"
    participant Daemon as "systemd / automountd"
    participant NFS as "NFS Server"

    Note over VFS: /mnt/nfs giu autofs trigger
    App->>VFS: ls /mnt/nfs/data.txt
    VFS-->>App: Tam dung tien trinh
    VFS->>Daemon: Yeu cau mount NFS
    Daemon->>NFS: mount -t nfs4 server:/share /mnt/nfs
    NFS-->>Daemon: Thanh cong
    Daemon-->>VFS: San sang
    VFS-->>App: Nha tien trinh va tra du lieu
```

---

## 4. Thực Hành (Hands-on)

Các ví dụ minh họa dưới đây áp dụng cho môi trường dùng `util-linux` (`mount`, `losetup`, `findmnt`) và `systemd` (ví dụ Ubuntu 24.04 LTS hoặc RHEL 9). <!-- ev: C4.20 -->

> ⚠️ **Lưu ý chính sách**: Đầu ra dưới đây là **ví dụ minh họa (illustrative output — not executed by the squad)**.
> ⚠️ **Chỉ chạy trên VM thử nghiệm (lab VM only)**: Các lệnh sau thay đổi trạng thái mount, thiết bị loop và cấu hình hệ thống.

### Lab 1: Tạo `tmpfs` giới hạn 64 MiB và kiểm tra qua `findmnt`

<!-- ev: C4.2 C4.3 C4.20 -->
```bash
sudo mkdir -p /mnt/ramdisk
sudo mount -t tmpfs -o size=64M,noexec,nosuid tmpfs /mnt/ramdisk
findmnt -T /mnt/ramdisk -o TARGET,SOURCE,FSTYPE,SIZE,OPTIONS
```

Đầu ra minh họa (illustrative output):
```text
TARGET       SOURCE FSTYPE SIZE OPTIONS
/mnt/ramdisk tmpfs  tmpfs   64M rw,nosuid,noexec,relatime,inode64
```
`size=64M` chặn ghi quá 64 MiB để tránh ăn hết RAM như `ramfs`, sau đó dọn bằng `sudo umount /mnt/ramdisk`. <!-- ev: C4.2 C4.3 -->

### Lab 2: Bind Mount chỉ đọc hai bước & kiểm tra Propagation

<!-- ev: C4.6 C4.8 C4.10 C4.20 -->
```bash
sudo mkdir -p /srv/shared-data /mnt/readonly-view
sudo mount --bind /srv/shared-data /mnt/readonly-view
sudo mount -o remount,ro,bind /mnt/readonly-view
findmnt -o TARGET,SOURCE,OPTIONS,PROPAGATION /mnt/readonly-view
sudo mount --make-private /mnt/readonly-view
grep "/mnt/readonly-view" /proc/self/mountinfo
```

Đầu ra minh họa (illustrative output):
```text
TARGET             SOURCE                      OPTIONS                       PROPAGATION
/mnt/readonly-view /dev/vda1[/srv/shared-data] ro,relatime,errors=remount-ro shared
142 28 252:1 /srv/shared-data /mnt/readonly-view ro,relatime - ext4 /dev/vda1 rw
```
Dòng `mountinfo` không có `shared:<id>` hay `master:<id>` trước dấu `-` xác nhận điểm gắn đã chuyển sang `private`; dọn bằng `sudo umount /mnt/readonly-view`. <!-- ev: C4.9 C4.10 -->

### Lab 3: Gắn tệp ảnh đĩa có phân vùng bằng `losetup -fP`

<!-- ev: C4.12 C4.13 C4.14 -->
```bash
truncate -s 100M /tmp/disk.img
echo 'type=83' | sfdisk /tmp/disk.img
LOOP_DEV=$(sudo losetup -fP --show /tmp/disk.img)
lsblk "$LOOP_DEV"
sudo losetup -d "$LOOP_DEV" && rm -f /tmp/disk.img
```

Đầu ra minh họa (illustrative output):
```text
NAME      MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop5       7:5    0  100M  0 loop
└─loop5p1   7:6    0   99M  0 part
```
Cờ `-P` giúp kernel đọc bảng phân vùng tạo `loop5p1` để format/mount như đĩa thật, và `losetup -d` giải phóng thiết bị sau khi xong. <!-- ev: C4.13 C4.14 -->

### Lab 4: Cấu hình `x-systemd.automount` trong `/etc/fstab`

<!-- ev: C4.17 C4.18 C4.19 C4.20 -->
```bash
sudo mkdir -p /mnt/nfs-share
# Thêm vào /etc/fstab:
# 192.168.56.10:/srv/nfs/data  /mnt/nfs-share  nfs4  noauto,x-systemd.automount,x-systemd.idle-timeout=60,nofail  0  0
sudo systemctl daemon-reload
sudo systemctl restart mnt-nfs\\x2dshare.automount
findmnt /mnt/nfs-share
```

Đầu ra minh họa (illustrative output):
```text
TARGET         SOURCE  FSTYPE OPTIONS
/mnt/nfs-share systemd autofs rw,relatime,fd=58,pgrp=1,timeout=60,minproto=5,maxproto=5,direct
```
Trước khi có truy cập, `FSTYPE` là `autofs`; khi có tiến trình mở `/mnt/nfs-share`, `systemd` mới gắn `nfs4` và tự `umount` sau 60 giây nhàn rỗi. <!-- ev: C4.17 C4.18 -->

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

- **Tránh `ramfs` và luôn đặt `size=` cho `tmpfs`**: `ramfs` bỏ qua `size=` và không swap được nên dễ gây cạn RAM treo máy; với `tmpfs`, mặc định chiếm tới 50% RAM vật lý nên cần giới hạn `size=` rõ ràng cho điểm gắn tự tạo. <!-- ev: C4.2 C4.3 C4.4 -->
- **Không `remount,ro` nhầm lên thư mục nguồn**: Khi tạo bind mount chỉ đọc, phải chạy `mount -o remount,ro,bind` trên đường dẫn đích chứ không phải thư mục gốc. <!-- ev: C4.6 -->
- **Cô lập hay chia sẻ sai Mount Propagation**: Quên `--make-rprivate` khi bind vào sandbox sẽ làm rò rỉ mount ra host, trong khi đặt `private` cho thư mục volume của CSI container khiến pod không thấy volume mới gắn từ host. <!-- ev: C4.9 C4.11 -->
- **Rò rỉ dung lượng vì quên `losetup -d`**: Nếu xóa tệp `.img` bằng `rm` trong khi loop device vẫn còn giữ liên kết, dung lượng đĩa chỉ được thu hồi sau khi chạy `losetup -d`. <!-- ev: C4.14 -->
- **Treo boot và tiến trình `D` state do NFS tĩnh**: Luôn dùng `noauto,x-systemd.automount,nofail` cho chia sẻ NFS lẻ trong `/etc/fstab`, hoặc dùng `autofs` indirect map khi cần quản lý nhiều thư mục con động. <!-- ev: C4.15 C4.16 C4.17 C4.19 -->

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1 (Sự cố bộ nhớ):**
Một kỹ sư chạy `mount -t ramfs -o size=512M ramfs /mnt/cache` cho tệp tạm. Khi batch job ghi hơn 512 MiB, máy chủ treo cứng. Nguyên nhân và cách sửa là gì?

<details>
<summary>Đáp án</summary>

`ramfs` bỏ qua `size=` và không hỗ trợ swap nên tiếp tục ăn sạch RAM vật lý trong page cache. Cần đổi sang `mount -t tmpfs -o size=512M tmpfs /mnt/cache` để nhận lỗi `ENOSPC` khi chạm ngưỡng 512 MiB và cho phép kernel swap khi thiếu RAM. <!-- ev: C4.1 C4.2 C4.3 -->

</details>

**Câu 2 (English Interview Question — Container & VFS):**
*"A storage plugin container mounts a volume inside `/var/lib/kubelet/pods/abc/volume`, yet processes on the host cannot see the mounted filesystem. Which VFS mechanism causes this, how do you inspect it, and how do you fix it?"*

<details>
<summary>Đáp án</summary>

Điểm mount đang ở chế độ `private` (hoặc `slave` một chiều) nên sự kiện mount không lan truyền từ container ra host. Kiểm tra bằng `findmnt -o TARGET,PROPAGATION` hoặc trường `shared:<id>` / `master:<id>` trong `/proc/self/mountinfo`, và sửa bằng `shared`/`rshared` trên container plugin (kèm `rslave` cho pod sử dụng volume). <!-- ev: C4.8 C4.9 C4.10 C4.11 C4.20 -->

</details>

**Câu 3 (Tình huống `/etc/fstab` & Boot):**
Máy chủ web gắn NFS backup trong `/etc/fstab` bằng `defaults` bị treo lâu khi boot mỗi lần NAS tắt bảo trì. Bạn sửa `/etc/fstab` thế nào để máy boot tức thì và chỉ kết nối NFS khi có truy cập?

<details>
<summary>Đáp án</summary>

Đổi options thành `noauto,x-systemd.automount,nofail` (kèm `x-systemd.idle-timeout=<giây>` nếu cần tự tháo), sau đó chạy `systemctl daemon-reload` và khởi động lại unit `.automount`. Khi boot, `systemd` chỉ đặt trigger `autofs` cục bộ và chỉ gắn `nfs4` lúc có tiến trình truy cập. <!-- ev: C4.15 C4.17 C4.18 C4.19 -->

</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [Tmpfs — The Linux Kernel documentation](https://docs.kernel.org/filesystems/tmpfs.html) - Đặc tả `tmpfs` (page cache, swap, mặc định 50% RAM) và so sánh với `ramfs`.
- [Shared Subtrees — The Linux Kernel documentation](https://docs.kernel.org/filesystems/sharedsubtree.html) - Đặc tả peer groups và mount propagation (`shared`, `private`, `slave`, `unbindable`).
- [autofs — The Linux Kernel documentation](https://docs.kernel.org/filesystems/autofs.html) - Cơ chế kernel trigger của `autofs`.
- [mount(8) — Linux manual page (man7.org)](https://man7.org/linux/man-pages/man8/mount.8.html) - Tham chiếu `mount --bind`, `--rbind`, `remount,ro,bind`, `--make-*` và `-o loop`.
- [losetup(8) — Linux manual page (man7.org)](https://man7.org/linux/man-pages/man8/losetup.8.html) - Tham chiếu gắn, quét phân vùng (`-fP`) và tháo loop device (`-d`).
- [findmnt(8) — Linux manual page (man7.org)](https://man7.org/linux/man-pages/man8/findmnt.8.html) - Tra cứu cây mount và cột `PROPAGATION`.
- [proc(5) — Linux manual page (man7.org)](https://man7.org/linux/man-pages/man5/proc.5.html) - Định dạng `/proc/[pid]/mountinfo`.
- [systemd.automount(5) — systemd manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.automount.html) - Đặc tả unit `.automount`.
- [systemd.mount(5) — systemd manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html) - Đặc tả `x-systemd.automount`, `x-systemd.idle-timeout=` và `noauto`/`nofail`.
