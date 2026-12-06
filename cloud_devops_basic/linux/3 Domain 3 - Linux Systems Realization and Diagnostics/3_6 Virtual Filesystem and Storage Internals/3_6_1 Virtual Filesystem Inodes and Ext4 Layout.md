# 3_6_1 Virtual Filesystem, Inodes & Ext4 Layout

> **Khóa học**: Cloud DevOps Basic — Linux Realization
> **Phân nhóm**: 3 Domain 3 - Linux Systems Realization and Diagnostics › 3_6 Virtual Filesystem and Storage Internals
> **Chủ đề**: Lớp trừu tượng VFS, dentry/inode cache, bố cục trên đĩa của ext4, cấp phát khối dữ liệu vs extent tree, inode, hard link và symbolic link
> **Trạng thái**: Đã viết (WRITE-CDB-3_6_1, 05-12-2026)
> **Checklist đối chiếu**: [3_6_1](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

Trên máy chủ Linux, ứng dụng chỉ cần dùng một giao diện thống nhất để đọc ghi tập tin dù bên dưới là ổ đĩa cục bộ hay hệ thống tệp ảo. Nhân Linux tách giao diện gọi file chung khỏi cách dữ liệu thực sự nằm trên đĩa thông qua hai trụ cột: tầng **Virtual Filesystem (VFS)** trong RAM và **inode cùng bố cục ext4** trên đĩa.

### 1.1 Virtual Filesystem (VFS) & Các Đối Tượng Cốt Lõi

**Virtual Filesystem (VFS)** là lớp trừu tượng trong nhân Linux đứng giữa user space và các driver filesystem cụ thể (`ext4`, `xfs`, `btrfs`, `procfs`, `tmpfs`, `nfs`), cho phép mọi lời gọi POSIX (`open`, `read`, `write`, `stat`) đi qua một API chung trước khi điều phối xuống hàm xử lý riêng của từng filesystem. <!-- ev: C1.1 -->

Khi tiến trình thao tác với tập tin, VFS quản lý bốn đối tượng cốt lõi trong bộ nhớ nhân: <!-- ev: C1.2 -->

<!-- ev: C1.2 -->
| Đối tượng VFS | Vai trò trong nhân Linux | Ví dụ thực tế |
| :--- | :--- | :--- |
| **`super_block`** | Siêu dữ liệu toàn cục của một filesystem đang mount (block size, trạng thái, `s_op`). | Phân vùng `ext4` đang gắn vào `/data`. |
| **`inode`** | Đại diện cho một file/thư mục (quyền, UID/GID, kích thước, vị trí dữ liệu) qua `i_op`. | Siêu dữ liệu của `app.log`, **không** chứa tên. |
| **`dentry`** | Ánh xạ một thành phần tên tới `inode` và giữ cấu trúc cây thư mục trong RAM. | Khớp tên `"app.log"` với số inode `131074`. |
| **`file`** | Phiên mở file của tiến trình (chế độ mở, con trỏ vị trí đọc/ghi `f_pos`). | Trạng thái mỗi lần `open()` (xem bài `3_6_2`). |

Để tránh đọc lại block thư mục từ đĩa mỗi lần phân giải đường dẫn, nhân duy trì hai bộ nhớ đệm trong RAM: **dentry cache (`dcache`)** lưu ánh xạ tên-sang-inode vừa tra cứu (gồm cả *negative dentry* cho đường dẫn không tồn tại để trả lỗi nhanh), và **inode cache (`icache`)** giữ các `inode` đang dùng gần đây. <!-- ev: C1.3 -->

### 1.2 Bố Cục Trên Đĩa Của Ext4 & Luồng Phân Giải Đường Dẫn

`ext4` chia phân vùng thành các **Block Group** nối tiếp nhau, chừa trống 1024 byte đầu tiên (vùng boot/padding) trước khi đặt **Primary Superblock** tại byte offset `1024`. <!-- ev: C1.4 -->

- **Superblock & Backup Superblocks**: Primary Superblock lưu thông số toàn cục (magic number `0xEF53`, block size, tổng/trống blocks, tổng/trống inodes, inode size, trạng thái sạch/lỗi) và được sao lưu thành **backup superblocks** tại một số Block Group chọn lọc để khôi phục qua `e2fsck -b`. <!-- ev: C1.5 -->
- **Bên trong mỗi Block Group**: Gồm **Group Descriptors**, **Data Block Bitmap** (đánh dấu block dữ liệu trống/đã dùng), **Inode Bitmap** (đánh dấu inode đã cấp phát), **Inode Table** (mảng các inode kích thước cố định) và **Data Blocks** (chứa dữ liệu file và entry thư mục). <!-- ev: C1.6 -->
- **JBD2 Journal**: `ext4` dùng tầng **JBD2** ghi trước giao dịch thay đổi siêu dữ liệu (và dữ liệu tùy chế độ mount `ordered`/`journal`/`writeback`) vào **journal** trước khi ghi xuống vị trí chính thức, giúp phục hồi nhanh sau sự cố mất điện mà không phải quét toàn bộ đĩa. <!-- ev: C1.7 -->

Khi mở `/var/log/app.log`, nhân đi từ inode gốc `/` (hoặc thư mục hiện tại), tra từng thành phần `var`, `log`, `app.log` trong `dcache` hoặc đọc Data Blocks thư mục cha (chứa `<tên, số inode>`) để lấy số inode, nạp inode từ `icache` hoặc Inode Table của Block Group tương ứng, rồi đọc Data Blocks theo bản đồ block của inode. <!-- ev: C1.8 -->

### 1.3 Từ Cấp Phát Cổ Điển (OS 1.8) Đến Ext4 Extent Tree

- **Contiguous & Linked Allocation**: Cấp phát liên tiếp đặt các block cạnh nhau (đọc tuần tự nhanh nhưng gây phân mảnh ngoại vi và khó mở rộng); cấp phát liên kết nối block bằng con trỏ (hết phân mảnh ngoại vi nhưng truy cập ngẫu nhiên tốn $O(N)$ bước dò). <!-- ev: C1.9 -->
- **Indexed Allocation (`ext2`/`ext3`)**: Inode dùng mô hình Unix gồm 12 con trỏ trực tiếp (*direct*) cộng với con trỏ gián tiếp đơn, kép và ba (*single/double/triple indirect*); truy cập ngẫu nhiên nhanh nhưng file lớn sinh ra nhiều block chỉ mục trung gian và tăng số lượt đọc đĩa. <!-- ev: C1.10 -->
- **Ext4 Extent Tree**: `ext4` thay mảng 15 con trỏ cổ điển bằng **extent** (`ext4_extent`) — mỗi extent ánh xạ cả một dải block liên tiếp (block logic đầu, độ dài, block vật lý đầu); tối đa 4 extent nằm trực tiếp trong inode, còn file phân mảnh nhiều hoặc cực lớn sẽ tự mở rộng thành cây **extent tree** (`ext4_extent_idx`), giúp giảm mạnh siêu dữ liệu và số lượt đọc đĩa. <!-- ev: C1.11 -->

### 1.4 Inode Lưu Gì — Và Hard Link vs Symbolic Link

**Inode** lưu toàn bộ thuộc tính file — loại file, quyền (`rwx`), UID, GID, kích thước, mốc thời gian (`atime`, `mtime`, `ctime`, và `crtime` trên `ext4`), bộ đếm hard link (`nlink`), số block và extent/con trỏ dữ liệu — nhưng **KHÔNG lưu tên file và KHÔNG lưu nội dung dữ liệu**. <!-- ev: C1.12 --> Tên file nằm trong **directory entry** (ánh xạ `tên -> số inode` trong Data Block của thư mục cha). <!-- ev: C1.12 -->

- **Hard Link (`ln <đích> <tên_mới>`)**: Thêm một directory entry trỏ tới **cùng số inode** và tăng `nlink` lên `1`; xóa một tên (`rm`) chỉ gỡ entry và giảm `nlink`, dữ liệu chỉ được thu hồi khi `nlink` về `0` và không còn tiến trình nào mở file đó. <!-- ev: C1.13 --> Hard link không vượt qua ranh giới filesystem (vì số inode chỉ duy nhất trong từng filesystem) và bị cấm tạo với thư mục để tránh vòng lặp. <!-- ev: C1.14 -->
- **Symbolic Link (`ln -s <đích> <tên_mới>`)**: Là một file riêng có **inode riêng** (kiểu `l`), nội dung chứa chuỗi đường dẫn trỏ tới đích; có thể xuyên filesystem và trỏ tới thư mục, nhưng trở thành **dangling link** nếu đích bị xóa hoặc dời chỗ. <!-- ev: C1.15 -->

> **Phạm vi liên quan**: File descriptor và `ulimit -n` xem bài `3_6_2`; phân vùng đĩa, `mkfs`, `mount` và `/etc/fstab` xem `3_6_3`; chọn filesystem (`ext4`/`XFS`/`Btrfs`), LVM, RAID xem `10_1`–`10_2`; Linux I/O scheduler xem `10_1_1`.

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Hãy hình dung một **thư viện lớn** có hai tầng kho: tầng 1 xếp theo mã Dewey (`ext4`), tầng 2 xếp theo mã Thư viện Quốc hội (`XFS`).

- **VFS là Quầy Thủ Thư Trung Tâm**: Người đọc chỉ điền **một mẫu phiếu mượn duy nhất** (`open`, `read`, `write`). Thủ thư (VFS) tự gọi đúng nhân viên tầng kho (`ext4` hay `xfs`), đồng thời liếc nhanh **sổ nhớ tại quầy** (`dcache`/`icache`) nếu sách vừa được hỏi gần đây.
- **Inode là Phiếu Mục Lục**: Mỗi cuốn sách có một thẻ mã số riêng (số inode) ghi độ dày (`size`), chủ sở hữu, quyền mượn, ngày sửa và **tọa độ dãy kệ** (`extents`), nhưng **không ghi tên gọi của sách** và không chứa nội dung trang sách.
- **Hard Link vs Symlink**: **Hard link** là việc ghi tên sách ở hai mục lục khác nhau nhưng cùng trỏ về một mã thẻ `131074` (xóa một dòng thì sách vẫn còn vì dòng kia vẫn trỏ tới); chỉ áp dụng trong cùng một thư viện. **Symbolic link** là một **mảnh giấy nhớ riêng** (thẻ riêng) ghi *"sang phòng B đọc `notes.txt`"* — trỏ được sang thư viện khác, nhưng nếu sách gốc mất thì giấy nhớ trỏ vào chỗ trống (*dangling link*).

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

### 3.1 Luồng Điều Phối VFS & Tra Cứu Đường Dẫn

<!-- ev: C1.1 C1.2 C1.3 C1.8 -->
```mermaid
flowchart TD
    App["App: open('/data/app.log', O_RDONLY)"] --> Syscall["VFS Syscall Interface"]
    Syscall --> Dcache{"dcache có '/data/app.log'?"}
    Dcache -- "Hit" --> Icache{"inode trong icache?"}
    Dcache -- "Miss" --> Lookup["ext4_lookup() đọc Dir Block"]
    Lookup --> Fill["Nạp dentry vào dcache & inode vào icache"] --> Icache
    Icache -- "Hit" --> FileObj["Tạo struct file (f_op của ext4)"]
    Icache -- "Miss" --> ReadIT["Đọc Inode Table trên đĩa"] --> FileObj
    FileObj --> FD["Trả File Descriptor (xem 3_6_2)"]
```

### 3.2 Bố Cục Ext4 & So Sánh Hard Link vs Symlink

<!-- ev: C1.4 C1.5 C1.6 C1.7 C1.13 C1.15 -->
```mermaid
flowchart LR
    subgraph Disk ["Phân vùng Ext4 trên đĩa"]
        Pad["Padding 1024B"] --> BG0["Block Group 0<br/>Primary Superblock (offset 1024)<br/>Group Desc · Bitmaps · Inode Table · Data"]
        BG0 --> BG1["Block Group 1<br/>Backup Superblock · Inode Table · Data"]
        BG1 --> JBD2["JBD2 Journal"]
    end
    subgraph Links ["Hard Link vs Symlink"]
        D1["Dir Entry: notes.txt"] -->|"Trực tiếp"| IA["Inode #131074 (nlink=2)<br/>Extents -> Data Blocks"]
        D2["Dir Entry: notes-hard.txt"] -->|"Cùng Inode"| IA
        D3["Dir Entry: notes-sym.txt"] -->|"Inode riêng"| IB["Inode #131075 (type: l)<br/>Payload: 'notes.txt'"]
        IB -.->|"Đường dẫn"| D1
    end
```

---

## 4. Thực Hành (Hands-on)

> **Ngữ cảnh phiên bản**: Minh họa theo **Ubuntu 24.04 LTS** (kernel `6.8`, `coreutils`, `e2fsprogs` `1.47.x`); trên **RHEL 9 / Rocky 9** (kernel `5.14`, `e2fsprogs` `1.46.x`), lệnh hoàn toàn tương đương.
> ⚠️ **Chưa chạy thử (not executed by the squad)**: Đầu ra bên dưới mang tính **minh họa (illustrative output)** theo tài liệu chính thức, chưa chạy thực tế trên VM.

Ví dụ xuyên suốt dưới đây thao tác trên một tập tin thử nghiệm để quan sát sự khác nhau giữa hai kiểu liên kết và siêu dữ liệu inode.

### 4.1 Tạo Link & Inspect Bằng `ls -li` và `stat`

`ls -li` in **số inode ở cột 1** và **số hard link (`nlink`) ở cột 3**; `stat` hiển thị đầy đủ siêu dữ liệu của inode. <!-- ev: C1.17 -->

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)

