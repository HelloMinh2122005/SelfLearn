# 3_6_3 Block Devices, Mounting & /etc/fstab

> **Khóa học**: Cloud DevOps Basic — Linux Realization
> **Phân nhóm**: 3 Domain 3 - Linux Systems Realization and Diagnostics › 3_6 Virtual Filesystem and Storage Internals
> **Chủ đề**: Block Devices, Mounting & `/etc/fstab`
> **Trạng thái**: Đã viết (WRITE-CDB-3_6_3, 05-12-2026)
> **Checklist đối chiếu**: [3_6_3](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

Khác với Windows gán ký tự riêng (`C:\`, `D:\`), Linux gom mọi không gian lưu trữ vào một cây thư mục duy nhất bắt đầu từ `/`. Một ổ cứng mới gắn vào chỉ là thiết bị khối thô; để dùng được, bạn phải chia phân vùng, tạo hệ thống tệp (`mkfs`), gắn (`mount`) vào một thư mục trên cây VFS, và khai báo trong `/etc/fstab` để tự động gắn khi khởi động. <!-- ev: C3.1 C3.13 -->

**Phạm vi**: Các chủ đề liên quan được tách sang bài riêng gồm 3_6_1 (cấu trúc hệ thống tệp), 3_6_4 (kiểu gắn đặc biệt), 3_6_6 (quản lý thiết bị), 10_1 và 10_2 (lưu trữ nâng cao), và 3_7_7 (cứu hộ khởi động).

### 1.1 Khám phá thiết bị khối: `lsblk` và `blkid`

**Block device** đọc/ghi theo khối cố định (sector/block), xuất hiện trong `/dev` như `/dev/sda`, `/dev/vda` (VM) hoặc `/dev/nvme0n1` (NVMe), và khi chia nhỏ sẽ tạo thành **partition** như `/dev/sdb1` hay `/dev/nvme0n1p1`. <!-- ev: C3.5 -->

- **`lsblk` (`util-linux`)**: Đọc `sysfs` và cơ sở dữ liệu `udev` để hiển thị cây thiết bị khối, kích thước và điểm gắn (`MOUNTPOINTS`); cờ `-f` (`--fs`) hiện thêm `FSTYPE`, `LABEL` và `UUID`. <!-- ev: C3.5 -->
- **`blkid` (`util-linux`)**: Dò trực tiếp siêu dữ liệu trên thiết bị để in `UUID`, `PARTUUID`, `TYPE` và `LABEL`; chạy với `sudo` sẽ quét đĩa trực tiếp ngay cả khi bộ đệm `udev` chưa cập nhật. <!-- ev: C3.6 -->

### 1.2 Phân vùng đĩa: MBR vs GPT và công cụ (`fdisk`, `parted`, `partprobe`)

Bảng phân vùng ghi bản đồ ranh giới các phân vùng trên ổ đĩa để kernel nhận diện.

| Tiêu chí | MBR (Master Boot Record) | GPT (GUID Partition Table) |
| :--- | :--- | :--- |
| **Vị trí bảng** | Sector 0 (512 byte đầu đĩa) <!-- ev: C3.7 --> | Header + bảng chính ở đầu đĩa, **bảng dự phòng ở cuối đĩa**, kèm CRC32 <!-- ev: C3.8 --> |
| **Số phân vùng** | Tối đa **4 primary** (muốn thêm phải dùng 1 *extended* chứa *logical*) <!-- ev: C3.7 --> | Mặc định **128 phân vùng** trực tiếp, không cần extended/logical <!-- ev: C3.8 --> |
| **Dung lượng tối đa** | Địa chỉ sector 32-bit → **2 TiB** (với sector 512 byte) <!-- ev: C3.7 --> | Địa chỉ LBA 64-bit → vượt xa 2 TiB (hỗ trợ đến hàng ZiB) <!-- ev: C3.8 --> |

- **`fdisk` (`util-linux`)**: Công cụ tương tác hỗ trợ cả bảng phân vùng MBR (`dos`) và GPT (`gpt`). <!-- ev: C3.9 -->
- **`parted` (GNU Parted)**: Hỗ trợ cả chế độ tương tác lẫn dòng lệnh không tương tác (`-s`) để tự động hóa tạo bảng GPT/MBR và phân vùng. <!-- ev: C3.9 -->
- **`partprobe` (GNU Parted)**: Yêu cầu kernel đọc lại bảng phân vùng mới mà không cần reboot; nếu phân vùng trên đĩa đang được mount hoặc bận, kernel sẽ từ chối cập nhật. <!-- ev: C3.10 -->

### 1.3 Tạo hệ thống tệp (`mkfs.ext4`, `mkfs.xfs`)

Lệnh `mkfs` ghi cấu trúc siêu dữ liệu ban đầu của hệ thống tệp (superblock, inode/allocation, journal) lên phân vùng trống trước khi mount. <!-- ev: C3.11 -->

- **`mkfs.ext4` (`e2fsprogs`)**: Tạo hệ thống tệp `ext4` (phổ biến trên Debian/Ubuntu); dùng `-L <nhãn>` để đặt volume label. <!-- ev: C3.11 -->
- **`mkfs.xfs` (`xfsprogs`)**: Tạo hệ thống tệp `XFS` (mặc định trên họ RHEL/Rocky Linux); hỗ trợ đặt nhãn qua `-L <nhãn>`. <!-- ev: C3.11 -->

### 1.4 Gắn và gỡ hệ thống tệp (`mount`, `umount`, `findmnt`, `/proc/mounts`)

Trong lớp VFS, `mount` gắn gốc của một hệ thống tệp trên thiết bị khối vào một thư mục sẵn có gọi là **mount point** trên cây `/`. <!-- ev: C3.1 -->

- **Che khuất thư mục (Mount point hiding)**: Nếu mount point đã có tệp bên trong, lệnh `mount` tạm thời **che khuất** chúng (không xóa); nội dung cũ sẽ hiện lại nguyên vẹn sau khi `umount`. <!-- ev: C3.2 -->
- **Gỡ gắn (`umount`) và lỗi `target is busy`**: `umount <mountpoint>` xả bộ đệm và tách hệ thống tệp; nếu tiến trình còn mở tệp hoặc đứng ở `cwd` bên trong mount point, kernel báo `target is busy` (kiểm tra bằng `lsof +f -- <mountpoint>` hoặc `fuser -m <mountpoint>`). <!-- ev: C3.3 -->
- **Cẩn trọng với `umount -l` và `umount -f`**: <!-- ev: C3.4 -->
  - `umount -l` (`--lazy`): Tách ngay khỏi cây thư mục và dọn tham chiếu khi hết tiến trình mở; nguy cơ là tiến trình cũ vẫn tiếp tục ghi vào đĩa trong khi bạn tưởng đã tháo. <!-- ev: C3.4 -->
  - `umount -f` (`--force`): Dành chủ yếu cho hệ thống tệp mạng treo như NFS không phản hồi; trên đĩa cục bộ thường không ép được tệp đang bận và dễ gây lỗi I/O. <!-- ev: C3.4 -->
- **Kiểm tra mount (`findmnt`, `/proc/mounts`)**: `findmnt` in cây các mount hiện hành; còn `/proc/mounts` (symlink tới `/proc/self/mounts`) phơi bày bảng mount của mount namespace trực tiếp từ kernel. <!-- ev: C3.12 -->

### 1.5 Cấu hình gắn bền vững trong `/etc/fstab`

Mỗi dòng trong `/etc/fstab` (`fstab(5)`) khai báo một mount bền vững qua **6 trường** phân cách bằng khoảng trắng: <!-- ev: C3.13 -->

1. **`fs_spec`**: Thiết bị hoặc nguồn (`UUID=...`, `PARTUUID=...`, `LABEL=...`, `/dev/...`, `server:/path`). <!-- ev: C3.13 -->
2. **`fs_file`**: Đường dẫn mount point (hoặc `none`/`swap` cho swap). <!-- ev: C3.13 -->
3. **`fs_vfstype`**: Kiểu hệ thống tệp (`ext4`, `xfs`, `nfs`, `swap`...). <!-- ev: C3.13 -->
4. **`fs_mntops`**: Các tùy chọn cách nhau bởi dấu phẩy; `defaults` tương đương `rw,suid,dev,exec,auto,nouser,async`. <!-- ev: C3.13 C3.14 -->
5. **`fs_freq`**: Cờ sao lưu cho `dump(8)` (`0` là bỏ qua). <!-- ev: C3.13 C3.14 -->
6. **`fs_passno`**: Thứ tự `fsck` khi boot (`0` bỏ qua, `1` cho `/`, `2` cho hệ thống tệp cục bộ khác; XFS thường đặt `0`). <!-- ev: C3.13 C3.14 -->

#### Vì sao ưu tiên `UUID=` / `PARTUUID=` thay vì `/dev/sdX`?
Tên thiết bị nhân cấp như `/dev/sda`, `/dev/sdb` phụ thuộc thứ tự phát hiện phần cứng và có thể bị đổi tên sau khi thêm/bớt ổ đĩa. <!-- ev: C3.15 -->
- **`UUID=`** gắn với **hệ thống tệp** trong superblock (đổi khi format lại bằng `mkfs`). <!-- ev: C3.16 -->
- **`PARTUUID=`** gắn với **phân vùng GPT** trong bảng phân vùng (giữ nguyên kể cả khi format lại). <!-- ev: C3.16 -->

#### Ngăn treo boot với `nofail` và `_netdev`
Trên hệ thống `systemd` (Ubuntu 22.04/24.04, Debian 12, RHEL 8/9), các mục `/etc/fstab` mặc định là phụ thuộc bắt buộc của `local-fs.target`; nếu đĩa vắng mặt khi boot, `systemd` chờ hết timeout (mặc định 90 giây theo upstream `systemd`) rồi rơi vào `emergency mode`. <!-- ev: C3.17 -->
- **`nofail`**: Báo `systemd` vẫn tiếp tục khởi động bình thường nếu thiết bị không có mặt. <!-- ev: C3.17 -->
- **`_netdev`**: Đánh dấu mount phụ thuộc mạng, chuyển sang `remote-fs.target` và chờ sau `network-online.target`. <!-- ev: C3.18 -->

#### `systemd-fstab-generator` và kiểm thử an toàn
**`systemd-fstab-generator`** đọc `/etc/fstab` lúc boot (và khi chạy `systemctl daemon-reload`) để sinh các unit `.mount` (và `.swap`) vào `/run/systemd/generator/`. <!-- ev: C3.19 -->

Trước khi reboot, luôn kiểm tra bằng hai lệnh:
- **`sudo findmnt --verify`**: Kiểm tra tĩnh cú pháp `/etc/fstab`, các trường và mount point mà chưa gắn thật. <!-- ev: C3.20 -->
- **`sudo mount -a`**: Mount mọi mục chưa gắn trong `/etc/fstab` (trừ `noauto`) để bắt lỗi ngay khi máy đang chạy. <!-- ev: C3.20 -->

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Hãy tưởng tượng máy chủ Linux như một văn phòng trung tâm có một sơ đồ hành lang duy nhất bắt đầu từ sảnh chính `/`. Khi bạn mua một **tủ hồ sơ di động mới** (block device) và đặt vào kho, chưa nhân viên nào thấy được tài liệu bên trong trên sơ đồ hành lang.

1. **Chia ngăn tủ (Partitioning)**: Bạn lắp vách ngăn chia tủ thành các hộc chứa và dán danh mục số ngăn; kiểu cũ (MBR) bị giới hạn ít ngăn và cỡ nhỏ, còn kiểu mới (GPT) hỗ trợ nhiều ngăn, tủ rất lớn và có bản sao danh mục dự phòng.
2. **Đóng kẹp hồ sơ (Formatting)**: Mỗi ngăn trống cần gắn sẵn bảng mục lục và kẹp file chuẩn (`ext4` hoặc `XFS`) mới xếp tài liệu được.
3. **Treo biển chỉ dẫn lên cửa phòng (Mounting)**: Bạn chọn một phòng trên hành lang (mount point `/mnt/data`) để thông thẳng vào ngăn tủ; nếu trong phòng đó trước đây có sẵn mấy thùng đồ, chúng sẽ bị che khuất tạm thời đến khi bạn tháo liên kết tủ ra, và bạn không thể tháo tủ khi vẫn còn người đứng làm việc bên trong.
4. **Ghi bản vẽ cố định (`/etc/fstab`)**: Để mỗi sáng văn phòng mở cửa tự nối đúng tủ đó, bạn ghi vào sổ quy định bằng **số seri khắc trên tủ** (`UUID`) thay vì ghi *"tủ thứ 2 từ trái sang"* (dễ lệch nếu có ai kê thêm tủ mới), kèm ghi chú *"nếu hôm nay tủ chưa về thì cứ mở văn phòng bình thường"* (`nofail`).

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Sơ đồ dưới đây tóm tắt quy trình gắn một ổ đĩa mới từ thiết bị thô đến unit tự động lúc khởi động.

<!-- ev: C3.1 C3.11 C3.19 -->
```mermaid
flowchart TD
    Disk["1. Raw Block Device<br/>/dev/sdb (lsblk)"] --> Part["2. GPT / MBR Partition<br/>fdisk / parted -> /dev/sdb1"]
    Part --> Probe["3. Kernel re-read<br/>partprobe"]
    Probe --> Mkfs["4. Format Filesystem<br/>mkfs.ext4 / mkfs.xfs -> UUID"]
    Mkfs --> Mount["5. mount /dev/sdb1 /mnt/data<br/>VFS tree"]
    Mkfs --> Fstab["6. /etc/fstab<br/>UUID=... /mnt/data ext4 defaults,nofail 0 2"]
    Fstab --> Verify["findmnt --verify & mount -a"]
    Fstab --> Gen["Boot / daemon-reload<br/>systemd-fstab-generator"]
    Gen --> Unit["/run/systemd/generator/mnt-data.mount<br/>-> local-fs.target"]
```

---

## 4. Thực Hành (Hands-on)

Các lệnh minh họa dưới đây áp dụng cho **Ubuntu 24.04 LTS** (`util-linux`, `systemd`, `e2fsprogs`) hoặc **RHEL 9 / Rocky Linux 9** (`xfsprogs`); kết quả in ra là **dữ liệu minh họa (illustrative output)**. <!-- ev: C3.5 C3.11 C3.17 -->

> ⚠️ **Chỉ chạy trên VM thử nghiệm (lab VM only) — NGUY CƠ MẤT DỮ LIỆU**: Các lệnh `fdisk`, `parted`, `mkfs.ext4`, `mkfs.xfs` và sửa `/etc/fstab` sẽ **xóa sạch dữ liệu** nếu chọn nhầm ổ đĩa (như `/dev/sda` chứa OS). Luôn kiểm tra tên đĩa bằng `lsblk` trước.

> ⚠️ **Chưa chạy thử (not executed by the squad)**: Các đoạn lệnh được soạn theo man pages chuẩn, chưa thực thi trực tiếp trên VM kiểm thử.

### Bước 1: Khám phá ổ đĩa (`lsblk`, `blkid`)

<!-- ev: C3.5 -->
```bash
lsblk -f
```

Kết quả minh họa (illustrative output):
```text
NAME   FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sda
├─sda1 vfat   FAT32       1A2B-3C4D                             504.2M     1% /boot/efi
└─sda2 ext4   1.0         9f8e7d6c-5b4a-3210-fedc-ba9876543210   18.4G    34% /
sdb
```
*(Chú thích: `sda` chứa hệ điều hành; `sdb` là đĩa mới chưa phân vùng và chưa có `FSTYPE`.)* <!-- ev: C3.5 -->

### Bước 2: Chia phân vùng GPT (`parted`, `partprobe`)

> ⚠️ **Chỉ chạy trên VM thử nghiệm (lab VM only) — NGUY CƠ MẤT DỮ LIỆU**: `mklabel gpt` xóa bảng phân vùng hiện có trên `/dev/sdb`.

<!-- ev: C3.8 C3.9 C3.10 -->
```bash
sudo parted -s /dev/sdb mklabel gpt
sudo parted -s /dev/sdb mkpart primary ext4 0% 100%
sudo partprobe /dev/sdb
```

*(Hoặc dùng tương tác `sudo fdisk /dev/sdb` rồi gõ `g` để chọn GPT và `n` để tạo phân vùng.)* <!-- ev: C3.9 -->

### Bước 3: Định dạng hệ thống tệp (`mkfs.ext4` / `mkfs.xfs`) và lấy `UUID`

> ⚠️ **Chỉ chạy trên VM thử nghiệm (lab VM only) — NGUY CƠ MẤT DỮ LIỆU**: `mkfs` ghi đè cấu trúc mới lên toàn bộ `/dev/sdb1`.

<!-- ev: C3.11 C3.6 -->
```bash
sudo mkfs.ext4 -L appdata /dev/sdb1
# Hoac tren RHEL/Rocky dung XFS: sudo mkfs.xfs -L appdata /dev/sdb1

sudo blkid /dev/sdb1
```

Kết quả minh họa (illustrative output):
```text
/dev/sdb1: LABEL="appdata" UUID="d4c3b2a1-0987-6543-210f-edcba9876543" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="a1b2c3d4-e5f6-4789-abcd-0123456789ef"
```

### Bước 4: Mount thử và kiểm tra bằng `findmnt` / `/proc/mounts`

> ⚠️ **Chỉ chạy trên VM thử nghiệm (lab VM only)**: Tạo thư mục mount point và gắn thiết bị vào cây VFS.

<!-- ev: C3.1 C3.12 -->
```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
findmnt /mnt/data
grep "/mnt/data" /proc/mounts
```

Kết quả minh họa (illustrative output):
```text
TARGET    SOURCE    FSTYPE OPTIONS
/mnt/data /dev/sdb1 ext4   rw,relatime
```
```text
/dev/sdb1 /mnt/data ext4 rw,relatime 0 0
```

Nếu thử `sudo umount /mnt/data` khi một shell khác đang đứng trong `/mnt/data`, lệnh sẽ báo `target is busy`; dùng `lsof +f -- /mnt/data` hoặc `fuser -m /mnt/data` để tìm tiến trình đang giữ. <!-- ev: C3.3 -->

### Bước 5: Cấu hình `/etc/fstab` và kiểm thử trước reboot

> ⚠️ **Chỉ chạy trên VM thử nghiệm (lab VM only)**: Sai `/etc/fstab` có thể làm kẹt boot (xem quy trình cứu hộ ở bài `3_7_7`).

Ghi dòng cấu hình dùng `UUID=` cùng tùy chọn `defaults,nofail`: <!-- ev: C3.16 C3.17 -->

<!-- ev: C3.13 C3.14 C3.16 C3.17 -->
```text
# Them vao /etc/fstab:
UUID=d4c3b2a1-0987-6543-210f-edcba9876543  /mnt/data  ext4  defaults,nofail  0  2
```

Sau khi lưu `/etc/fstab`, luôn gỡ mount rồi kiểm thử toàn bộ luồng trước khi reboot: <!-- ev: C3.20 -->

<!-- ev: C3.19 C3.20 -->
```bash
sudo umount /mnt/data
sudo findmnt --verify
sudo systemctl daemon-reload
sudo mount -a
findmnt /mnt/data
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

1. **Dùng `/dev/sdX` trong `/etc/fstab`**: Thứ tự đặt tên `/dev/sda`, `/dev/sdb` có thể thay đổi sau reboot khi gắn/tháo đĩa; luôn dùng `UUID=` hoặc `PARTUUID=`. <!-- ev: C3.15 C3.16 -->
2. **Quên `nofail` (hoặc `_netdev` cho NFS)**: Thiếu `nofail` khi volume vắng mặt làm `systemd` chờ hết timeout (mặc định 90 giây trên upstream `systemd`) rồi rơi vào `emergency mode`; thiếu `_netdev` khiến mount mạng chạy trước khi mạng sẵn sàng. <!-- ev: C3.17 C3.18 -->
3. **Không kiểm thử sau khi sửa `/etc/fstab`**: Luôn chạy `findmnt --verify`, `systemctl daemon-reload` và `mount -a` ngay sau khi sửa để phát hiện lỗi cú pháp trước lần reboot tiếp theo. <!-- ev: C3.19 C3.20 -->
4. **Lạm dụng `umount -l` / `umount -f` hoặc đặt sai `fs_passno`**: Khi gặp `target is busy`, hãy tìm và dừng tiến trình giữ mount point thay vì dùng `umount -l` (dễ để tiến trình ghi ngầm vào đĩa đã tách) hoặc `umount -f` (dành cho NFS treo, dễ gây lỗi I/O cục bộ); với XFS, đặt `fs_passno = 0`. <!-- ev: C3.4 C3.14 -->
5. **Mount đè lên thư mục có sẵn dữ liệu**: Tệp cũ bị che khuất hoàn toàn trong lúc mount; nếu dịch vụ ghi dữ liệu trước khi ổ phụ kịp mount, dung lượng phân vùng gốc `/` có thể đầy âm thầm. <!-- ev: C3.2 -->

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1**: Quản trị viên gắn thêm một ổ cứng 4 TiB mới vào máy chủ Linux, nhưng khi dùng bảng phân vùng MBR cũ thì chỉ nhìn thấy hoặc cấp phát được tối đa 2 TiB. Nguyên nhân kỹ thuật là gì và giải pháp chuẩn là gì?

<details>
<summary>Đáp án</summary>

Bảng phân vùng MBR chỉ dùng trường 32-bit để đánh địa chỉ sector, nên với kích thước sector chuẩn 512 byte, dung lượng tối đa MBR quản lý được chỉ là $2^{32} \times 512\text{ byte} = 2\text{ TiB}$. Giải pháp là chuyển sang dùng bảng phân vùng **GPT** (64-bit LBA), đồng thời hỗ trợ mặc định 128 phân vùng và có bảng dự phòng ở cuối đĩa. <!-- ev: C3.7 C3.8 -->

</details>

**Câu 2 (English Interview Question)**: *You edited `/etc/fstab` to auto-mount a secondary EBS/cloud volume using `/dev/xvdb1` without `nofail`. Later, someone detaches that volume and reboots the server. What happens during boot on a systemd-based Linux host, and how would you prevent this in production?*

<details>
<summary>Đáp án</summary>

`systemd-fstab-generator` biến dòng `/etc/fstab` thành một `.mount` unit bắt buộc cho `local-fs.target`. Khi đĩa bị tháo lúc boot, `systemd` chờ hết timeout (mặc định 90 giây theo upstream) rồi rơi vào `emergency mode`. Cách phòng tránh: (1) dùng `UUID=` hoặc `PARTUUID=` thay cho `/dev/xvdb1`; (2) thêm `nofail` (và `_netdev` cho mount mạng); (3) kiểm thử bằng `sudo findmnt --verify`, `sudo systemctl daemon-reload` và `sudo mount -a`. <!-- ev: C3.15 C3.16 C3.17 C3.18 C3.19 C3.20 -->

</details>

**Câu 3**: Khi `sudo umount /mnt/data` báo `target is busy`, bạn xử lý thế nào thay vì chạy ngay `umount -l`?

<details>
<summary>Đáp án</summary>

Dùng `lsof +f -- /mnt/data` hoặc `fuser -m /mnt/data` để xác định tiến trình đang mở tệp hoặc đứng `cwd` trong `/mnt/data`, thoát thư mục hoặc dừng dịch vụ liên quan rồi chạy lại `umount`. Tránh lạm dụng `umount -l` vì tiến trình đang giữ handle vẫn tiếp tục ghi vào hệ thống tệp vừa tách khỏi cây thư mục. <!-- ev: C3.3 C3.4 -->

</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [mount(8) — Linux manual page](https://man7.org/linux/man-pages/man8/mount.8.html) - Cơ chế gắn hệ thống tệp, che khuất mount point, tùy chọn `defaults` và `-a`.
- [umount(8) — Linux manual page](https://man7.org/linux/man-pages/man8/umount.8.html) - Gỡ gắn hệ thống tệp, tùy chọn `-l` (lazy) và `-f` (force).
- [fstab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/fstab.5.html) - Chuẩn 6 trường `/etc/fstab`, `UUID=`, `PARTUUID=`, `nofail`, `_netdev`.
- [lsblk(8) — Linux manual page](https://man7.org/linux/man-pages/man8/lsblk.8.html) - Liệt kê block devices từ `sysfs` và `udev`.
- [blkid(8) — Linux manual page](https://man7.org/linux/man-pages/man8/blkid.8.html) - Dò thuộc tính `UUID`, `PARTUUID`, `TYPE`, `LABEL`.
- [findmnt(8) — Linux manual page](https://man7.org/linux/man-pages/man8/findmnt.8.html) - Kiểm tra cây mount và `findmnt --verify`.
- [fdisk(8) — Linux manual page](https://man7.org/linux/man-pages/man8/fdisk.8.html) - Phân vùng bảng MBR và GPT (`util-linux`).
- [GNU Parted User's Manual](https://www.gnu.org/software/parted/manual/parted.html) - Tài liệu chính thức về `parted` và `partprobe`.
- [systemd-fstab-generator(8) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-fstab-generator.html) - Sinh `.mount` unit từ `/etc/fstab` và xử lý `nofail` / `_netdev`.
- [systemd.mount(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.mount.html) - Đặc tả `.mount` unit, `local-fs.target` và `remote-fs.target`.
- [Overview of the Linux Virtual File System — Kernel Docs](https://docs.kernel.org/filesystems/vfs.html) - Tài liệu nhân Linux về VFS.
