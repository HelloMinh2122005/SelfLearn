# 3_6 Virtual Filesystem and Storage Internals

> **Khóa học**: Cloud DevOps Basic — Linux Realization · **Domain**: 3 Domain 3 - Linux Systems Realization and Diagnostics · **Roadmap gốc**: [linux README](../../README.md#module-6-virtual-filesystem-vfs--storage-internals)

---

## Module này dạy gì? (What & Why)

Module 3_6 giải thích cách nhân Linux trừu tượng hóa mọi thao tác lưu trữ qua lớp **Virtual Filesystem (VFS)** (`super_block`, `inode`, `dentry`, `file`), cấu trúc trên đĩa của `ext4` (block group, superblock, extent tree, journal JBD2) và sự khác nhau giữa hard link với symbolic link. Từ đó, người học nắm rõ cơ chế **File Descriptor** (`0`/`1`/`2`), kiến trúc bảng file 3 tầng trong kernel cùng giới hạn `RLIMIT_NOFILE`, `fs.nr_open` và `fs.file-max` để xử lý lỗi `EMFILE`/`ENFILE` hoặc file đã xóa nhưng chưa giải phóng dung lượng. Tiếp theo, module đi qua quy trình quản lý block device (`lsblk`, `blkid`), phân vùng MBR/GPT, định dạng `mkfs`, gắn bền vững trong `/etc/fstab` (`UUID=`, `nofail`, `_netdev`) cũng như các kiểu gắn đặc biệt (`tmpfs`, bind mount, mount propagation, loop device, `autofs`/`systemd.automount`). Cuối cùng, bạn kiểm soát hạn mức dung lượng và số lượng tệp bằng **Disk Quotas** trên ext4/XFS (bao gồm project quota cho thư mục dùng chung) và hiểu luồng nhận diện phần cứng từ `sysfs` (`kobject`), `devtmpfs` đến `systemd-udevd` để tạo tên đĩa và giao diện mạng bền vững.

---

## Lộ trình bài học (Lesson Path)

| Bài học | Mục tiêu trọng tâm | Checklist ID |
| :--- | :--- | :--- |
| [3_6_1 Virtual Filesystem, Inodes & Ext4 Layout](<./3_6_1 Virtual Filesystem Inodes and Ext4 Layout.md>) | Lớp trừu tượng VFS (`dcache`/`icache`), bố cục trên đĩa của `ext4`, extent tree và hard link vs symbolic link | [3_6_1](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items) |
| [3_6_2 Linux File Descriptors & Limits](<./3_6_2 Linux File Descriptors and Limits.md>) | Ba luồng chuẩn, bảng file 3 tầng trong kernel, quan sát qua `/proc/[pid]/fd/` & `lsof` và giới hạn `RLIMIT_NOFILE` / `fs.file-max` | [3_6_2](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items) |
| [3_6_3 Block Devices, Mounting & /etc/fstab](<./3_6_3 Block Devices Mounting and fstab.md>) | Khám phá thiết bị khối (`lsblk`, `blkid`), phân vùng MBR/GPT, `mkfs`, `mount`/`umount`/`findmnt` và `/etc/fstab` (`UUID=`, `nofail`) | [3_6_3](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items) |
| [3_6_4 Special Mounts: tmpfs, Bind Mounts, Loop Devices & autofs](<./3_6_4 Special Mounts tmpfs Bind Mounts Loop Devices and autofs.md>) | Lưu trữ tạm `tmpfs`, bind mount và mount propagation (`shared`/`private`/`slave`), loop device và gắn NFS theo nhu cầu | [3_6_4](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items) |
| [3_6_5 Disk Quotas](<./3_6_5 Disk Quotas.md>) | Kiểm soát block & inode quota, soft/hard limit và grace period trên ext4 (`quota`) và XFS (`xfs_quota`, project quota) | [3_6_5](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items) |
| [3_6_6 Devices, sysfs & udev](<./3_6_6 Devices sysfs and udev.md>) | Luồng `kobject`/`sysfs`, `devtmpfs`, `uevent` qua Netlink, quy tắc `systemd-udevd`, `udevadm` và đặt tên bền vững | [3_6_6](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items) |

---

## Bản đồ khái niệm (Concept Map)

```mermaid
flowchart TD
    L6["3_6_6 Devices, sysfs & udev<br/>(Phát hiện phần cứng, /sys, /dev/disk/by-*)"] --> L3["3_6_3 Block Devices, Mounting & /etc/fstab<br/>(GPT/MBR, mkfs, mount, UUID=, nofail)"]
    L3 --> L1["3_6_1 VFS, Inodes & Ext4 Layout<br/>(VFS, dcache/icache, superblock, extent, links)"]
    L1 --> L2["3_6_2 File Descriptors & Limits<br/>(Bảng 3 tầng, /proc/[pid]/fd, RLIMIT_NOFILE)"]
    L1 --> L4["3_6_4 Special Mounts<br/>(tmpfs, bind & propagation, loop, autofs)"]
    L1 --> L5["3_6_5 Disk Quotas<br/>(Block/Inode limit, soft/hard, XFS project quota)"]
```

---

## Ẩn dụ xuyên suốt (Module Analogy)

Hãy hình dung toàn bộ hệ thống lưu trữ của máy chủ Linux như **một trung tâm kho vận lớn có một cổng điều phối duy nhất (`/`)**:

- **Quầy thủ thư trung tâm & Phiếu mục lục (`3_6_1`)**: Mọi nhân viên chỉ điền một mẫu yêu cầu thống nhất (VFS) bất kể kho bên dưới sắp xếp kiểu nào (`ext4`, `xfs`). Mỗi món hàng có một thẻ mục lục riêng (`inode`) ghi kích thước và tọa độ dãy kệ (`extents`), còn tên gọi chỉ là dòng ghi trong sổ mục lục (`dentry`) — một thẻ có thể có nhiều dòng tên trỏ chung (hard link) hoặc một mảnh giấy nhớ trỏ sang tên khác (symlink).
- **Vé gửi đồ 3 tầng & Hạn ngạch vé (`3_6_2`)**: Khi tiến trình mở tệp, quầy phát cho nó một con số vé riêng (`FD`, với `0`/`1`/`2` là ba kênh mặc định) trỏ vào cuống phiếu theo dõi vị trí đọc/ghi rồi mới trỏ tới thẻ mục lục trên giá. Dù bạn xóa dòng tên trên sổ (`unlink`), món hàng chỉ biến mất khi tấm vé cuối cùng trả lại quầy; đồng thời mỗi khách bị giới hạn số vé cầm tay (`RLIMIT_NOFILE`) và cả kho có tổng trần cuống phiếu (`fs.file-max`).
- **Nhập tủ mới & Lắp lên sơ đồ hành lang (`3_6_3`)**: Một ổ đĩa mới giống chiếc tủ hồ sơ vừa chở vào kho — phải chia ngăn (`MBR`/`GPT`), kẻ ô mục lục (`mkfs`) và gắn biển vị trí trên sơ đồ hành lang (`mount` và `/etc/fstab` bằng `UUID=`, kèm `nofail` để tòa nhà không kẹt cửa khi thiếu tủ phụ).
- **Khu vực đặc biệt trong kho (`3_6_4`)**: Ngoài tủ đĩa vật lý, trung tâm còn có bảng trắng xóa sạch khi tắt điện (`tmpfs`), cổng gương nối thông hai phòng (`bind mount` cùng quy tắc lan truyền `shared`/`private`/`slave`), ổ đọc đĩa nén từ tệp ảnh (`loop device`) và đèn hành lang cảm biến chỉ bật kết nối kho ngoài khi có người bước vào (`autofs` / `systemd.automount`).
- **Ngân sách & Hạn mức chứa (`3_6_5`)**: Để một phòng ban không lấp đầy toàn kho bằng hàng nặng hoặc hàng triệu hộp rỗng, ban quản lý áp hạn mức kép theo dung lượng (block) và số hộp (inode), có ngưỡng cảnh báo kèm thời gian ân hạn (soft limit + grace period) và trần khóa cứng (hard limit), đồng thời hỗ trợ ngân sách gắn thẳng vào thư mục dự án (`project quota`).
- **Bến tiếp nhận xe hàng mới (`3_6_6`)**: Khi xe phần cứng mới cập bến, nhân đặt kiện hàng tạm lên bến (`devtmpfs`) và ghi thông số lên bảng kiểm kê (`/sys`), phát chuông báo (`uevent`) để điều phối viên (`systemd-udevd`) tra sổ quy tắc nội bộ, phân quyền mở kiện và gắn biển tên cố định theo mã phần cứng thay vì thứ tự xe đến.

---

## Tự kiểm tra cuối module (Module Review)

1. Vì sao sau khi chạy `rm /var/log/app.log` dung lượng đĩa vẫn không được giải phóng ngay, và cần kiểm tra ở đâu để tìm tiến trình đang giữ file đó?
   <details><summary>Đáp án</summary>

   `rm` chỉ gọi `unlink(2)` để gỡ directory entry và giảm `i_nlink` đi 1. Theo kiến trúc 3 tầng của kernel (`3_6_1` và `3_6_2`), inode và các data block chỉ được thu hồi khi `i_nlink == 0` **và** không còn open file description (`struct file`) nào mở tới inode đó. Dùng `lsof +L1` (hoặc `ls -l /proc/[pid]/fd/` tìm nhãn `(deleted)`) để xác định tiến trình đang giữ FD mở.
   </details>

2. Khi cấu hình mount thêm một ổ dữ liệu mới trong `/etc/fstab`, vì sao nên dùng `UUID=` (hoặc `PARTUUID=`) kèm `nofail` và luôn chạy `sudo findmnt --verify` cùng `sudo mount -a` trước khi reboot?
   <details><summary>Đáp án</summary>

   Tên thiết bị như `/dev/sda` có thể thay đổi giữa các lần khởi động tùy thứ tự phát hiện phần cứng, trong khi `UUID=` định danh ổn định theo filesystem (còn `PARTUUID=` theo phân vùng GPT). Trên hệ thống `systemd`, thiếu `nofail` cho ổ dữ liệu rời khiến boot chờ timeout rồi rơi vào `emergency mode` nếu ổ vắng mặt. Chạy `findmnt --verify` kiểm tra tĩnh cú pháp và `mount -a` thử gắn ngay để bắt lỗi trước khi reboot (`3_6_3`).
   </details>

3. Tại sao lệnh `mount --bind /src /dst` rồi dùng tùy chọn chỉ đọc trong một bước có thể không khóa được đích ở mức syscall, và cách khóa chỉ đọc riêng `/dst` tương thích mọi hệ thống là gì? Ngoài ra, `tmpfs` khác gì `ramfs` khi ghi quá giới hạn?
   <details><summary>Đáp án</summary>

   Trong syscall `mount(2)`, cờ `MS_BIND` bỏ qua `MS_RDONLY` ở lần gắn đầu, nên cần hai bước: `mount --bind /src /dst` rồi `mount -o remount,ro,bind /dst` để khóa chỉ đọc riêng điểm đích. Với `tmpfs`, dữ liệu nằm trong page cache (có thể swap) và mặc định giới hạn 50% RAM vật lý nếu không đặt `size=`, khi đầy sẽ trả lỗi `ENOSPC`; còn `ramfs` bỏ qua `size=` và không swap được nên có thể làm cạn toàn bộ RAM (`3_6_4`).
   </details>

4. Tại sao thư mục dự án dùng chung giữa nhiều người lại cần **Project Quota** trên XFS thay vì chỉ dùng User Quota hay Group Quota, và trong `udev` làm sao một ổ đĩa giữ được đường dẫn ổn định dù tên `/dev/sdX` đổi?
   <details><summary>Đáp án</summary>

   Trong thư mục dùng chung, file thuộc nhiều UID khác nhau và có thể mang primary GID khác nhau nên user/group quota không khống chế được tổng dung lượng và số inode của riêng cây thư mục dự án; XFS project quota gắn một `project ID` kế thừa xuống mọi file/thư mục con trong cây thư mục đó (`3_6_5`). Để ổ đĩa có tên ổn định, `systemd-udevd` tạo các symlink bền vững dưới `/dev/disk/by-*` (như `by-uuid/`, `by-partuuid/`, `by-id/`, `by-path/`) hoặc theo rule tùy chỉnh khớp thuộc tính `/sys` và gán `SYMLINK+=` (`3_6_6`).
   </details>

---

## 📚 Nguồn chính (Key References)

### Linux Kernel Documentation
- [Overview of the Linux Virtual File System](https://docs.kernel.org/filesystems/vfs.html) — VFS, `super_block`, `inode`, `dentry`, `file`, `dcache` và `icache`.
- [Ext4 Disk Layout — Linux Kernel Documentation](https://docs.kernel.org/filesystems/ext4/index.html) — Bố cục ext4, block groups, superblock, inodes, extents và JBD2.
- [ext4 General Information — Linux Kernel Documentation](https://docs.kernel.org/admin-guide/ext4.html) — Tùy chọn mount `usrquota`, `grpquota` và tính năng `quota` trên ext4.
- [The XFS Filesystem — Linux Kernel Documentation](https://docs.kernel.org/admin-guide/xfs.html) — Tùy chọn mount quota (`uquota`, `gquota`, `pquota`/`prjquota`, `*noenforce`) trên XFS.
- [The `/proc` Filesystem — Linux Kernel Documentation](https://docs.kernel.org/filesystems/proc.html) — `file-nr`, `file-max` và thông số quản trị hệ thống file.
- [Tmpfs — Linux Kernel Documentation](https://docs.kernel.org/filesystems/tmpfs.html) — Đặc tả `tmpfs` (page cache, swap, mặc định 50% RAM) và so sánh với `ramfs`.
- [Shared Subtrees — Linux Kernel Documentation](https://docs.kernel.org/filesystems/sharedsubtree.html) — Peer groups và mount propagation (`shared`, `private`, `slave`, `unbindable`).
- [autofs — Linux Kernel Documentation](https://docs.kernel.org/filesystems/autofs.html) — Cơ chế kernel trigger của `autofs`.
- [The sysfs filesystem — Linux Kernel Documentation](https://docs.kernel.org/filesystems/sysfs.html) — `kobject`, cấu trúc `/sys` và thuộc tính thiết bị.

### Linux Manual Pages (man7.org)
- [inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html), [link(2)](https://man7.org/linux/man-pages/man2/link.2.html) & [symlink(2)](https://man7.org/linux/man-pages/man2/symlink.2.html) — Siêu dữ liệu inode, hard link (`EXDEV`) và symbolic link.
- [mke2fs(8)](https://man7.org/linux/man-pages/man8/mke2fs.8.html), [tune2fs(8)](https://man7.org/linux/man-pages/man8/tune2fs.8.html) & [dumpe2fs(8)](https://man7.org/linux/man-pages/man8/dumpe2fs.8.html) — Tạo và đọc thông tin superblock ext4.
- [open(2)](https://man7.org/linux/man-pages/man2/open.2.html), [dup(2)](https://man7.org/linux/man-pages/man2/dup.2.html), [getrlimit(2)](https://man7.org/linux/man-pages/man2/getrlimit.2.html) & [proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — File descriptor, `RLIMIT_NOFILE`, `EMFILE`/`ENFILE` và `/proc/[pid]/fd/`.
- [lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html), [blkid(8)](https://man7.org/linux/man-pages/man8/blkid.8.html), [fdisk(8)](https://man7.org/linux/man-pages/man8/fdisk.8.html), [mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html), [umount(8)](https://man7.org/linux/man-pages/man8/umount.8.html), [findmnt(8)](https://man7.org/linux/man-pages/man8/findmnt.8.html), [fstab(5)](https://man7.org/linux/man-pages/man5/fstab.5.html) & [losetup(8)](https://man7.org/linux/man-pages/man8/losetup.8.html) — Block device, phân vùng, mount, `/etc/fstab` và loop device.
- [quotactl(2)](https://man7.org/linux/man-pages/man2/quotactl.2.html) & [netlink(7)](https://man7.org/linux/man-pages/man7/netlink.7.html) — System call disk quota (`EDQUOT`) và socket `NETLINK_KOBJECT_UEVENT`.

### systemd, POSIX & GNU References
- [systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html), [systemd-fstab-generator(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-fstab-generator.html), [systemd.mount(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html) & [systemd.automount(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.automount.html) — `LimitNOFILE=`, sinh `.mount` từ `fstab` và `x-systemd.automount`.
- [udev(7)](https://www.freedesktop.org/software/systemd/man/latest/udev.html), [udevadm(8)](https://www.freedesktop.org/software/systemd/man/latest/udevadm.html), [systemd-udevd.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-udevd.service.html) & [systemd.net-naming-scheme(7)](https://www.freedesktop.org/software/systemd/man/latest/systemd.net-naming-scheme.html) — Quy tắc udev, kiểm tra `udevadm` và tên card mạng dự đoán được.
- [POSIX `link` Specification](https://pubs.opengroup.org/onlinepubs/9699919799/functions/link.html) & [Standard I/O Streams](https://pubs.opengroup.org/onlinepubs/9699919799/functions/stdin.html) — Chuẩn POSIX về hard link và `stdin`/`stdout`/`stderr`.
- [GNU Parted User's Manual](https://www.gnu.org/software/parted/manual/parted.html) — Tài liệu chính thức về `parted` và `partprobe`.
