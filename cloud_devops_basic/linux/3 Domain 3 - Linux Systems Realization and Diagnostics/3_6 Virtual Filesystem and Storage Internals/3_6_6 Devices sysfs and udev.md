# 3_6_6 Devices, sysfs & udev

> **Khóa học**: Cloud DevOps Basic — Linux Realization
> **Phân nhóm**: 3 Domain 3 - Linux Systems Realization and Diagnostics › 3_6 Virtual Filesystem and Storage Internals
> **Chủ đề**: Cách nhân Linux phát hiện phần cứng, cấu trúc cây `/sys` (`sysfs`), cơ chế `devtmpfs`, rule của `systemd-udevd`, công cụ `udevadm` và đặt tên bền vững cho ổ đĩa cùng card mạng
> **Trạng thái**: Đã viết (WRITE-CDB-3_6_6, 05-12-2026)
> **Checklist đối chiếu**: [3_6_6](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items)

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

Ngày trước, `/dev` chứa hàng nghìn tệp thiết bị tạo sẵn tĩnh cho cả phần cứng không tồn tại. Khi phần cứng cắm nóng (hot-plug) như USB, NVMe và card mạng PCIe phổ biến, thứ tự phát hiện thiết bị giữa các lần khởi động không còn cố định (ví dụ `/dev/sda` có thể đổi thành `/dev/sdb`). Linux giải quyết bằng cách để nhân tạo node thô trong `devtmpfs` và phơi bày thông tin ra `/sys`, còn `systemd-udevd` ở không gian người dùng gán symlink bền vững và phân quyền chuẩn xác <!-- ev: C6.2 C6.3 -->.

### 1.1 Luồng phát hiện phần cứng: `kobject`, `sysfs`, `devtmpfs` và `systemd-udevd`

Chuỗi phát hiện phần cứng phối hợp bốn thành phần từ tầng nhân lên tầng người dùng:

- **`kobject` và `sysfs` (`/sys`)**: `kobject` (Kernel Object) là cấu trúc dữ liệu nền tảng của mô hình thiết bị trong nhân Linux, còn `sysfs` (mount tại `/sys`) là hệ thống tệp ảo xuất các đối tượng, thuộc tính và mối quan hệ thiết bị ra không gian người dùng <!-- ev: C6.1 -->.
- **`devtmpfs` (`/dev`)**: Khi driver nhân đăng ký thiết bị mới, hệ thống tệp tạm trên RAM `devtmpfs` (mount tại `/dev`) tự động tạo device node ban đầu (tệp đặc biệt chứa mã thiết bị) với quyền mặc định thuộc về `root` <!-- ev: C6.2 -->.
- **`uevent` qua Netlink và `systemd-udevd`**: Nhân đồng thời phát thông điệp `uevent` qua socket `NETLINK_KOBJECT_UEVENT` tới tiến trình nền `systemd-udevd` để đối chiếu rule, cập nhật quyền sở hữu, tạo symlink và lưu vào cơ sở dữ liệu thiết bị <!-- ev: C6.3 -->.
- **Vai trò khởi động sớm và chính sách**: `devtmpfs` đảm bảo node tối thiểu như `/dev/console` và `/dev/null` tồn tại ngay khi khởi động sớm trước lúc `systemd-udevd` chạy, còn `systemd-udevd` lo đặt tên bền vững, phân quyền và xử lý cắm/rút thiết bị <!-- ev: C6.4 -->.

### 1.2 Cấu trúc thư mục `/sys` (`sysfs`) và đọc thuộc tính thiết bị

Quản trị viên có thể đọc trực tiếp trạng thái phần cứng qua bốn nhánh chính của hệ thống tệp ảo:

<!-- ev: C6.5 C6.6 -->
| Thư mục | Ý nghĩa và cách tổ chức | Ví dụ |
| :--- | :--- | :--- |
| `/sys/devices/` | Cây phân cấp gốc phản ánh cấu trúc phần cứng và bus vật lý của mọi thiết bị được nhân nhận diện | `/sys/devices/pci0000:00/.../block/sda` |
| `/sys/block/` | Symlink trỏ về `/sys/devices/`, liệt kê các thiết bị khối (ổ cứng, NVMe, loopback) | `/sys/block/sda`, `/sys/block/nvme0n1` |
| `/sys/class/` | Symlink trỏ về `/sys/devices/`, phân nhóm thiết bị theo chức năng (`net`, `tty`, cảm biến) | `/sys/class/net/ens3`, `/sys/class/tty/tty0` |
| `/sys/bus/` | Symlink trỏ về `/sys/devices/`, phân nhóm thiết bị và driver theo loại bus | `/sys/bus/pci/devices/`, `/sys/bus/usb/devices/` |