<!-- ev: C1.13 C1.15 C1.17 -->
```bash
mkdir -p /tmp/vfs-lab && cd /tmp/vfs-lab
printf "Hello Ext4\n" > notes.txt
ln notes.txt notes-hard.txt          # Hard link
ln -s notes.txt notes-sym.txt        # Symbolic link
ls -li
```

Đầu ra minh họa:

<!-- ev: C1.13 C1.15 C1.17 -->
```text
total 8
131074 -rw-r--r-- 2 user user 11 Dec  5 10:00 notes-hard.txt
131075 lrwxrwxrwx 1 user user  9 Dec  5 10:00 notes-sym.txt -> notes.txt
131074 -rw-r--r-- 2 user user 11 Dec  5 10:00 notes.txt
```

`notes.txt` và `notes-hard.txt` dùng chung **inode `131074`** (`nlink = 2`), còn `notes-sym.txt` mang **inode riêng `131075`**, kiểu `l`, kích thước `9` byte (độ dài chuỗi `"notes.txt"`). <!-- ev: C1.13 C1.15 -->

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)

<!-- ev: C1.12 C1.13 C1.15 C1.17 -->
```bash
stat notes.txt
rm notes.txt
stat notes-hard.txt
cat notes-hard.txt
cat notes-sym.txt
```

