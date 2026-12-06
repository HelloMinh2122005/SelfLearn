# 3_6_2 Linux File Descriptors & Limits

> **Khóa học**: Cloud DevOps Basic — Linux Realization
> **Phân nhóm**: 3 Domain 3 - Linux Systems Realization and Diagnostics › 3_6 Virtual Filesystem and Storage Internals
> **Chủ đề**: File descriptors (`0`/`1`/`2`), kiến trúc bảng file 3 tầng trong kernel, quan sát qua `/proc/[pid]/fd/` & `lsof`, và quản lý giới hạn `RLIMIT_NOFILE` (`ulimit`, `LimitNOFILE=`) vs `fs.file-max` / `fs.nr_open`
> **Trạng thái**: Đã viết (WRITE-CDB-3_6_2, 05-12-2026)
> **Checklist đối chiếu**: [3_6_2](../../../CHECKLIST.md#domain-3-operating-system-realization-linux-deep-dive-48-items)

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

Khi một chương trình trên Linux muốn đọc file, ghi log hay kết nối mạng, nó không thao tác trực tiếp lên ổ đĩa mà yêu cầu hệ điều hành cấp cho một con số đại diện gọi là **File Descriptor (FD)**. Hai sự cố quen thuộc trong vận hành hệ thống—báo lỗi hết tài nguyên mở file dù dung lượng đĩa còn dư, và xóa file log nhưng dung lượng trống không tăng—đều xuất phát từ cơ chế bảng quản lý nhiều tầng và các mức giới hạn khác nhau. Bài học này trình bày cấu trúc 3 tầng phía sau mỗi FD, cách quan sát chúng, và ranh giới giữa giới hạn từng tiến trình với giới hạn toàn hệ thống.

### File Descriptor (FD) và ba luồng chuẩn (Standard Streams)

- **File Descriptor**: Là số nguyên không âm (`0`, `1`, `2`,...) đại diện cho một tài nguyên I/O đang mở của tiến trình (file thường, thư mục, pipe, socket hoặc thiết bị `/dev`) qua `open(2)`. <!-- ev: C2.1 -->
- **Ba luồng chuẩn**: Theo chuẩn POSIX, tiến trình khởi tạo mặc định có FD `0` là **stdin** (đầu vào chuẩn), FD `1` là **stdout** (đầu ra chuẩn), và FD `2` là **stderr** (đầu ra lỗi chuẩn). <!-- ev: C2.2 --> *(Cú pháp chuyển hướng shell `>`, `2>&1` thuộc bài `3_1_2`.)*
- **Cấp phát FD nhỏ nhất**: Các syscall `open(2)`, `pipe(2)` hoặc `socket(2)` luôn gán số FD nguyên nhỏ nhất chưa dùng trong tiến trình; nếu đóng FD `2` rồi `open()`, file mới sẽ nhận lại FD `2`. <!-- ev: C2.3 -->

### Kiến trúc 3 tầng của Kernel (Three-Level Kernel Indirection)

Kernel Linux tách quản lý file đang mở thành 3 tầng (chi tiết VFS, dentry và inode xem bài [3_6_1 Virtual Filesystem, Inodes & Ext4 Layout](<./3_6_1 Virtual Filesystem Inodes and Ext4 Layout.md>)):

1. **Tầng 1 — Per-process FD Table (`files_struct`)**: Ánh xạ số FD riêng của tiến trình tới một con trỏ Tầng 2 và lưu cờ riêng của FD như `FD_CLOEXEC` (tự đóng FD khi gọi `execve(2)`, đặt qua `O_CLOEXEC` hoặc `fcntl(2)`). <!-- ev: C2.4 -->
2. **Tầng 2 — System-wide Open File Table (`struct file`)**: Lưu các *open file description* toàn hệ thống, chứa **vị trí đọc/ghi hiện tại (file offset)**, chế độ truy cập (`O_RDONLY`, `O_WRONLY`, `O_RDWR`) và cờ trạng thái (`O_APPEND`, `O_NONBLOCK`). <!-- ev: C2.5 -->
3. **Tầng 3 — VFS Inode (`struct inode`)**: Lưu metadata của file (quyền, kích thước, dấu thời gian, số hard link `i_nlink`, con trỏ data blocks/extents), tách biệt khỏi tên file. <!-- ev: C2.6 -->

Hệ quả trực tiếp của cấu trúc 3 tầng:

- **Chia sẻ `file offset` qua `dup2()` và `fork()`**: `dup(2)`/`dup2(2)` tạo FD mới trong cùng tiến trình trỏ vào **cùng open file description** ở Tầng 2; tương tự, `fork(2)` sao chép bảng FD sang tiến trình con nên cả cha và con trỏ vào **cùng open file description** (trong khi `FD_CLOEXEC` ở Tầng 1 độc lập). Vì `file offset` nằm ở Tầng 2, thao tác đọc/ghi từ một bên làm dịch chuyển vị trí cho cả hai bên. <!-- ev: C2.7 --> Ngược lại, hai lệnh `open(2)` độc lập trên cùng đường dẫn tạo ra **hai open file description riêng** với `file offset` tách rời dù trỏ về cùng một inode. <!-- ev: C2.8 -->
- **File đã xóa (`rm`) vẫn chiếm chỗ**: `rm` gọi `unlink(2)` để gỡ tên file và giảm `i_nlink` đi 1, nhưng kernel chỉ giải phóng inode và data blocks khi `i_nlink == 0` **và** toàn bộ open file description trỏ tới inode đó đã đóng. Do đó, log bị xóa khi daemon còn giữ FD mở vẫn tiếp tục chiếm đĩa cho tới khi đóng FD hoặc khởi động lại dịch vụ. <!-- ev: C2.9 -->

### Quan sát qua `/proc` và `lsof`

- **`/proc/[pid]/fd/`**: Chứa symlink theo số FD trỏ tới đường dẫn file (hoặc `pipe:[...]`, `socket:[...]`, `... (deleted)` nếu file đã bị `unlink` nhưng FD vẫn mở). <!-- ev: C2.10 -->
- **`/proc/[pid]/fdinfo/<fd>`**: Hiển thị thông tin Tầng 1/2 của FD gồm `pos:` (`file offset` hiện tại), `flags:` (cờ bát phân), và `mnt_id:`. <!-- ev: C2.11 -->
- **`/proc/[pid]/limits`**: Liệt kê giới hạn tài nguyên của tiến trình, gồm dòng `Max open files` (Soft Limit và Hard Limit của `RLIMIT_NOFILE`). <!-- ev: C2.12 -->
- **`lsof -p <PID>`**: Liệt kê file đang mở của PID với cột `FD` (kèm `r`/`w`/`u`), `TYPE` (`REG`, `DIR`, `IPv4`, `FIFO`, `unix`) và nhãn `(deleted)`. <!-- ev: C2.13 --> *(Điều tra nâng cao thuộc bài `3_9_5` và `3_9_10`.)*
- **`/proc/sys/fs/file-nr`**: Xuất 3 giá trị toàn hệ thống: số handle đã cấp phát, số handle rảnh trong pool (luôn là `0` từ kernel 2.6+ do `struct file` được giải phóng trực tiếp), và giới hạn `file-max`. <!-- ev: C2.14 -->

### Giới hạn cấp tiến trình (`RLIMIT_NOFILE`) vs toàn hệ thống (`fs.file-max`, `fs.nr_open`)

| Tham số / Phạm vi | Thiết lập & Kiểm tra | Cơ chế hoạt động | Lỗi khi chạm trần |
| :--- | :--- | :--- | :--- |
| **`RLIMIT_NOFILE`** (Cấp tiến trình) | `getrlimit(2)` / `prlimit(2)`; `ulimit -Sn` (soft), `ulimit -Hn` (hard) | Đặt giá trị lớn hơn 1 so với FD tối đa của một tiến trình; **Soft limit** là ngưỡng thực thi hiện hành (tự tăng tối đa bằng Hard), **Hard limit** là trần (chỉ `CAP_SYS_RESOURCE` tăng được). <!-- ev: C2.15 --> | `EMFILE` (*Too many open files*) <!-- ev: C2.20 --> |
| **Kế thừa & Cấu hình** | `ulimit -n`; `/etc/security/limits.conf`; systemd `LimitNOFILE=` | Tiến trình con kế thừa `RLIMIT_NOFILE` qua `fork(2)`/`execve(2)`. <!-- ev: C2.16 --> Shell đăng nhập đọc `limits.conf` qua PAM (`pam_limits.so`), còn **systemd service bỏ qua shell và `limits.conf`**, phải dùng `LimitNOFILE=` (hoặc `DefaultLimitNOFILE=` trong `/etc/systemd/system.conf`). <!-- ev: C2.17 --> | `EMFILE` <!-- ev: C2.20 --> |
| **`fs.nr_open`** (Trần kernel) | `/proc/sys/fs/nr_open` | Trần tuyệt đối của kernel cho `RLIMIT_NOFILE` (thường mặc định `1048576`); kể cả `root` hay `LimitNOFILE=` không thể vượt ngưỡng này nếu chưa tăng `fs.nr_open`. <!-- ev: C2.19 --> | `EPERM` <!-- ev: C2.19 --> |
| **`fs.file-max`** (Toàn hệ thống) | `/proc/sys/fs/file-max` | Tổng số open file description (`struct file`) tối đa mà kernel cấp phát cho **tất cả tiến trình cộng lại**. <!-- ev: C2.18 --> | `ENFILE` (*Too many open files in system*) <!-- ev: C2.21 --> |

Trên các distro systemd hiện đại (Ubuntu 22.04/24.04, RHEL 8/9), Hard limit mặc định của `RLIMIT_NOFILE` thường được nâng sẵn (`524288` hoặc `1048576` tùy phiên bản), nhưng Soft limit mặc định vẫn giữ ở `1024` để tương thích với các ứng dụng cũ dùng `select(2)` nếu chưa cấu hình `LimitNOFILE=`. <!-- ev: C2.15 C2.17 -->

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Hãy hình dung cơ chế quản lý file giống như **quầy gửi áo khoác tại một nhà hát**:

1. **Tầng 1 — Số vé riêng của từng khán giả**: Khi bạn gửi áo, nhân viên đưa vé số `3` (người bên cạnh cũng có thể cầm vé số `3` ở tập vé của họ, hoàn toàn độc lập). Ba số `0`, `1`, `2` là ba kênh mặc định phát sẵn cho mỗi khách khi vào rạp (kênh nghe, kênh nói, kênh báo sự cố).
2. **Tầng 2 — Cuống phiếu chung tại quầy**: Vé số `3` ánh xạ tới một cuống phiếu ở quầy ghi lại vị trí đọc/ghi hiện tại và quyền hạn xem/sửa. Nếu bạn nhân bản thêm vé số `4` hay dắt theo người con dùng chung cuống phiếu đó, hễ một người đánh dấu tiến độ trên cuống phiếu, người kia cũng thấy ngay vị trí mới.
3. **Tầng 3 — Chiếc áo thật trên móc (và hiệu ứng gỡ nhãn)**: Cuống phiếu trỏ tới chiếc áo khoác trên móc. Nếu nhân viên gỡ bỏ nhãn tên trên móc nhưng vẫn còn người cầm cuống phiếu hợp lệ, chiếc áo vẫn nằm lại trên giá cho tới khi tấm vé cuối cùng được trả lại.
4. **Giới hạn cá nhân vs giới hạn cả rạp**: Mỗi khách chỉ được giữ tối đa số vé theo hạng vé cá nhân (và không vượt quy định trần tối đa của rạp), nhưng dù bạn là khách VIP, nếu kho cuống phiếu toàn rạp đã hết sạch, bạn vẫn bị từ chối nhận thêm áo.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Sơ đồ kiến trúc 3 tầng bên dưới minh họa lý do cha và con chia sẻ con trỏ vị trí đọc/ghi, trong khi tiến trình mở mới độc lập lại tách rời hoàn toàn:

<!-- ev: C2.4 C2.5 C2.6 C2.7 C2.8 -->
```mermaid
flowchart LR
    subgraph P1["Cha (PID 1000) — Tầng 1"]
        P1_FD3["FD 3 [FD_CLOEXEC=0]"]
    end
    subgraph P2["Con sau fork() (PID 1001) — Tầng 1"]
        P2_FD3["FD 3 [FD_CLOEXEC=0]"]
    end
    subgraph P3["Tiến trình khác (PID 2000) — Tầng 1"]
        P3_FD3["FD 3 [open() mới]"]
    end
    subgraph OFT["Tầng 2: Open File Table (struct file)"]
        OFD_A["Description A<br/>offset=512 | O_RDWR"]
        OFD_B["Description B<br/>offset=0 | O_RDONLY"]
    end
    subgraph INO["Tầng 3: Inode"]
        INODE_X["Inode #48291<br/>/var/log/app.log | i_nlink=1"]
    end
    P1_FD3 --> OFD_A
    P2_FD3 --> OFD_A
    P3_FD3 --> OFD_B
    OFD_A --> INODE_X
    OFD_B --> INODE_X
```

Thứ tự kiểm tra giới hạn từ cấp tiến trình tới cấp toàn hệ thống khi yêu cầu mở tài nguyên mới:

<!-- ev: C2.15 C2.18 C2.20 C2.21 -->
```mermaid
flowchart TD
    REQ["open() / socket()"] --> CHK1{"FD đang mở < Soft RLIMIT_NOFILE?"}
    CHK1 -- "Không" --> ERR1["EMFILE (Too many open files)"]
    CHK1 -- "Có" --> CHK2{"Tổng struct file < fs.file-max?"}
    CHK2 -- "Không" --> ERR2["ENFILE (Too many open files in system)"]
    CHK2 -- "Có" --> OK["Cấp phát struct file + FD nhỏ nhất trống"]
```

---

## 4. Thực Hành (Hands-on)

Các thao tác quan sát áp dụng thống nhất trên **Debian/Ubuntu (22.04/24.04)** và **RHEL/Fedora (RHEL 9 / Fedora 40)** (cài `lsof` nếu thiếu bằng `apt install lsof` hoặc `dnf install lsof`). <!-- ev: C2.13 -->

### 4.1. Quan sát 3 tầng FD bằng `/proc` và `lsof` (Lệnh chỉ đọc)

Ta kiểm tra trực tiếp tiến trình shell hiện tại và bảng file hệ thống (kết quả minh họa — giá trị thực tế phụ thuộc vào máy của bạn):

<!-- ev: C2.10 C2.11 C2.12 -->
```bash
# 1. Liệt kê FD đang mở của shell hiện tại (0=stdin, 1=stdout, 2=stderr)
ls -l /proc/$$/fd/
# Kết quả minh họa (Illustrative output):
# lrwx------ 1 devops devops 64 Dec  5 10:00 0 -> /dev/pts/0
# lrwx------ 1 devops devops 64 Dec  5 10:00 1 -> /dev/pts/0
# lrwx------ 1 devops devops 64 Dec  5 10:00 2 -> /dev/pts/0

# 2. Đọc offset (pos) và cờ trạng thái (flags) tại Tầng 2
cat /proc/$$/fdinfo/0
# Kết quả minh họa: pos: 0 | flags: 0100002 | mnt_id: 24

# 3. Kiểm tra Soft / Hard limit của tiến trình hiện tại
grep "Max open files" /proc/$$/limits
# Kết quả minh họa:
# Max open files            1024                 1048576              files
```

Kiểm tra file đã bị xóa nhưng còn tiến trình giữ mở và thông số toàn kernel (kết quả minh họa):

<!-- ev: C2.13 C2.14 C2.18 C2.19 -->
```bash
# 4. Tìm file đã unlink nhưng còn FD mở; hoặc lọc theo một PID cụ thể
sudo lsof +L1
# Kết quả minh họa:
# app     2410 app    4w   REG  253,1 524288000     0 131078 /var/log/app.log (deleted)
sudo lsof -p 2410

# 5. Đọc bộ đếm bảng open file toàn hệ thống (<đã_cấp_phát> <rảnh> <file-max>) và trần nr_open
cat /proc/sys/fs/file-nr
# Kết quả minh họa: 3840    0       9223372036854775807
cat /proc/sys/fs/file-max
cat /proc/sys/fs/nr_open   # Kết quả minh họa: 1048576
```

### 4.2. Minh họa C: Chia sẻ vị trí đọc/ghi sau `fork()` vs hai lần `open()` độc lập

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C2.7 C2.8 -->
```c
#include <fcntl.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int fd_shared = open("demo_shared.txt", O_CREAT | O_WRONLY | O_TRUNC, 0644);
    if (fd_shared < 0) return 1;
    if (fork() == 0) {
        write(fd_shared, "CHILD-", 6); /* Đẩy offset chung từ 0 lên 6 */
        _exit(0);
    }
    wait(NULL);
    write(fd_shared, "PARENT\n", 7);   /* Ghi nối tiếp tại offset 6 -> "CHILD-PARENT\n" */
    close(fd_shared);

    int fd_a = open("demo_separate.txt", O_CREAT | O_WRONLY | O_TRUNC, 0644);
    int fd_b = open("demo_separate.txt", O_WRONLY);
    write(fd_a, "AAAA", 4);            /* fd_a offset = 4; fd_b offset vẫn = 0 */
    write(fd_b, "BB", 2);              /* Ghi đè 2 byte đầu -> "BBAA" */
    close(fd_a); close(fd_b);
    return 0;
}
```

### 4.3. Điều chỉnh `RLIMIT_NOFILE` và `sysctl` trên lab VM

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)