Các tệp trong thư mục thiết bị thuộc `/sys` đại diện cho thuộc tính nhân; đọc tệp trả về trạng thái thực (như kích thước, `ro`), còn ghi vào tệp có quyền ghi (như `uevent`, `rescan`) sẽ kích hoạt hành động trong nhân <!-- ev: C6.7 -->.

### 1.3 Ngữ pháp và thứ tự ưu tiên của `udev` rules

Khi nhận `uevent`, `systemd-udevd` đối chiếu thiết bị với các quy tắc lưu trong tệp `.rules` <!-- ev: C6.8 -->.

- **Ưu tiên thư mục**: `systemd-udevd` nạp `.rules` từ ba thư mục theo thứ tự giảm dần: `/etc/udev/rules.d/` (cấu hình cục bộ), `/run/udev/rules.d/` (tạm thời khi chạy) và `/usr/lib/udev/rules.d/` (mặc định của gói phần mềm; một số hệ thống cũ dùng `/lib/udev/rules.d/`), tệp trùng tên ở thư mục ưu tiên cao hơn sẽ ghi đè hoàn toàn tệp ở thư mục thấp hơn <!-- ev: C6.8 -->.
- **Thứ tự thực thi**: Các tệp rule được gộp và chạy theo thứ tự từ điển (lexical order), thường có tiền tố hai chữ số như `50-` hay `99-`, giúp rule sau đọc hoặc sửa giá trị từ rule trước <!-- ev: C6.9 -->.

Mỗi dòng rule (trừ dòng trống và chú thích `#`) gồm các cặp `KEY<toán_tử>"giá_trị"` cách nhau bởi dấu phẩy; nếu mọi điều kiện so khớp đều đúng thì các phép gán được thực thi <!-- ev: C6.10 -->:

<!-- ev: C6.10 -->
| Nhóm | Toán tử | Chức năng | Ví dụ |
| :--- | :--- | :--- | :--- |
| So khớp | `==` | Kiểm tra bằng đúng mẫu (hỗ trợ `*`, `?`) | `SUBSYSTEM=="block"` |
| So khớp | `!=` | Kiểm tra khác mẫu | `KERNEL!="ram*"` |
| Gán | `=` | Gán giá trị mới (ghi đè giá trị cũ) | `MODE="0660"` |
| Gán | `+=` | Thêm giá trị vào danh sách đã có (`SYMLINK`, `RUN`) | `SYMLINK+="app-disk"` |
| Gán | `:=` | Gán cố định cuối cùng, không cho rule sau ghi đè | `OWNER:="postgres"` |

Các khóa (keys) thường dùng nhất:

- **So khớp trên chính thiết bị**: `KERNEL` khớp tên thiết bị do nhân đặt (`KERNEL=="sd*"`), `SUBSYSTEM` khớp hệ thống con (`SUBSYSTEM=="block"`), và `ATTR{tệp}` đọc thuộc tính `/sys` trực tiếp trên thiết bị <!-- ev: C6.11 -->.
- **So khớp thiết bị cha (`KERNELS`, `SUBSYSTEMS`, `ATTRS{...}`, `DRIVERS`)**: Các khóa số nhiều dò ngược lên cây `/sys/devices/`, và mọi khóa số nhiều trên cùng một dòng rule chỉ được phép khớp trên cùng một thiết bị cha duy nhất <!-- ev: C6.12 -->.
- **Biến môi trường `ENV{key}`**: Dùng với `==`/`!=` để kiểm tra thuộc tính trong cơ sở dữ liệu udev, hoặc với `=` để gán biến cho rule sau và lệnh ngoài <!-- ev: C6.13 -->.
- **`SYMLINK+="tên"`**: Tạo liên kết mềm `/dev/tên` trỏ về device node gốc mà không đổi tên node trong `devtmpfs` <!-- ev: C6.14 -->.
- **`OWNER`, `GROUP`, `MODE`**: Thiết lập chủ sở hữu, nhóm và quyền bát phân (như `0660`) trên device node trong `/dev` <!-- ev: C6.15 -->.
- **`RUN+="đường_dẫn"`**: Chạy chương trình ngắn hạn sau khi tạo node, symlink và phân quyền <!-- ev: C6.16 -->. Lệnh chạy qua `RUN` bị `systemd-udevd` giới hạn thời gian xử lý (event timeout) và sẽ bị ngắt nếu treo lâu, đồng thời tác vụ dài hoặc chờ mạng sẽ làm nghẽn hàng đợi sự kiện <!-- ev: C6.17 -->.

