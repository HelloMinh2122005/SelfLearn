# 3_6_5 Disk Quotas

> **Khóa học**: Cloud DevOps Basic — Linux Realization  
> **Phân nhóm**: 3 Domain 3 - Linux Systems Realization and Diagnostics › 3_6 Virtual Filesystem and Storage Internals  
> **Chủ đề**: Giới hạn dung lượng (block/space) và số lượng file (inode) bằng Disk Quotas trên ext4 và XFS (user, group, project quotas)  
> **Trạng thái**: Đã viết (WRITE-CDB-3_6_5, 05-12-2026)  
> **Checklist đối chiếu**: [3_6_5](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

Trên một máy chủ Linux dùng chung cho nhiều người dùng hoặc nhiều dịch vụ, chỉ cần một tiến trình lỗi ghi log liên tục hoặc tạo hàng triệu file tạm là toàn bộ phân vùng có thể cạn kiệt, làm cả hệ thống ngừng hoạt động. Trước đây, quản trị viên phải chia nhỏ nhiều phân vùng riêng biệt để cô lập dung lượng, rất cứng nhắc và khó mở rộng. **Disk Quotas** giải quyết bài toán này ngay ở tầng filesystem và VFS (kiến trúc VFS, inode và block xem tại bài **3_6_1** *Virtual Filesystem, Inodes & Ext4 Layout*): nhân Linux tự động đếm và giới hạn mức tiêu thụ cho từng user, group hoặc thư mục dự án trên cùng một phân vùng.

### 1.1 Hai chiều đo độc lập: Block (Dung lượng) và Inode (Số lượng file)

Một filesystem có hai tài nguyên hữu hạn: không gian dữ liệu (block) và bảng inode. Disk quotas trên Linux kiểm soát độc lập cả hai chiều: **block limits** (giới hạn dung lượng đĩa) và **inode limits** (giới hạn tổng số file và thư mục, bất kể file rỗng `0 byte` hay có dữ liệu) <!-- ev: C5.1 -->.

### 1.2 Soft Limit, Hard Limit, Grace Period và lỗi `EDQUOT`

Mỗi chiều (block hoặc inode) gồm hai ngưỡng giới hạn và một bộ đếm thời gian ân hạn:

- **Soft limit (ngưỡng mềm)**: mức cảnh báo; người dùng vẫn được ghi tiếp khi vượt ngưỡng này nhưng đồng hồ đếm ngược (**grace period**) lập tức kích hoạt <!-- ev: C5.2 -->.
- **Hard limit (ngưỡng cứng)**: trần tuyệt đối mà người dùng thông thường không thể vượt qua <!-- ev: C5.2 -->.
- **Grace period (thời gian ân hạn)**: khoảng thời gian cho phép mức sử dụng nằm giữa soft limit và hard limit (mặc định phổ biến là 7 ngày, có thể cấu hình lại theo từng filesystem) <!-- ev: C5.3 -->. Nếu hết hạn mà mức sử dụng chưa giảm xuống dưới soft limit, nhân Linux chuyển sang khóa cứng và từ chối mọi cấp phát mới <!-- ev: C5.3 -->.
- **Lỗi `EDQUOT`**: khi tiến trình cố ghi block hoặc tạo inode vượt hard limit (hoặc vượt soft limit đã hết grace period), syscall như `write(2)` hay `open(2)` (`O_CREAT`) trả về lỗi `EDQUOT` (*Disk quota exceeded*) <!-- ev: C5.4 -->.

### 1.3 Ba phạm vi áp dụng: User, Group và Project Quotas

Linux hỗ trợ ba phạm vi tính toán hạn mức <!-- ev: C5.5 -->:

1. **User quota (`uid`)**: cộng dồn block và inode thuộc sở hữu của một UID trên filesystem <!-- ev: C5.5 -->.
2. **Group quota (`gid`)**: cộng dồn block và inode thuộc group owner là một GID <!-- ev: C5.5 -->.
3. **Project quota (directory-tree quota)**: gắn một *project ID* số học vào cây thư mục để giới hạn tổng dung lượng/inode bên trong thư mục đó, độc lập với UID/GID sở hữu file <!-- ev: C5.5 -->.

### 1.4 Quy trình Disk Quota truyền thống trên Ext4

Trên ext4, cách cấu hình quota truyền thống yêu cầu mount filesystem với tùy chọn `usrquota` và `grpquota` — thường khai báo trong `/etc/fstab` (quy trình mount xem bài **3_6_3** *Block Devices, Mounting & /etc/fstab*) <!-- ev: C5.6 -->. Sau khi mount, bộ công cụ `quota` hoạt động theo 4 bước:

1. **Khởi tạo (`quotacheck`)**: quét toàn bộ filesystem để tạo và đồng bộ các tệp `aquota.user` và `aquota.group` tại gốc mount point <!-- ev: C5.7 -->.
2. **Bật cưỡng chế (`quotaon`)**: kích hoạt kiểm soát quota trong kernel cho mount point (`quotaoff` để tắt) <!-- ev: C5.8 -->.
3. **Thiết lập hạn mức (`edquota` / `setquota`)**: `edquota` mở trình soạn thảo tương tác (hoặc `edquota -t` để sửa grace period), còn `setquota` gán giới hạn không tương tác qua dòng lệnh (đơn vị block 1 KiB mặc định) nên phù hợp cho automation <!-- ev: C5.8 -->.
4. **Báo cáo (`repquota`)**: thống kê mức dùng hiện tại, soft/hard limit và thời gian grace còn lại trên filesystem (lệnh `quota` để từng user tự xem) <!-- ev: C5.9 -->.

*Nâng cao (có thể bỏ qua ở lần đọc đầu)*: Với `e2fsprogs` và nhân Linux hiện đại, ext4 hỗ trợ feature `-O quota` (lưu bảng quota vào hidden internal inodes thay cho `aquota.*`), giúp bỏ qua bước `quotacheck` thủ công <!-- ev: C5.17 -->.

### 1.5 Kiến trúc Quota trên XFS và Shared Project Storage

XFS tích hợp bộ đếm quota thẳng vào **internal metadata inodes** của filesystem và kích hoạt kế toán/cưỡng chế tại thời điểm mount qua các tùy chọn `uquota` (user), `gquota` (group), `pquota`/`prjquota` (project) — hoặc `uqnoenforce`, `gqnoenforce`, `pqnoenforce` để chỉ đếm mà chưa chặn ghi <!-- ev: C5.10 -->.

- **Root filesystem (`/`)**: vì `/` được kernel/initramfs mount sớm trước khi đọc `/etc/fstab`, bật XFS quota trên `/` phải truyền tham số boot `rootflags=` (ví dụ `rootflags=uquota,pquota`) <!-- ev: C5.11 -->.
- **Công cụ `xfs_quota`**: XFS không dùng `quotacheck`, `quotaon`, `edquota` hay `repquota` mà dùng `xfs_quota` với `-x` (expert mode) và `-c` (subcommand như `limit`, `report`) <!-- ev: C5.12 -->.
- **Project quotas trên XFS**: cấu hình qua `/etc/projects` (`project_id:/duong/dan`) và `/etc/projid` (`ten_du_an:project_id`), rồi chạy `xfs_quota -x -c 'project -s <ten_du_an>' <mountpoint>` để gắn project ID và bật cờ kế thừa (*project inherit*) lên cây thư mục <!-- ev: C5.13 -->.

**Tại sao Shared Project Storage cần Project Quotas?**  
Trong thư mục dùng chung của nhóm (như thư mục dự án có quyền `setgid` và POSIX ACL ở bài **3_2_3** và **3_2_5**), các file do nhiều thành viên tạo mang UID khác nhau và có thể mang primary GID khác nhau <!-- ev: C5.14 -->. User quota chỉ giới hạn từng cá nhân chứ không khống chế được tổng dung lượng cả thư mục, còn group quota cũng thất bại nếu file mang GID khác hoặc cùng một group dùng chung cho nhiều thư mục <!-- ev: C5.14 -->. Project quota giải quyết triệt để vì mọi file/thư mục con mới tạo đều kế thừa cùng một `project ID`, giới hạn tổng block và inode của cả cây thư mục bất kể UID/GID sở hữu <!-- ev: C5.15 -->.

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Hãy hình dung hệ thống quota như **ngân sách lưu trữ đám mây** của một công ty:

- **Block limit vs Inode limit**: Kho lưu trữ giới hạn cả **tổng dung lượng (GB)** lẫn **tổng số thùng hàng (số file)**. Dù thùng rỗng không tốn cân nặng, đặt 10 triệu thùng rỗng vẫn làm tắc nghẽn quản lý kho.
- **Soft limit, Grace period và Hard limit**: **Soft limit** là ngưỡng cảnh báo thấu chi — vượt qua sẽ kích hoạt **7 ngày ân hạn** để dọn dẹp. **Hard limit** là trần khóa thẻ tuyệt đối — chạm trần hoặc để quá hạn ân hạn đều bị khóa ghi ngay lập tức.
- **User quota vs Project quota**: User quota giống **ví cá nhân của từng nhân viên**, còn Project quota giống **ngân sách chung của cả phòng ban**, gắn trực tiếp vào thư mục dự án bất kể nhân viên nào mua sắm vào đó.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

### 3.1 Luồng kiểm tra hạn mức trong Kernel

<!-- ev: C5.2 C5.3 C5.4 -->
```mermaid
flowchart TD
    A["Tiến trình gọi write() / open(O_CREAT)"] --> B{"Vượt Hard Limit?"}
    B -- "Có" --> E["Trả về lỗi EDQUOT (Disk quota exceeded)"]
    B -- "Không" --> C{"Vượt Soft Limit?"}
    C -- "Không" --> D["Cho phép cấp phát & cập nhật bộ đếm"]
    C -- "Có" --> F{"Grace Timer đang chạy?"}
    F -- "Chưa" --> G["Khởi động Grace Timer (vd: 7 ngày) & cho ghi tạm"]
    F -- "Đang chạy" --> H{"Grace Timer đã hết hạn?"}
    H -- "Chưa" --> D
    H -- "Rồi" --> E
```

### 3.2 Ext4 cổ điển vs XFS Native Quotas

<!-- ev: C5.7 C5.8 C5.10 C5.16 -->
```mermaid
flowchart LR
    subgraph EXT4["Ext4 (Mô hình cổ điển)"]
        E1["mount -o usrquota,grpquota"] --> E2["quotacheck -cugm<br/>(Tạo aquota.user/group)"]
        E2 --> E3["quotaon -ugv<br/>(Bật cưỡng chế kernel)"]
        E3 --> E4["setquota / edquota / repquota"]
    end

    subgraph XFS["XFS (Native Quotas)"]
        X1["mount -o uquota,gquota,pquota<br/>(hoặc rootflags= trên /)"] --> X2["Internal Metadata Inodes<br/>(Không quotacheck / quotaon)"]
        X2 --> X3["xfs_quota -x -c 'limit / report / project'"]
    end
```

---

## 4. Thực Hành (Hands-on)

> **Bối cảnh Distro & Phiên bản**:
> - Nhánh **Debian 12 / Ubuntu 24.04 LTS** dùng `ext4` làm mặc định và cài công cụ qua `sudo apt update && sudo apt install -y quota xfsprogs`.
> - Nhánh **RHEL 9 / Rocky Linux 9** dùng `xfs` làm mặc định và cài công cụ qua `sudo dnf install -y xfsprogs quota`.
>
> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only) — Chưa chạy thử (not executed by the squad); output minh họa mang tính tham khảo (illustrative).