Đầu ra minh họa:

<!-- ev: C1.12 C1.13 C1.15 C1.17 -->
```text
# Output của stat notes.txt (trước khi rm):
  File: notes.txt
  Size: 11        	Blocks: 8          IO Block: 4096   regular file
Device: 8,2	Inode: 131074      Links: 2
Access: (0644/-rw-r--r--)  Uid: ( 1000/    user)   Gid: ( 1000/    user)
Access: 2026-12-05 10:00:01.123456789 +0700
Modify: 2026-12-05 10:00:00.123456789 +0700
Change: 2026-12-05 10:00:05.123456789 +0700
 Birth: 2026-12-05 10:00:00.123456789 +0700

# Sau khi rm notes.txt:
# - notes-hard.txt vẫn đọc bình thường ("Hello Ext4"), Links giảm từ 2 xuống 1.
# - cat notes-sym.txt báo lỗi: cat: notes-sym.txt: No such file or directory (dangling link).
```

Chú ý `Change` (`ctime`) cập nhật khi chạy `ln` do `Links` đổi từ `1` sang `2`, trong khi `Modify` (`mtime`) giữ nguyên; `Birth` (`crtime`) là thời điểm tạo file do `ext4` lưu. <!-- ev: C1.12 -->

### 4.2 Kiểm Tra Inode Trống Với `df -i` Và Superblock Với `tune2fs -l` / `dumpe2fs -h`