### 1.4 Đặt tên bền vững cho ổ đĩa (`/dev/disk/by-*`) và card mạng

Để tránh phụ thuộc vào tên nhân dễ biến động khi khởi động, `systemd-udevd` cung cấp định danh cố định <!-- ev: C6.22 C6.23 -->:

- **Ổ đĩa (`/dev/disk/by-*`)**: `systemd-udevd` tự tạo symlink dưới `/dev/disk/` gồm `by-uuid/` (UUID filesystem), `by-partuuid/` (UUID phân vùng GPT), `by-id/` (mã phần cứng/bus), `by-path/` (đường dẫn vật lý trên bus) và `by-label/` (nhãn filesystem), giúp cấu hình mount không bị nhầm đĩa <!-- ev: C6.22 -->.
- **Card mạng (Predictable Network Interface Names)**: Bộ tạo tên `net_id` của `systemd-udevd` gán tên theo vị trí phần cứng như `enoX` (cổng onboard từ firmware), `ensX` (khe PCIe hotplug) hoặc `enpXsY` (vị trí bus/slot PCI), thay cho `ethX` dễ tráo đổi <!-- ev: C6.23 -->.

> **Nâng cao (có thể bỏ qua ở lần đọc đầu)**: Phân vùng và `/etc/fstab` xem ở bài [3_6_3](<./3_6_3 Block Devices Mounting and fstab.md>). Module driver nhân (`modprobe`, `/etc/modprobe.d/`) nằm ở bài `3_7_6`, còn cấu hình IP với NetworkManager thuộc bài `13_1`.

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Hãy tưởng tượng một **bến nhận hàng thông minh tại kho vận**:

1. **Nhân viên tiếp nhận tại cửa kho (`devtmpfs` + `/sys`)**: Xe chở hàng mới tới, nhân viên đặt kiện hàng tạm lên sàn và dán số thứ tự xe đến, đồng thời ghi mã vạch, trọng lượng lên bảng kiểm kê điện tử.
2. **Tiếng chuông bộ đàm (`uevent`)**: Nhân viên nhấn chuông báo có kiện hàng mới vừa nhập bến.
3. **Điều phối viên (`systemd-udevd`)**: Nghe chuông, điều phối viên mở sổ quy tắc nội bộ (ưu tiên cao hơn sổ mẫu in sẵn), đối chiếu mã vạch rồi dán thêm bảng tên lối đi cố định để ai cũng tìm đúng kiện hàng dù thứ tự xe thay đổi.
4. **Khóa phân quyền (`OWNER`, `GROUP`, `MODE`)**: Điều phối viên gắn thẻ chỉ cho tổ kỹ thuật được mở kiện hàng, thay vì mặc định chỉ trưởng kho mới mở được.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Sơ đồ tuần tự dưới đây minh họa luồng xử lý thiết bị từ lúc phần cứng xuất hiện đến khi hoàn tất phân quyền và tạo symlink:

```mermaid
sequenceDiagram
    autonumber
    participant HW as Phần cứng (Disk / NIC mới)
    participant Kernel as Nhân Linux (Driver + kobject)
    participant SysDev as /sys (sysfs) & /dev (devtmpfs)
    participant Udevd as systemd-udevd (User Space)
    participant Rules as Rules (/etc/udev/rules.d > /usr/lib/udev/rules.d)

    HW->>Kernel: Phát hiện thiết bị (Hotplug / Boot)
    Kernel->>SysDev: Tạo kobject trong /sys/devices/... và symlink ở /sys/block/
    Kernel->>SysDev: Tạo node thô /dev/sdb (quyền mặc định root)
    Kernel-->>Udevd: Gửi uevent (add) qua NETLINK_KOBJECT_UEVENT
    Udevd->>Rules: Đọc rule theo thứ tự ưu tiên thư mục & lexical
    Rules-->>Udevd: Khớp KERNEL/SUBSYSTEM/ATTR/ATTRS
    Udevd->>SysDev: Cập nhật GROUP/MODE trên /dev/sdb
    Udevd->>SysDev: Tạo symlink /dev/disk/by-uuid/... & /dev/app-disk
```