<!-- ev: C2.16 C2.17 C2.19 -->
```bash
# 1. Đổi Soft Limit cho shell hiện tại và tiến trình con (không vượt Hard Limit)
ulimit -Sn ; ulimit -Hn
ulimit -Sn 65536

# 2. Cấu hình cho systemd service (nginx) qua drop-in override (tránh sửa file vendor)
sudo mkdir -p /etc/systemd/system/nginx.service.d
printf "[Service]\nLimitNOFILE=65536\n" | sudo tee /etc/systemd/system/nginx.service.d/limits.conf
sudo systemctl daemon-reload && sudo systemctl restart nginx
grep "Max open files" /proc/$(pgrep -o nginx)/limits

# 3. Cấu hình cố định cho phiên đăng nhập tương tác (PAM limits.d) và tăng trần kernel fs.nr_open
printf "devops soft nofile 65536\ndevops hard nofile 65536\n" | sudo tee /etc/security/limits.d/90-devops-nofile.conf
printf "fs.nr_open = 2097152\n" | sudo tee /etc/sysctl.d/99-fd-limits.conf
sudo sysctl --system
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

1. **Hiểu lầm "`ulimit -n` là giới hạn theo shell / áp dụng cho mọi dịch vụ"**: Nhiều tài liệu gọi tắt `ulimit -n` là "per-shell limit", nhưng thực chất `RLIMIT_NOFILE` là giới hạn **cấp tiến trình** (`getrlimit(2)`), được kế thừa xuống tiến trình con qua `fork(2)`/`execve(2)`. <!-- ev: C2.15 C2.16 --> Đặt `ulimit -n` trong `~/.bashrc` hay `/etc/security/limits.conf` chỉ tác động tới shell/phiên đăng nhập qua PAM; **các systemd service bỏ qua shell và `limits.conf`**, nên phải cấu hình bằng `LimitNOFILE=` trong unit `[Service]`. <!-- ev: C2.17 -->
2. **Xóa file log đang mở bằng `rm` khiến ổ đĩa đầy ngầm**: Lệnh `rm` (`unlink(2)`) gỡ tên file nhưng không giải phóng dung lượng đĩa chừng nào daemon còn giữ FD mở tới inode đó. <!-- ev: C2.9 --> Thay vì `rm`, hãy dùng `logrotate` gửi `SIGHUP`/`SIGUSR1` (hoặc `copytruncate`), hoặc làm rỗng file bằng `truncate -s 0 /var/log/app.log` để giữ nguyên inode mà giải phóng block ngay. <!-- ev: C2.9 -->
3. **Đặt `LimitNOFILE=` vượt trần `fs.nr_open`**: Nếu đặt `LimitNOFILE=` lớn hơn giá trị `/proc/sys/fs/nr_open` (mặc định thường là `1048576`), kernel từ chối thiết lập mức vượt trần (`EPERM`); luôn nâng `fs.nr_open` qua `/etc/sysctl.d/` trước. <!-- ev: C2.19 -->
4. **Phân biệt `EMFILE` với `ENFILE` và phòng rò rỉ FD qua `O_CLOEXEC`**: Gặp `EMFILE` (*Too many open files*) hãy kiểm tra `/proc/<pid>/limits` và `/proc/<pid>/fd/` để xác định thiếu `LimitNOFILE=` hay ứng dụng bị rò rỉ FD <!-- ev: C2.12 C2.20 -->; gặp `ENFILE` hãy kiểm tra `/proc/sys/fs/file-nr` vì toàn hệ thống đã chạm `fs.file-max` <!-- ev: C2.14 C2.18 C2.21 -->. Khi tiến trình cha `fork()` + `execve()`, luôn bật `O_CLOEXEC` (`FD_CLOEXEC`) để tránh rò rỉ FD nhạy cảm sang tiến trình con. <!-- ev: C2.4 C2.7 -->

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1 (English Interview Question):**
*Your Nginx service on Ubuntu 24.04 is failing under load with `EMFILE: Too many open files`. You SSH into the server, run `ulimit -n`, and see `65536`, and `/etc/security/limits.conf` has `* soft nofile 65536`. Why is Nginx still hitting a 1024 FD limit, how do you verify the running worker's limit, and how do you fix it?*

<details>
<summary>Đáp án</summary>

1. **Nguyên nhân**: `ulimit -n` và `/etc/security/limits.conf` (PAM `pam_limits.so`) chỉ áp dụng cho phiên shell/login tương tác; Nginx do `systemd` khởi chạy nên bỏ qua `limits.conf` và dùng Soft Limit mặc định (`1024`). <!-- ev: C2.17 -->
2. **Xác minh**: Chạy `grep "Max open files" /proc/$(pgrep -o nginx)/limits`. <!-- ev: C2.12 -->
3. **Khắc phục**: Tạo drop-in `/etc/systemd/system/nginx.service.d/limits.conf` với `[Service]` và `LimitNOFILE=65536` (đảm bảo `<= fs.nr_open`), rồi `systemctl daemon-reload && systemctl restart nginx`. <!-- ev: C2.17 C2.19 -->

</details>

**Câu 2 (Tình huống thực tế — `df` vs `du`):**
Trên máy chủ production, `df -h /var` báo đầy 98%, nhưng `du -sh /var/*` chỉ tổng hợp được 40%. Dựa vào kiến trúc 3 tầng của kernel, giải thích nguyên nhân và nêu lệnh kiểm tra.

<details>
<summary>Đáp án</summary>

1. **Nguyên nhân**: Một tiến trình đang giữ FD mở tới file lớn đã bị xóa tên bằng `rm` (`unlink(2)`). Khi `i_nlink` về `0`, `du` không còn thấy file trong thư mục, nhưng kernel chưa giải phóng inode và data blocks vì open file description ở Tầng 2 vẫn còn mở (`df` vẫn tính dung lượng). <!-- ev: C2.9 -->
2. **Kiểm tra**: Chạy `sudo lsof +L1` hoặc tìm `(deleted)` trong `/proc/*/fd/` để xác định PID và số FD đang giữ file. <!-- ev: C2.10 C2.13 -->

</details>

**Câu 3 (Tình huống kiến trúc — `fork()` và `file offset`):**
Tiến trình cha mở file log (không có `O_APPEND`), ghi 100 byte rồi `fork()`. Tiến trình con ghi tiếp 50 byte vào cùng FD đó. Dữ liệu của con ghi tại offset 100 hay ghi đè tại 0? Nếu con tự gọi `open()` lại file đó thì sao?

<details>
<summary>Đáp án</summary>

1. **Ghi tại offset 100**: Cha và con sau `fork()` dùng chung một open file description ở Tầng 2 nơi lưu `file offset`, nên 100 byte của cha đã đẩy offset chung lên `100`. <!-- ev: C2.5 C2.7 -->
2. **Nếu con gọi `open()` mới**: Hệ thống tạo open file description mới ở Tầng 2 với `file offset = 0`, nên con sẽ ghi đè từ đầu file. <!-- ev: C2.8 -->

</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [open(2) — Linux manual page](https://man7.org/linux/man-pages/man2/open.2.html) — Mô tả cơ chế cấp phát FD nhỏ nhất, cờ `O_CLOEXEC`, open file description và các mã lỗi `EMFILE` / `ENFILE`.
- [dup(2) — Linux manual page](https://man7.org/linux/man-pages/man2/dup.2.html) — Giải thích chi tiết việc chia sẻ open file description (`file offset`, status flags) và sự độc lập của `FD_CLOEXEC`.
- [getrlimit(2) — Linux manual page](https://man7.org/linux/man-pages/man2/getrlimit.2.html) — Tài liệu chuẩn về `RLIMIT_NOFILE`, soft/hard limit, kế thừa qua `fork()`/`execve()` và trần `/proc/sys/fs/nr_open`.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Đặc tả `/proc/[pid]/fd/`, `/proc/[pid]/fdinfo/`, `/proc/[pid]/limits` và `/proc/sys/fs/file-nr`.
- [The `/proc` Filesystem — The Linux Kernel Documentation](https://docs.kernel.org/filesystems/proc.html) — Tài liệu chính thức từ Linux Kernel về `file-nr`, `file-max` và thông số quản trị hệ thống file.
- [systemd.exec(5) — Execution environment configuration](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — Đặc tả `LimitNOFILE=` cho các systemd service unit.
- [Standard I/O Streams (`stdin`, `stdout`, `stderr`) — POSIX.1-2017](https://pubs.opengroup.org/onlinepubs/9699919799/functions/stdin.html) — Quy ước chuẩn POSIX về ba luồng vào/ra mặc định (`0`, `1`, `2`).