### 4.1 Thiết lập và kiểm tra Quota trên Ext4 (mô hình `quota` tools)

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)

Giả sử thiết bị gắn tại `/mnt/data` đã định dạng `ext4` với tùy chọn `usrquota,grpquota` <!-- ev: C5.6 -->:

<!-- ev: C5.6 C5.7 C5.8 C5.9 -->
```bash
# 1. Mount lại để áp dụng tùy chọn quota từ /etc/fstab
sudo mount -o remount,usrquota,grpquota /mnt/data

# 2. Tạo tệp aquota.user, aquota.group (bỏ qua nếu dùng feature -O quota)
sudo quotacheck -cugm /mnt/data

# 3. Bật cưỡng chế user và group quota
sudo quotaon -ugv /mnt/data

# 4. Gán quota cho alice: block 1 GiB soft / ~1.2 GiB hard (đơn vị 1 KiB); inode 1000 / 1200
sudo setquota -u alice 1048576 1258291 1000 1200 /mnt/data

# 5. Xem báo cáo sử dụng quota
sudo repquota -ug /mnt/data
```

**Output minh họa (`repquota -ug /mnt/data`)** <!-- ev: C5.2 C5.3 C5.9 -->:

```text
*** Report for user quotas on device /dev/sdb1
Block grace time: 7days; Inode grace time: 7days
                        Block limits                File limits
User            used    soft    hard  grace    used  soft  hard  grace
----------------------------------------------------------------------
root      --   20480       0       0              4     0     0
alice     +- 1100000 1048576 1258291  6days     150  1000  1200
```