---

## 4. Thực Hành (Hands-on)

Các ví dụ dưới đây áp dụng cho **Ubuntu 24.04 LTS** (systemd 255, nhân Linux 6.8) và **RHEL 9** (systemd 252, nhân Linux 5.14) <!-- ev: C6.8 -->. Trên cả hai họ distro hiện đại này, `/lib/udev/rules.d/` trỏ về `/usr/lib/udev/rules.d/` nhờ cơ chế gộp `/usr` (trên các phiên bản Debian/Ubuntu rất cũ chưa gộp, rule mặc định của hệ thống nằm tại `/lib/udev/rules.d/`) <!-- ev: C6.8 -->.

> **Lưu ý đầu ra minh họa**: Các đoạn kết quả dưới đây là **ví dụ minh họa (illustrative output)** với tình huống xuyên suốt là một ổ đĩa phụ mới gắn vào máy ảo lab dưới tên nhân `/dev/sdb`.

### 4.1 Khám phá cấu trúc `/sys` cho ổ đĩa `/dev/sdb`

Mỗi lệnh dưới đây chỉ đọc trạng thái từ hệ thống tệp ảo nên an toàn trên mọi máy Linux:

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C6.5 C6.6 C6.7 -->
```bash
# 1. Xem đường dẫn thật của /sys/block/sdb trỏ về cây /sys/devices/
readlink -f /sys/block/sdb

# 2. Đọc các thuộc tính trực tiếp từ sysfs (ro=0 nghĩa là đọc/ghi, size tính theo sector 512-byte)
cat /sys/block/sdb/ro
cat /sys/block/sdb/size
cat /sys/block/sdb/device/vendor
cat /sys/block/sdb/device/model
```

Kết quả minh họa:

```text
/sys/devices/pci0000:00/0000:00:05.0/virtio2/host0/target0:0:1/0:0:1:0/block/sdb
0
20971520
QEMU    
QEMU HARDDISK   
```

### 4.2 Tra cứu thuộc tính và giám sát sự kiện với `udevadm`

Công cụ `udevadm` hỗ trợ tra cứu cây thuộc tính, theo dõi sự kiện trực tiếp và kiểm thử rule <!-- ev: C6.18 C6.19 -->:

1. **`udevadm info -a -n /dev/sdb`**: Lệnh `udevadm info -a -n /dev/sdb` (tương đương `--attribute-walk`) liệt kê toàn bộ `ATTR` và `ATTRS` dọc chuỗi thiết bị cha trong `/sys` để dùng khi viết rule <!-- ev: C6.18 -->.
2. **`udevadm monitor`**: Lệnh `udevadm monitor` theo dõi trực tiếp cả sự kiện nhân (`KERNEL`) lẫn sự kiện sau khi `systemd-udevd` xử lý (`UDEV`) <!-- ev: C6.19 -->.

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C6.18 C6.19 -->
```bash
# Liệt kê thuộc tính thiết bị và chuỗi thiết bị cha
udevadm info -a -n /dev/sdb | head -n 35

# Theo dõi sự kiện khi gắn/rút hoặc trigger thiết bị
udevadm monitor --property
```

Kết quả minh họa (rút gọn):

```text
  looking at device '/devices/pci0000:00/0000:00:05.0/virtio2/host0/target0:0:1/0:0:1:0/block/sdb':
    KERNEL=="sdb"
    SUBSYSTEM=="block"
    ATTR{ro}=="0"
    ATTR{size}=="20971520"

  looking at parent device '/devices/pci0000:00/0000:00:05.0/virtio2/host0/target0:0:1/0:0:1:0':
    SUBSYSTEMS=="scsi"
    ATTRS{model}=="QEMU HARDDISK   "
```

### 4.3 Viết, kiểm thử và nạp lại một udev rule tùy chỉnh

Giả sử ứng dụng trên VM cần đường dẫn ổn định `/dev/app-disk` với quyền `0660` cho nhóm `disk` <!-- ev: C6.14 C6.15 -->:

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)
> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C6.8 C6.9 C6.11 C6.12 C6.14 C6.15 -->
```bash
# Tạo tệp rule ưu tiên cao trong /etc/udev/rules.d/ (chạy gần cuối với tiền tố 99-)
sudo tee /etc/udev/rules.d/99-app-disk.rules << 'EOF'
ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="sd*", ENV{DEVTYPE}=="disk", ATTRS{model}=="QEMU HARDDISK   ", SYMLINK+="app-disk", GROUP="disk", MODE="0660"
EOF
```