`df -i` báo cáo tổng inode, số đã dùng (`IUsed`), còn trống (`IFree`) và tỷ lệ sử dụng (`IUse%`) theo từng filesystem. <!-- ev: C1.17 --> Còn `tune2fs -l` và `dumpe2fs -h` (gói `e2fsprogs`, thường cần `sudo`) đọc trực tiếp superblock của `ext2/ext3/ext4` để xác minh block size, inode count, inode size, journal inode và vị trí backup superblock. <!-- ev: C1.18 -->

<!-- ev: C1.5 C1.16 C1.17 C1.18 -->
```bash
df -i /tmp
sudo tune2fs -l /dev/sda2 | grep -E "Filesystem state|Block size|Inode count|Inode size|Journal inode"
sudo dumpe2fs -h /dev/sda2 | grep -E "Block count|Free blocks|Inode size|Backup superblock"
```

Đầu ra minh họa:

<!-- ev: C1.5 C1.16 C1.17 C1.18 -->
```text
Filesystem       Inodes  IUsed   IFree IUse% Mounted on
/dev/sda2       3276800 245120 3031680    8% /

Filesystem state:         clean
Inode count:              3276800
Block size:               4096
Inode size:               256
Journal inode:            8
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

### 5.1 Hiểu Lầm "Inode Ext4 Luôn Là 256 Bytes"

Kích thước inode của `ext4` **không phải hằng số cố định 256 bytes** mà được cấu hình lúc tạo filesystem qua `mkfs.ext4 -I <size>` (`mke2fs`) và tham số `inode_size` trong `/etc/mke2fs.conf`. <!-- ev: C1.16 --> Trên các distro hiện đại, profile `ext4` mặc định thường đặt `inode_size = 256` (chứa mốc thời gian nano-giây, `crtime`, inline extents), nhưng profile `small` hoặc phân vùng nâng cấp từ `ext2`/`ext3` có thể dùng `128` byte, hoặc người vận hành chọn lũy thừa của 2 lớn hơn; luôn kiểm tra thực tế bằng `tune2fs -l` hoặc `dumpe2fs -h`. <!-- ev: C1.16 C1.18 -->

### 5.2 Lỗi `ENOSPC` ("No space left on device") Dù Đĩa Vẫn Còn Chỗ

1. **Cạn bảng Inode (Inode Exhaustion)**: Hàng triệu file nhỏ (session, cache, mail queue) có thể dùng hết inode cố định trên `ext4` (`df -i` đạt `100% IUse%`), gây lỗi `ENOSPC` dù `df -h` còn nhiều block trống. <!-- ev: C1.19 -->
2. **Deleted-but-Open File**: Xóa file lớn bằng `rm` khi tiến trình vẫn giữ file descriptor khiến mất directory entry nhưng VFS chưa giải phóng inode và Data Blocks cho tới khi tiến trình đóng descriptor đó (`lsof +L1`, xem thêm `3_6_2`). <!-- ev: C1.20 -->

### 5.3 Bẫy Hard Link & Symlink Trong Vận Hành

Di chuyển file đích hoặc dùng đường dẫn tương đối sai gốc khiến symlink biến thành *dangling link*; sao chép không giữ tùy chọn bảo toàn hard link sẽ nhân đôi dữ liệu thật trên đĩa; và Linux cấm người dùng tạo hard link tới thư mục để tránh vòng lặp cây thư mục. <!-- ev: C1.14 C1.15 -->

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1 (Tình huống thực chiến)**: Dịch vụ web trên `ext4` báo `No space left on device`, nhưng `df -h` chỉ báo `52%`. Cần kiểm tra hai khả năng nào liên quan tới inode và bằng lệnh gì?

<details>
<summary>Đáp án</summary>

1. Chạy `df -i` để kiểm tra Inode Exhaustion (`100% IUse%` do quá nhiều file nhỏ). <!-- ev: C1.17 C1.19 -->
2. Kiểm tra file đã `rm` nhưng còn tiến trình mở bằng `lsof +L1`, vì VFS chỉ giải phóng inode/Data Blocks khi file descriptor cuối cùng đóng lại. <!-- ev: C1.20 -->

</details>

**Câu 2 (English Interview Question)**: *"In Linux, what is stored inside an inode, what is NOT stored there, and why can't you create a hard link across two different mounted filesystems?"*

<details>
<summary>Đáp án</summary>

- An **inode** stores metadata (type, permissions, UID/GID, size, `atime`/`mtime`/`ctime`/`crtime`, `nlink`, block count, block pointers/extents) and does **NOT** store the **filename** (in directory entries) or **file data** (in data blocks). <!-- ev: C1.12 -->
- A **hard link** points directly to an inode number; because inode numbers are unique only within a single mounted filesystem, it cannot cross filesystem boundaries—use a **symbolic link** instead. <!-- ev: C1.14 C1.15 -->

</details>

**Câu 3 (Kiến trúc Ext4)**: Vì sao `ext4` dùng **extent tree** thay cho mô hình 15 con trỏ trực tiếp/gián tiếp khi lưu file lớn?

<details>
<summary>Đáp án</summary>

- Mô hình chỉ mục cổ điển liệt kê từng block đơn lẻ nên sinh ra nhiều block gián tiếp trung gian và tăng lượt đọc đĩa với file lớn. <!-- ev: C1.10 -->
- `ext4` dùng **extent** để ánh xạ cả dải block liên tiếp (tối đa 4 extent inline trong inode trước khi mở rộng thành cây), giảm mạnh siêu dữ liệu và số I/O tra cứu. <!-- ev: C1.11 -->

</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [Overview of the Linux Virtual File System](https://docs.kernel.org/filesystems/vfs.html) - Tài liệu chính thức từ Linux Kernel về VFS, `super_block`, `inode`, `dentry`, `file`, `dcache` và `icache`.
- [Ext4 Disk Layout — Linux Kernel Documentation](https://docs.kernel.org/filesystems/ext4/index.html) - Tài liệu chính thức về bố cục ext4, block groups, superblock, inodes, extents và JBD2.
- [inode(7) — Linux Manual Pages](https://man7.org/linux/man-pages/man7/inode.7.html) - Siêu dữ liệu inode và các mốc thời gian chuẩn POSIX/Linux.
- [mke2fs(8)](https://man7.org/linux/man-pages/man8/mke2fs.8.html), [tune2fs(8)](https://man7.org/linux/man-pages/man8/tune2fs.8.html) & [dumpe2fs(8)](https://man7.org/linux/man-pages/man8/dumpe2fs.8.html) - Cấu hình `inode_size` (`/etc/mke2fs.conf`) và đọc thông tin superblock.
- [link(2)](https://man7.org/linux/man-pages/man2/link.2.html) & [symlink(2)](https://man7.org/linux/man-pages/man2/symlink.2.html) - Ngữ nghĩa system call của hard link (`EXDEV`) và symbolic link.
- [POSIX `link` Specification — The Open Group](https://pubs.opengroup.org/onlinepubs/9699919799/functions/link.html) - Đặc tả chuẩn POSIX về hard link và bộ đếm `nlink`.