Ký tự `+` ở cột đầu báo block của `alice` đã vượt `soft` nên grace timer còn `6days`, còn `-` báo inode vẫn dưới `soft` <!-- ev: C5.2 C5.3 C5.9 -->.

### 4.2 Thiết lập User & Project Quotas trên XFS (`xfs_quota`)

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)

<!-- ev: C5.10 C5.12 C5.13 -->
```bash
# 1. Mount XFS với user & project quota (nếu là /, truyền rootflags=uquota,pquota vào kernel cmdline)
sudo mount -o uquota,pquota /dev/sdc1 /mnt/data

# 2. Khai báo thư mục dự án trong /etc/projects và /etc/projid
sudo mkdir -p /mnt/data/projects/app-team
echo "101:/mnt/data/projects/app-team" | sudo tee -a /etc/projects
echo "app-team:101" | sudo tee -a /etc/projid

# 3. Gắn project ID (101) và cờ kế thừa lên cây thư mục
sudo xfs_quota -x -c 'project -s app-team' /mnt/data

# 4. Đặt giới hạn cho project app-team và user alice
sudo xfs_quota -x -c 'limit -p bsoft=5g bhard=6g isoft=5000 ihard=6000 app-team' /mnt/data
sudo xfs_quota -x -c 'limit bsoft=1g bhard=1200m alice' /mnt/data

# 5. Xem báo cáo project quota
sudo xfs_quota -x -c 'report -p -h' /mnt/data
```