Trước khi nạp rule vào hệ thống đang chạy, dùng `udevadm test` để mô phỏng. Lệnh `udevadm test <syspath>` mô phỏng quá trình đối chiếu rule cho một đường dẫn trong `/sys` và in chi tiết rule khớp mà không thực thi các lệnh trong `RUN` <!-- ev: C6.20 -->. Sau đó, dùng `udevadm control --reload-rules` để nạp lại các tệp rule từ đĩa vào `systemd-udevd`, rồi dùng `udevadm trigger` để phát lại sự kiện cho thiết bị đang gắn mà không cần khởi động lại máy <!-- ev: C6.21 -->:

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)
> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C6.20 C6.21 -->
```bash
# 1. Mô phỏng đối chiếu rule cho /sys/block/sdb
sudo udevadm test /sys/block/sdb 2>&1 | grep -E "app-disk|GROUP|MODE"

# 2. Nạp lại rule và kích hoạt sự kiện change cho thiết bị sdb
sudo udevadm control --reload-rules
sudo udevadm trigger --action=change /sys/block/sdb

# 3. Kiểm tra symlink mới tạo và quyền truy cập
ls -l /dev/app-disk /dev/sdb
```

Kết quả minh họa:

```text
lrwxrwxrwx 1 root root 3 Dec  5 10:15 /dev/app-disk -> sdb
brw-rw---- 1 root disk 8, 16 Dec  5 10:15 /dev/sdb
```

### 4.4 Quan sát tên bền vững của ổ đĩa và card mạng

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C6.22 C6.23 -->
```bash
# Xem các symlink bền vững do systemd-udevd tự tạo cho ổ đĩa
ls -l /dev/disk/by-id/ /dev/disk/by-uuid/

# Xem thông tin đặt tên dự đoán được (net_id) trên giao diện mạng ens3 (hoặc enp1s0)
udevadm info -q property -p /sys/class/net/ens3 | grep -E "ID_NET_NAME|INTERFACE="
```

Kết quả minh họa:

```text
INTERFACE=ens3
ID_NET_NAME_MAC=enx525400123456
ID_NET_NAME_SLOT=ens3
ID_NET_NAME_PATH=enp0s3
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

1. **Chạy script dài hạn hoặc gọi mạng trong `RUN+=`**: Lệnh trong `RUN` bị `systemd-udevd` giới hạn timeout và sẽ bị ngắt, đồng thời làm nghẽn hàng đợi sự kiện <!-- ev: C6.17 -->. **Giải pháp**: Gắn `TAG+="systemd", ENV{SYSTEMD_WANTS}="ten-service@.service"` để giao việc cho `systemd` quản lý độc lập.
2. **Dùng `/dev/sdX` hoặc `ethX` trong cấu hình vận hành**: Tên nhân gán thay đổi theo thứ tự dò tìm. **Giải pháp**: Dùng `/dev/disk/by-uuid/`, `/dev/disk/by-id/` hoặc symlink tùy chỉnh <!-- ev: C6.22 -->, cùng tên card mạng dự đoán được như `enoX`, `ensX`, `enpXsY` <!-- ev: C6.23 -->.
3. **Trộn `ATTRS{...}` từ hai thiết bị cha khác nhau**: Mọi khóa số nhiều trong một dòng rule chỉ khớp trên cùng một thiết bị cha duy nhất <!-- ev: C6.12 -->; ghép `ATTRS` từ hai tầng cha sẽ khiến rule không bao giờ kích hoạt.
4. **Sửa trực tiếp tệp trong `/usr/lib/udev/rules.d/`**: Bản cập nhật gói sẽ ghi đè thay đổi. **Giải pháp**: Luôn đặt rule tùy chỉnh tại `/etc/udev/rules.d/` vì thư mục này có ưu tiên cao nhất <!-- ev: C6.8 -->.
5. **Đặt `MODE="0666"` trên thiết bị khối**: Mọi user không đặc quyền đều có thể đọc/ghi dữ liệu thô. **Giải pháp**: Gán đúng `GROUP` và `MODE="0660"` theo đặc quyền tối thiểu <!-- ev: C6.15 -->.

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

1. **Tình huống (Troubleshooting)**: Bạn vừa tạo tệp `/etc/udev/rules.d/99-usb-backup.rules` để tạo symlink `/dev/backup-drive` và gắn sẵn ổ USB từ trước. Tuy nhiên `ls /dev/backup-drive` vẫn báo không tìm thấy tệp. Bạn cần chạy hai lệnh nào để áp dụng rule mới mà không phải rút cắm lại ổ USB hay khởi động lại server?
   <details>
   <summary>Đáp án</summary>
   Chạy `sudo udevadm control --reload-rules` để `systemd-udevd` nạp lại danh sách rule từ đĩa, sau đó chạy `sudo udevadm trigger` (có thể chỉ định `--action=change` và syspath của thiết bị) để phát lại sự kiện giúp rule mới được thực thi lên thiết bị đang gắn.
   </details>

2. **Tình huống (Rule Debug)**: Khi viết rule, bạn chạy `udevadm info -a -n /dev/sdb` và copy một thuộc tính `ATTRS{...}` từ khối cha thứ nhất (tầng `scsi`) ghép chung với một thuộc tính `ATTRS{...}` từ khối cha thứ ba (tầng `pci`) vào cùng một dòng rule, nhưng rule không bao giờ kích hoạt. Vì sao?
   <details>
   <summary>Đáp án</summary>
   Theo quy tắc của `udev`, các khóa số nhiều (`KERNELS`, `SUBSYSTEMS`, `ATTRS{...}`, `DRIVERS`) trong cùng một dòng rule chỉ có thể khớp với các thuộc tính thuộc về **cùng một thiết bị cha duy nhất**. Khi cần đối chiếu hai tầng cha khác nhau, phải tách thành hai rule nối tiếp thông qua biến `ENV{...}`.
   </details>

3. **Interview Question (English)**: *"A junior engineer added a custom script via `RUN+="/usr/local/bin/mount-and-sync.sh"` in a udev rule, which mounts an NFS share and rsyncs 50 GB of data. During boot, the sync fails midway and other devices take long to appear. Explain what happened internally in `systemd-udevd` and how you would redesign it."*
   <details>
   <summary>Đáp án</summary>
   `systemd-udevd` is designed only for fast, short-lived device setup tasks. Long-running or network-blocking commands inside `RUN+=` stall the udev worker queue (delaying other hardware events) and are forcefully killed once `systemd-udevd` hits its per-event timeout. The production fix is to decouple the workload by tagging the device in the udev rule (`TAG+="systemd", ENV{SYSTEMD_WANTS}="my-sync.service"`) so `systemd` manages the mount and sync asynchronously as a normal service unit.
   </details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [The sysfs filesystem — Linux Kernel Documentation](https://docs.kernel.org/filesystems/sysfs.html) - Tài liệu chính thức từ nhân Linux giải thích bản chất `kobject`, cấu trúc `/sys` và thuộc tính thiết bị.
- [udev(7) — systemd manual pages](https://www.freedesktop.org/software/systemd/man/latest/udev.html) - Tài liệu chuẩn về thư mục rule, thứ tự ưu tiên, toán tử (`==`, `!=`, `=`, `+=`, `:=`) và các khóa `KERNEL`, `ATTR`, `ATTRS`, `SYMLINK`, `ENV`, `RUN`.
- [udevadm(8) — systemd manual pages](https://www.freedesktop.org/software/systemd/man/latest/udevadm.html) - Hướng dẫn chi tiết các lệnh `info`, `monitor`, `test`, `control --reload-rules` và `trigger`.
- [systemd-udevd.service(8) — systemd manual pages](https://www.freedesktop.org/software/systemd/man/latest/systemd-udevd.service.html) - Mô tả cơ chế hoạt động của `systemd-udevd`, lắng nghe Netlink uevent và giới hạn xử lý sự kiện.
- [systemd.net-naming-scheme(7) — systemd manual pages](https://www.freedesktop.org/software/systemd/man/latest/systemd.net-naming-scheme.html) - Đặc tả cơ chế đặt tên giao diện mạng dự đoán được (`enoX`, `ensX`, `enpXsY`).
- [netlink(7) — Linux manual pages](https://man7.org/linux/man-pages/man7/netlink.7.html) - Đặc tả socket giao tiếp nhân–người dùng bao gồm `NETLINK_KOBJECT_UEVENT`.