**Output minh họa (`xfs_quota -x -c 'report -p -h' /mnt/data`)** <!-- ev: C5.12 C5.13 -->:

```text
Project quota on /mnt/data (/dev/sdc1)
                        Blocks
Project ID   Used   Soft   Hard Warn/Grace
---------- ---------------------------------
#0             4K      0      0  00 [------]
app-team     5.2G     5G     6G  00 [6 days]
```

### 4.3 Kiểm chứng hành vi chặn ghi `EDQUOT` khi chạm Hard Limit

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)

Khi chạy dưới quyền `alice` và ghi vượt `1200m` hard limit trên `/mnt/data`, kernel chặn ghi với lỗi `EDQUOT` <!-- ev: C5.4 -->:

<!-- ev: C5.4 -->
```bash
sudo -u alice dd if=/dev/zero of=/mnt/data/testfile.bin bs=1M count=1300
```

**Output minh họa** <!-- ev: C5.4 -->:

```text
dd: error writing '/mnt/data/testfile.bin': Disk quota exceeded
1201+0 records in
1200+0 records out
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

### 5.1 Cạm bẫy 1: Nhầm lẫn `quotaon` / `quotacheck` trên XFS

- Trên **XFS**, cấu trúc quota nằm trong **internal metadata inodes** do driver XFS tự quản lý; theo dõi quota được kích hoạt lúc **mount** qua `uquota`, `gquota`, `pquota`/`prjquota` (hoặc `*noenforce`) và quản lý bằng `xfs_quota`, **không dùng** `quotacheck` hay `quotaon` <!-- ev: C5.16 -->.
- Trên **ext4**, mô hình kinh điển cần `quotacheck` và `quotaon` cho tệp `aquota.user`/`aquota.group`; còn với `e2fsprogs` và nhân Linux hiện đại dùng feature `-O quota` (lưu trong hidden internal inodes), hệ thống không cần `quotacheck` thủ công <!-- ev: C5.17 -->.

### 5.2 Cạm bẫy 2: Quên `rootflags=` khi bật XFS quota trên `/`

Thêm `uquota,pquota` vào `/etc/fstab` rồi chạy `mount -o remount /` không kích hoạt được XFS quota trên root filesystem vì tùy chọn phải có mặt ngay lúc mount ban đầu; phải thêm `rootflags=uquota,pquota` vào tham số khởi động kernel (GRUB) và reboot <!-- ev: C5.11 -->.

### 5.3 Cạm bẫy 3: Chỉ đặt Block Limit mà bỏ quên Inode Limit

Nếu bỏ trống `isoft`/`ihard`, tiến trình lỗi tạo hàng triệu file `0 byte` vẫn làm cạn bảng inode dù bộ đếm dung lượng còn trống, khiến dịch vụ khác không thể tạo file mới <!-- ev: C5.18 -->.

### 5.4 Cạm bẫy 4: Dùng User/Group Quota cho thư mục dự án chung

Khi nhiều UID/GID cùng ghi vào một thư mục nhóm, user/group quota không khống chế được tổng dung lượng cả thư mục; hãy dùng **project quota** để áp trần lên toàn bộ cây thư mục <!-- ev: C5.14 C5.15 -->.

### 5.5 Thực tiễn sản xuất (Best Practices)

- Tách riêng `/var/log`, `/tmp`, `/home` trước khi áp quota; dùng `setquota` hoặc `xfs_quota -x -c 'limit ...'` trong automation thay cho `edquota` tương tác <!-- ev: C5.8 C5.12 -->.
- Theo dõi định kỳ `repquota` / `xfs_quota -x -c 'report'` để phát hiện vượt soft limit trước khi hết grace period <!-- ev: C5.3 C5.9 C5.12 -->.

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1**: Một ứng dụng báo lỗi `Disk quota exceeded` khi cố tạo file cấu hình mới dù lệnh `df -h` cho thấy phân vùng ext4 vẫn còn trống 45% dung lượng và user chưa vượt `bhard`. Hãy nêu hai nguyên nhân phổ biến nhất liên quan đến cấu hình disk quota gây ra tình huống này.

<details>
<summary>Đáp án</summary>

1. User đã vượt **soft limit của block (`bsoft`)** và **grace period** đã hết hạn (ví dụ quá 7 ngày chưa dọn dẹp), khiến nhân Linux khóa quyền cấp phát mới dù chưa chạm `bhard`.
2. User đã chạm **hard limit của inode (`ihard`)** hoặc vượt `isoft` quá grace period (tạo quá nhiều file nhỏ hoặc file rỗng), nên không thể cấp phát thêm inode mới dù dung lượng đĩa vẫn còn nhiều.

</details>

**Câu 2 (English Interview Question)**: *Your team shares `/srv/projects/ml-data` on an XFS filesystem where multiple developers (different UIDs and primary GIDs) write datasets. A colleague tries to enable quotas by running `quotacheck` and `quotaon`, which fails, and suggests using user quotas instead. How do you explain why `quotaon` fails on XFS and what quota mechanism you would configure instead?*

<details>
<summary>Đáp án</summary>

- **Why `quotacheck`/`quotaon` fail on XFS**: XFS tracks quotas internally inside dedicated metadata inodes rather than external `aquota.*` files. You must enable quota tracking at mount time using XFS mount options (`uquota`, `gquota`, `pquota`/`prjquota` — or `rootflags=` for `/`) and manage limits via `xfs_quota`, not `quotacheck`/`quotaon`.
- **Which mechanism to use**: Configure **XFS Project Quotas** (`pquota`). Define the directory mapping in `/etc/projects` and `/etc/projid`, initialize the directory tree with `xfs_quota -x -c 'project -s <name>' <mountpoint>` so all new files inherit the project ID regardless of UID/GID, and enforce aggregate block/inode limits using `xfs_quota -x -c 'limit -p ...'`.

</details>

**Câu 3**: Quản trị viên thêm `uquota,pquota` vào dòng `/` trong `/etc/fstab` trên một máy chủ RHEL 9 dùng XFS, sau đó chạy `sudo mount -o remount /`, nhưng `xfs_quota -x -c 'state' /` vẫn báo quota chưa được bật. Vì sao và cách xử lý đúng là gì?

<details>
<summary>Đáp án</summary>

Root filesystem (`/`) được kernel và initramfs mount từ sớm trước khi quá trình boot đọc `/etc/fstab`, và XFS yêu cầu tùy chọn quota phải được truyền ngay ở lần mount đầu tiên của hệ thống tệp gốc. Quản trị viên cần thêm `rootflags=uquota,pquota` vào tham số khởi động kernel trong cấu hình bootloader (GRUB) rồi khởi động lại máy chủ.

</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [The XFS Filesystem — Linux Kernel Documentation](https://docs.kernel.org/admin-guide/xfs.html) - Tài liệu chính thức của nhân Linux mô tả mount options (`uquota`, `gquota`, `pquota`/`prjquota`, `*noenforce`) và quản trị XFS.
- [ext4 General Information — Linux Kernel Documentation](https://docs.kernel.org/admin-guide/ext4.html) - Tài liệu chính thức của nhân Linux về các tùy chọn mount (`usrquota`, `grpquota`) và tính năng `quota` trên ext4.
- [quotactl(2) — Linux manual page (man7.org)](https://man7.org/linux/man-pages/man2/quotactl.2.html) - Đặc tả system call thao tác disk quota trong nhân Linux, soft/hard limits, grace time và mã lỗi `EDQUOT`.
- [mount(8) — Linux manual page (man7.org)](https://man7.org/linux/man-pages/man8/mount.8.html) - Tài liệu chính thức về cách truyền các tùy chọn mount của filesystem.
