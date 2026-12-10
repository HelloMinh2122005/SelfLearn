# 6_1_4_1 How Linux Manages Files

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_1 Container Fundamentals
> **Chủ đề**: Bài đọc thêm cho [6_1_4](<./6_1_4 Images Layers and Overlay Filesystem.md>): filesystem là gì, inode, thư mục, hard link/symlink, mount và mount namespace. Đây là nền tảng để hiểu câu "mỗi layer là một tập thay đổi filesystem".
> **Trạng thái**: Draft (09-12-2026; bổ sung cùng ngày: mục 1.6 cùng/khác mount, mục 1.8 mount point 1.8.1–1.8.7, demo 4.6–4.9). Mọi output trong mục 4 đã chạy trên máy người học (Fedora, `/` là btrfs, `/tmp` là tmpfs); chưa qua verifier.
> **Bài chính**: [6_1_4 Images Layers and Overlay Filesystem](<./6_1_4 Images Layers and Overlay Filesystem.md>) · **Liên quan**: [6_1_2 Linux Namespaces](<./6_1_2 Linux Namespaces for Containers.md>)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

### 1.1 Filesystem Giải Quyết Bài Toán Gì

Ổ đĩa chỉ là một dãy rất dài các **khối byte đánh số**, và nó không biết "file", "thư mục" hay "tên" là gì. **Filesystem** là lớp phần mềm trong kernel biến dãy khối vô danh đó thành thứ con người dùng được. Nó trả lời bốn câu hỏi:

1. File nào nằm ở những khối nào? (phân bổ dữ liệu)
2. File tên gì, nằm trong thư mục nào? (đặt tên, phân cấp)
3. Ai được đọc/ghi, sửa lúc nào? (metadata, quyền)
4. Khối nào còn trống? (quản lý chỗ trống)

### 1.2 Ba Thành Phần Của Một File: Dữ Liệu, Inode, Tên

| Thành phần | Là gì |
|---|---|
| **Dữ liệu** | Nội dung thật, nằm trong các khối trên đĩa (hoặc RAM với tmpfs) |
| **Inode** | "Hồ sơ" của file: loại, quyền, chủ sở hữu, cỡ, thời gian, số link, vị trí các khối dữ liệu. Mỗi inode có một số định danh |
| **Tên** (directory entry) | Một dòng trong thư mục cha: "tên này → inode số này" |

Inode **có** loại, quyền, UID/GID, cỡ, thời gian, số link và vị trí khối dữ liệu. Inode **không có** tên file và đường dẫn.

Điểm mấu chốt: **tên file không nằm trong inode.** Tên chỉ tồn tại trong bảng của thư mục cha.

### 1.3 Thư Mục Thực Chất Là Gì

Thư mục **cũng là một inode** (loại `directory`), nhưng nội dung của nó là **bảng tra cứu tên → số inode**. Có hai dòng đặc biệt:
- `.` trỏ về chính thư mục đó.
- `..` trỏ về thư mục cha.

### 1.4 Kernel Tra Một Đường Dẫn Thế Nào

Với `cat docs/todo.txt`, kernel đi **từng thành phần** của đường dẫn: mở thư mục hiện tại, tra `docs` ra số inode, mở inode đó (là thư mục), tra `todo.txt` ra số inode, kiểm tra quyền, rồi đọc khối dữ liệu. Mỗi dấu `/` là một lần "mở thư mục, tra bảng".

### 1.5 Hard Link, Symlink Và `rm`

- **Hard link** là thêm **một tên nữa** trỏ tới **cùng inode**. Số link của inode tăng lên.
- **Symlink** là một **file riêng** (inode riêng) chỉ chứa *đường dẫn dạng văn bản* tới tên khác.
- **`rm` gỡ một tên** (syscall `unlink`). Dữ liệu chỉ được giải phóng khi số link về 0 **và** không còn process nào đang mở file.

### 1.6 `mv`: Cùng Mount Point Và Khác Mount Point

- **Cùng mount point:** `mv` chỉ sửa bảng của thư mục (xoá dòng cũ, thêm dòng mới). Inode và dữ liệu giữ nguyên, nên chạy gần như tức thì dù file lớn.
- **Khác mount point:** `rename(2)` trả lỗi `EXDEV` ("Invalid cross-device link"). Khi đó `mv` tự chuyển sang **copy dữ liệu rồi xoá bản cũ**, và file ở đích là **inode mới**.

Ranh giới thật là **mount point**, không phải ổ đĩa hay loại filesystem. `rename(2)` không chạy qua hai mount point khác nhau, *kể cả khi cùng một filesystem được mount ở cả hai chỗ* (xem bind mount, mục 1.8.5).

Áp vào máy người học:

| `mv` từ → tới | Kết quả | Vì sao |
|---|---|---|
| `~/a` → `~/Downloads/b` | Rename nhanh | Cùng mount `/home` |
| `/var/x` → `/etc/x` | Rename nhanh | Cùng mount `/` |
| `/tmp/x` → `~/x` | Copy + xoá | tmpfs (RAM) sang btrfs (SSD) |
| `/tmp/x` → `/dev/shm/x` | Copy + xoá | Cùng *loại* tmpfs nhưng hai mount riêng |
| `/var/x` → `~/x` | Copy + xoá | **Cùng phân vùng** `nvme0n1p5`, nhưng hai mount (hai subvolume btrfs `root` và `home`) |

**Cách kiểm tra:** `findmnt -T <nguồn>` và `findmnt -T <đích>` (với đích chưa tồn tại thì kiểm tra thư mục cha). Cột `TARGET` giống nhau thì rename được.

> Lưu ý: so `stat -c %d` (`st_dev`) cho biết có **cùng filesystem** hay không, nhưng **chưa đủ** để biết rename được. Demo 4.8 cho thấy bind mount có `st_dev` giống nhau mà rename vẫn lỗi `EXDEV`.

### 1.7 Inode Có Giới Hạn Không

- **ext4:** số inode cố định từ lúc tạo filesystem. Có thể **hết inode** dù còn dung lượng (do có hàng triệu file nhỏ). Kiểm tra bằng `df -i`.
- **btrfs:** trên máy người học, `df -i /` ra `0/0/0`. *Cách hiểu của bài này (chưa đối chiếu tài liệu btrfs):* btrfs cấp inode động nên không có tổng số cố định để báo.

### 1.8 Một Cây `/` Duy Nhất Và Mount Point

#### 1.8.1 Mount Point Là Gì

Linux có **một cây thư mục duy nhất** bắt đầu từ `/`; không có ổ `C:`, `D:` như Windows. Mỗi filesystem muốn dùng được phải được **mount** (gắn) vào một thư mục có sẵn trong cây. Thư mục đó gọi là **mount point**.

Sau khi mount, mọi đường dẫn đi qua mount point được kernel chuyển sang **gốc của filesystem mới**. Ví dụ `/tmp` là mount point: `/tmp/x` không nằm trên SSD mà nằm trong tmpfs (RAM).

- "Filesystem" không nhất thiết nằm trên đĩa: **tmpfs** nằm trong RAM, **proc** do kernel sinh nội dung khi đọc.
- Lớp **VFS** (Virtual File System) trong kernel cho mọi loại filesystem cùng một giao diện `open/read/write`. Nhờ vậy chương trình không cần biết file nằm ở loại filesystem nào.

#### 1.8.2 Bảng Mount: Xem Ai Gắn Ở Đâu

Kernel giữ một **bảng mount** cho mỗi mount namespace. Có hai cách xem:

- `findmnt`: in dạng cây, dễ đọc. `findmnt -T <đường dẫn>` cho biết đường dẫn đó thuộc mount nào.
- `/proc/self/mountinfo`: dữ liệu gốc mà `findmnt` đọc. Một dòng thật trên máy người học:

```text
1122 797 0:48 / /tmp rw,nosuid,nodev - tmpfs tmpfs rw,seclabel,...
```

| Trường | Giá trị | Ý nghĩa |
|---|---|---|
| 1 | `1122` | Mã của mount này |
| 2 | `797` | Mã của mount cha (mount chứa mount point `/tmp`) |
| 3 | `0:48` | Mã thiết bị `major:minor`; khớp `st_dev=48` của `/tmp` |
| 4 | `/` | Thư mục nào **bên trong filesystem** được đem ra làm gốc của mount (bind mount sẽ khác `/`, xem 1.8.4) |
| 5 | `/tmp` | **Mount point** |
| 6 | `rw,nosuid,nodev` | Tuỳ chọn của mount |
| sau `-` | `tmpfs tmpfs rw,...` | Loại filesystem, nguồn, tuỳ chọn của filesystem |

Mount có **cha con**: `/tmp` là con của mount `/`. Vì vậy bảng mount cũng là một cây (`findmnt` vẽ ra đúng cây đó).

#### 1.8.3 Mount Che Nội Dung Cũ, Và Có Thể Chồng Nhiều Lớp

- Mount **che** nội dung cũ của mount point chứ không xoá. `umount` xong thì nội dung cũ hiện lại.
- Có thể **mount nhiều lần lên cùng một mount point**. Chỉ lớp trên cùng hiện ra; `umount` gỡ từng lớp từ trên xuống (demo 4.7).
- Mount point **không cần rỗng**, nhưng file cũ ở đó sẽ không truy cập được qua đường dẫn này cho tới khi `umount`.

#### 1.8.4 Bind Mount: Một Thư Mục Hiện Ra Ở Hai Chỗ

`mount --bind <nguồn> <đích>` không gắn filesystem mới, mà làm cho **một thư mục đã có** hiện ra thêm ở chỗ khác. Hai đường dẫn cùng trỏ tới **cùng inode, cùng dữ liệu**: sửa ở chỗ này thấy ngay ở chỗ kia (demo 4.6).

Trong `mountinfo`, bind mount có trường 4 (root) là **thư mục nguồn** thay vì `/`. `findmnt` hiện thành `tmpfs[/đường/dẫn/nguồn]`.

Bind mount là cơ chế nền của `docker run -v /host/dir:/container/dir` (Docker gọi là *bind mount*).

#### 1.8.5 Mount Point Là Ranh Giới

Mỗi mount point là một **ranh giới** mà một số thao tác không vượt qua được:

| Thao tác qua hai mount point khác nhau | Kết quả |
|---|---|
| `rename(2)` (bên trong `mv`) | Lỗi `EXDEV`. `mv` tự chuyển sang copy + xoá, ra inode mới |
| `link(2)` (hard link, `ln`) | Lỗi `EXDEV`. Không tạo được hard link qua mount |
| Symlink (`ln -s`) | **Được**, vì symlink chỉ chứa đường dẫn dạng văn bản |

Điều này đúng **kể cả khi hai mount point cùng một filesystem** (bind mount): demo 4.8 có `st_dev` giống nhau mà `rename` và `link` vẫn lỗi `EXDEV`.

#### 1.8.6 `umount` Và Lỗi "target is busy"

Không gỡ được mount khi nó **đang được dùng**: có process đang đứng trong thư mục đó (`cd` vào), đang mở file trong đó, hoặc có mount khác gắn bên dưới. Khi đó `umount` báo `target is busy` (demo 4.9). Rời khỏi thư mục hoặc đóng file rồi `umount` lại.

#### 1.8.7 Mount Point Trong Container

Filesystem của container là một **cây mount riêng** (mount namespace, mục 1.9):

- `/` của container là một **overlay mount** ghép từ các layer image (bài [6_1_4](<./6_1_4 Images Layers and Overlay Filesystem.md>)).
- `/proc`, `/dev`, `/sys` là các mount riêng do runtime gắn vào.
- **Mỗi volume hoặc bind mount** (`-v`) là **một mount point riêng** trong container. Do đó, mọi điều ở 1.8.3 (che nội dung cũ) và 1.8.5 (ranh giới `EXDEV`) đều áp dụng: `mv` từ `/` của container sang volume là copy chứ không rename.

### 1.9 Mount Namespace

Mỗi **mount namespace** có **danh sách mount riêng** (`CLONE_NEWNS`, xem [6_1_2](<./6_1_2 Linux Namespaces for Containers.md>)). Mount trong một namespace không hiện ra ở namespace khác, nên cùng một đường dẫn có thể dẫn tới filesystem khác nhau tuỳ process ở namespace nào.

### 1.10 Nối Về Bài Chính

- Filesystem là **cây (tên → inode → dữ liệu)**, nên "một tập thay đổi filesystem" là danh sách các file/thư mục được **thêm, thay thế hoặc xoá** (xoá được đánh dấu bằng whiteout) trong cây đó.
- Container nhìn thấy filesystem như sau: **mount namespace** cho nó danh sách mount riêng, runtime **mount overlayfs làm `/`** (ghép từ các layer), rồi mount thêm `/proc`, `/dev` và các volume.

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

- **Thư viện:** kệ sách đánh số là ổ đĩa, cuốn sách là dữ liệu, **phiếu mục lục** là inode (số trang, ngày nhập, quyền mượn, vị trí kệ). **Nhãn trong ngăn tủ phân loại** là tên ("Tiểu thuyết / Truyện Kiều → phiếu 10459"). Hai nhãn chỉ cùng một phiếu là hard link. Gỡ một nhãn không mất sách; sách chỉ bị thanh lý khi không còn nhãn nào.
- **Danh bạ điện thoại:** thư mục là danh bạ, inode là hồ sơ một người. Đổi tên trong danh bạ (`mv` cùng filesystem) không làm người đó chuyển nhà.
- **Toà nhà nhiều tầng:** cây `/` là toà nhà có hành lang chung. Mỗi tầng do một nhà thầu khác xây (SSD, RAM, kernel), nhưng người đi lại chỉ thấy cầu thang liền mạch. Mount là **lắp một tầng vào một cửa có sẵn**. Mount namespace là **mỗi khách thuê có bản sơ đồ toà nhà riêng**: cùng cửa số 5, khách A thấy phòng tập, khách B thấy kho.
- **Tấm thảm:** mount giống trải thảm lên sàn. Sàn cũ bị che chứ không mất; cuộn thảm lên (`umount`) thì sàn hiện lại. Trải nhiều tấm chồng lên nhau thì chỉ thấy tấm trên cùng, và phải cuộn từng tấm một.
- **Bind mount là cửa sổ thứ hai nhìn vào cùng một căn phòng:** đứng ở cửa sổ nào cũng thấy cùng đồ đạc, dời cái ghế thì cả hai cửa sổ đều thấy.
- **Mount point là biên giới giữa hai công ty:** chuyển phòng trong cùng công ty chỉ cần sửa sổ (rename). Sang công ty khác, kể cả công ty "anh em" dùng chung toà nhà (bind mount, subvolume), thì phải làm hồ sơ mới và chuyển giấy tờ (copy, inode mới).
- **"target is busy":** không tháo được tấm thảm khi đang có người đứng trên nó.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Tên, inode và dữ liệu:

```mermaid
flowchart LR
    subgraph DIR["Thư mục (bảng tên → inode)"]
        N1["a.txt → 10459"]
        N2["b.txt → 10459"]
        N3["c.txt → 10460"]
    end
    N1 --> I["Inode 10459<br/>cỡ=6, quyền, thời gian,<br/>link=2, vị trí khối"]
    N2 --> I
    N3 --> S["Inode 10460 (symlink)<br/>nội dung: 'a.txt'"]
    I --> D["Khối dữ liệu<br/>'hello\n'"]
    S -. "theo tên" .-> N1
```

Tra đường dẫn `docs/todo.txt`:

```mermaid
flowchart LR
    P["docs/todo.txt"] --> D1["Thư mục hiện tại:<br/>'docs' → inode 10476"]
    D1 --> D2["Inode 10476 (thư mục):<br/>'todo.txt' → inode 10478"]
    D2 --> I["Inode 10478:<br/>kiểm tra quyền, lấy vị trí khối"]
    I --> B["Đọc dữ liệu"]
```

Cây `/` trên máy người học, ghép từ nhiều filesystem:

```mermaid
flowchart TB
    R["/ (btrfs, SSD /dev/nvme0n1p5)"]
    R --> T["/tmp (tmpfs, RAM)"]
    R --> S["/dev/shm (tmpfs)"]
    R --> RUN["/run (tmpfs)"]
    R --> P["/proc (proc, kernel sinh nội dung)"]
```

Ranh giới mount point khi `mv` (mục 1.6, 1.8.5):

```mermaid
flowchart LR
    subgraph M1["Mount /home (btrfs, subvolume home)"]
        A["~/a.txt<br/>inode 100"] -- "mv trong cùng mount:<br/>rename, inode giữ 100" --> B["~/Downloads/a.txt<br/>inode 100"]
    end
    subgraph M2["Mount /tmp (tmpfs)"]
        C["/tmp/a.txt<br/>inode 200 (MỚI)"]
    end
    B -- "mv qua mount point:<br/>rename lỗi EXDEV<br/>→ copy + xoá" --> C
```

Mount chồng và bind mount (mục 1.8.3, 1.8.4):

```mermaid
flowchart TB
    subgraph STACK["Mount chồng lên stack/"]
        direction TB
        T2["tmpfs t2: lop2.txt  ← đang hiện"]
        T1["tmpfs t1: lop1.txt  (bị che)"]
        D0["thư mục gốc: day.txt (bị che)"]
        T2 --- T1 --- D0
    end
    subgraph BIND["Bind mount"]
        S["src/"] -- "mount --bind" --> DST["dst/"]
        S --> I["cùng inode 10508"]
        DST --> I
    end
```

---

## 4. Code Mẫu Trực Quan Hoặc Dòng Lệnh Thực Chiến (Runnable Sample Code / CLI)

Mọi lệnh chạy trong thư mục tạm và tự dọn dẹp. Phần mount dùng `unshare -Urm` (user + mount namespace), nên **không cần root và không ảnh hưởng host**. Output bên dưới là kết quả thật trên máy người học ngày 09-12-2026. Số inode trên máy bạn sẽ khác.

### 4.1 Các Filesystem Đang Mount

```bash
findmnt -o TARGET,SOURCE,FSTYPE -t ext4,xfs,btrfs,tmpfs,vfat | head -8
# /          /dev/nvme0n1p5[/root] btrfs
# ├─/dev/shm tmpfs                 tmpfs
# ├─/run     tmpfs                 tmpfs
# ...
findmnt -o TARGET,FSTYPE -T /tmp     # /tmp tmpfs
```

### 4.2 Tên, Inode, Hard Link, Symlink, `rm`

```bash
w=$(mktemp -d); cd "$w"
printf 'hello\n' > a.txt
ln a.txt b.txt          # hard link: thêm tên, cùng inode
ln -s a.txt c.txt       # symlink: inode riêng, chứa đường dẫn
ls -li a.txt b.txt c.txt
# 10459 -rw-r--r--. 2 ... a.txt          <- số link = 2
# 10459 -rw-r--r--. 2 ... b.txt          <- CÙNG inode
# 10460 lrwxrwxrwx. 1 ... c.txt -> a.txt <- inode khác
rm a.txt; cat b.txt; stat -c 'inode=%i số-link=%h' b.txt
# hello
# inode=10459 số-link=1                  <- dữ liệu còn, chỉ mất một tên
cd / && rm -rf "$w"
```

### 4.3 Thư Mục Là Bảng Tên → Inode; `mv` Không Đổi Inode

```bash
w=$(mktemp -d); cd "$w"
mkdir docs; printf 'x\n' > docs/note.txt; printf 'y\n' > docs/todo.txt
ls -ia docs
# 10476 .   10475 ..   10477 note.txt   10478 todo.txt
stat -c '%n inode=%i' docs/note.txt; mv docs/note.txt docs/ghichu.txt; stat -c '%n inode=%i' docs/ghichu.txt
# docs/note.txt inode=10477
# docs/ghichu.txt inode=10477            <- inode không đổi
cd / && rm -rf "$w"
```

### 4.4 Số Inode

```bash
df -i /
# Trên btrfs của người học: tổng=0 đã dùng=0 còn=0 (xem mục 1.7)
# Trên ext4 sẽ thấy tổng số inode cố định
```

### 4.5 Mount Che Nội Dung Cũ, Và Chỉ Có Hiệu Lực Trong Mount Namespace

```bash
w=$(mktemp -d); cd "$w"
mkdir docs; printf 'y\n' > docs/todo.txt
unshare -Urm sh -c '
  echo "[trước mount]"; ls docs
  mount -t tmpfs tmpfs docs
  echo "[sau mount tmpfs]"; ls docs          # trống: file cũ bị CHE
  findmnt -o TARGET,FSTYPE -T docs | tail -1 # .../docs tmpfs
  umount docs
  echo "[sau umount]"; ls docs'              # todo.txt hiện lại
echo "[ngoài namespace]"; ls docs            # todo.txt: host không thấy mount
cd / && rm -rf "$w"
```

> Các demo 4.6–4.9 đều chạy **bên trong** `unshare -Urm sh -c '...'` trong một thư mục tạm có sẵn `src/`, `dst/`, `stack/` (giống khung của 4.5). Dưới đây chỉ ghi phần lệnh bên trong cho gọn.

### 4.6 Đọc Bảng Mount Và Bind Mount

```bash
grep " /tmp " /proc/self/mountinfo | head -1
# 1122 797 0:48 / /tmp rw,nosuid,nodev - tmpfs tmpfs rw,seclabel,...

printf 'goc\n' > src/a.txt
mount --bind src dst
ls -i src/a.txt dst/a.txt
# 10508 dst/a.txt
# 10508 src/a.txt                          <- cùng inode
echo "sua tu dst" >> dst/a.txt; cat src/a.txt
# goc
# sua tu dst                               <- sửa ở dst, thấy ở src
findmnt -n -o TARGET,SOURCE,FSTYPE -T dst
# /tmp/tmp.XXXX/dst tmpfs[/tmp.XXXX/src] tmpfs   <- [..] là thư mục nguồn
```

### 4.7 Mount Chồng Nhiều Lớp

```bash
printf 'nen\n' > stack/day.txt;     ls stack   # day.txt
mount -t tmpfs t1 stack; echo L1 > stack/lop1.txt; ls stack   # lop1.txt
mount -t tmpfs t2 stack; echo L2 > stack/lop2.txt; ls stack   # lop2.txt
findmnt -n -o TARGET,SOURCE -T stack
# .../stack t1
# .../stack t2                             <- hai mount cùng một mount point
umount stack; ls stack                     # lop1.txt  (gỡ lớp trên cùng)
umount stack; ls stack                     # day.txt   (về lại nội dung gốc)
```

### 4.8 Ranh Giới Mount Point: Cùng Filesystem Vẫn `EXDEV`

```bash
printf 'goc\n' > src/a.txt
mount --bind src dst
stat -c %d src dst                         # 48 48  <- cùng filesystem
python3 -I -c '
import os
for name, f in (("rename", os.rename), ("link", os.link)):
    try: f("src/a.txt", "dst/x.txt"); print(name, "OK")
    except OSError as e: print(name, "src -> dst:", e.strerror)
os.rename("src/a.txt", "src/a2.txt"); print("rename src -> src: OK")'
# rename src -> dst: Invalid cross-device link
# link src -> dst: Invalid cross-device link
# rename src -> src: OK                    <- cùng mount point thì được
stat -c %i src/a2.txt; mv src/a2.txt dst/b.txt; stat -c %i dst/b.txt
# 10516
# 10517                                    <- mv tự copy + xoá: inode mới
```

Cùng cảnh đó giữa `/tmp` (tmpfs) và `~/.cache` (btrfs), với file 50 MB:

```text
rename trong /tmp     : OK, inode 10501 giữ nguyên (0.01 ms)
rename /tmp -> ~/.cache: [Errno 18] Invalid cross-device link
mv /tmp -> ~/.cache   : xong, inode 9511288 (15 ms, phải copy 50 MB)
```

### 4.9 `umount` Khi Đang Có Người Dùng

```bash
mount -t tmpfs t3 stack
cd stack; umount "$PWD"                    # umount: .../stack: target is busy.
cd /;     umount /đường/dẫn/tới/stack      # OK
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

### 5.1 Cạm Bẫy: Xoá File Log Mà `df` Vẫn Báo Đầy
- **Bản chất:** `rm` chỉ gỡ tên; process còn mở file thì dữ liệu chưa được giải phóng (mục 1.5).
- **Thực tiễn:** khởi động lại hoặc báo cho process mở lại file log (log rotation), thay vì chỉ `rm`.

### 5.2 Cạm Bẫy: Ổ Còn Trống Nhưng Không Tạo Được File
- **Bản chất:** trên filesystem có số inode cố định (ext4), hàng triệu file nhỏ có thể dùng hết inode (mục 1.7).
- **Thực tiễn:** kiểm tra `df -i` song song với `df -h`.

### 5.3 Cạm Bẫy: `mv` Qua Mount Point Chậm Bất Ngờ
- **Bản chất:** khác mount point thì `rename` lỗi `EXDEV`, `mv` phải copy rồi xoá (mục 1.6, 1.8.5). Điều này đúng cả với hai thư mục trên **cùng ổ đĩa, cùng phân vùng** nếu chúng là hai mount (ví dụ `/` và `/home` trên Fedora dùng btrfs subvolume).
- **Thực tiễn:** với file lớn, so `findmnt -T <nguồn>` và `findmnt -T <đích>`; cột `TARGET` giống nhau thì mới là rename nhanh.

### 5.4 Cạm Bẫy: Mount Đè Lên Thư Mục Có Dữ Liệu Rồi Tưởng Mất
- **Bản chất:** mount chỉ che, không xoá (mục 1.8.3). Điều này cũng đúng khi mount volume vào một thư mục đã có file trong container.
- **Thực tiễn:** `umount` (hoặc gỡ volume) để thấy lại dữ liệu cũ; kiểm tra bằng `findmnt -T`.

### 5.5 Cạm Bẫy: "Ghi File Tạm Rồi Rename" Hỏng Khi File Tạm Ở Mount Khác
- **Bản chất:** nhiều ứng dụng ghi an toàn bằng cách ghi vào file tạm rồi `rename` đè lên file chính. Nếu file tạm ở `/tmp` còn file chính ở một volume, `rename` lỗi `EXDEV` (mục 1.8.5).
- **Thực tiễn:** đặt file tạm **cùng thư mục** (hoặc ít nhất cùng mount point) với file đích. Trong container, đặc biệt chú ý khi đích nằm trên volume.

### 5.6 Cạm Bẫy: `umount` Báo "target is busy"
- **Bản chất:** còn process đang đứng trong thư mục, đang mở file trong đó, hoặc còn mount con bên dưới (mục 1.8.6).
- **Thực tiễn:** `cd` ra ngoài, đóng chương trình đang dùng, gỡ mount con trước; `findmnt -R <mount point>` liệt kê các mount con.

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

### Câu Hỏi 1: Tên file được lưu ở đâu? Inode lưu những gì?

<details>
<summary>Đáp án</summary>

Tên lưu trong bảng của thư mục cha (tên → số inode). Inode lưu loại, quyền, chủ sở hữu, cỡ, thời gian, số link và vị trí các khối dữ liệu, nhưng không lưu tên.
</details>

### Câu Hỏi 2: Vì sao xoá `a.txt` mà `b.txt` (hard link) vẫn đọc được?

<details>
<summary>Đáp án</summary>

`rm` chỉ gỡ tên `a.txt`. Inode vẫn còn một tên (`b.txt`) trỏ tới, số link từ 2 về 1, nên dữ liệu chưa bị giải phóng.
</details>

### Câu Hỏi 3: Mount một tmpfs lên thư mục đang có file thì file cũ đi đâu?

<details>
<summary>Đáp án</summary>

File cũ bị che, không mất. `umount` xong thì hiện lại. Nếu mount làm trong một mount namespace riêng thì bên ngoài namespace không thấy mount đó.
</details>

### Câu Hỏi 4: `/var` và `/home` nằm trên cùng một phân vùng SSD. `mv /var/x ~/x` là rename hay copy? Kiểm tra bằng lệnh gì?

<details>
<summary>Đáp án</summary>

Copy + xoá, nếu `/var` (thuộc mount `/`) và `/home` là hai mount point khác nhau, như trên Fedora dùng btrfs subvolume. Ranh giới là mount point, không phải phân vùng. Kiểm tra bằng `findmnt -T /var` và `findmnt -T ~`: `TARGET` khác nhau thì `rename` sẽ lỗi `EXDEV`.
</details>

### Câu Hỏi 5: Bind mount `src` lên `dst`. Hai thư mục có cùng `st_dev` không? Hard link từ `src` sang `dst` được không?

<details>
<summary>Đáp án</summary>

Cùng `st_dev` (cùng filesystem, cùng inode). Nhưng hard link và rename từ `src` sang `dst` đều lỗi `EXDEV`, vì chúng là hai mount point khác nhau. Symlink thì vẫn tạo được.
</details>

### Câu Hỏi 6: Mount hai tmpfs chồng lên cùng một thư mục, rồi `umount` một lần. Thấy gì?

<details>
<summary>Đáp án</summary>

Thấy nội dung của tmpfs thứ nhất. `umount` gỡ lớp trên cùng; gỡ thêm lần nữa mới về nội dung gốc của thư mục.
</details>

### Câu Hỏi 7: Hai khái niệm trong bài này ráp lại thành filesystem của container thế nào?

<details>
<summary>Đáp án</summary>

Mount namespace cho container danh sách mount riêng; runtime mount overlayfs (ghép các layer, mỗi layer là tập thay đổi trên cây tên → inode → dữ liệu) làm `/`, rồi mount thêm `/proc`, `/dev`, volume.
</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

> Tài liệu kernel và Linux man-pages không nằm trong danh sách Tier 1 của [AGENTS.md](../../../../AGENTS.md), vì danh sách đó không có mục cho Linux kernel. Đây là nguồn đặc tả gốc cho chủ đề này. Các URL chưa được mở lại khi soạn bài, nên cần kiểm tra trước khi verifier.

- [Overview of the Linux Virtual File System — Kernel docs](https://docs.kernel.org/filesystems/vfs.html) — VFS, inode, dentry.
- [inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) — Các trường metadata trong inode.
- [path_resolution(7)](https://man7.org/linux/man-pages/man7/path_resolution.7.html) — Tra đường dẫn từng thành phần, gồm đi qua mount point.
- [link(2)](https://man7.org/linux/man-pages/man2/link.2.html) và [symlink(7)](https://man7.org/linux/man-pages/man7/symlink.7.html) — Hard link và symbolic link.
- [unlink(2)](https://man7.org/linux/man-pages/man2/unlink.2.html) — Gỡ tên; dữ liệu giải phóng khi hết link và hết process đang mở.
- [rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html) — Lỗi `EXDEV` khi đổi tên khác filesystem.
- [mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html) và [findmnt(8)](https://man7.org/linux/man-pages/man8/findmnt.8.html) — Mount, bind mount (`--bind`), liệt kê mount (`-T`, `-R`).
- [proc_pid_mountinfo(5)](https://man7.org/linux/man-pages/man5/proc_pid_mountinfo.5.html) — Ý nghĩa từng trường trong `/proc/<pid>/mountinfo`.
- [umount(2)](https://man7.org/linux/man-pages/man2/umount.2.html) — Lỗi `EBUSY` khi mount đang được dùng.
- [Docker Docs — Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) — `-v /host:/container` là bind mount; mount đè lên thư mục có sẵn sẽ che nội dung cũ.
- [mount_namespaces(7)](https://man7.org/linux/man-pages/man7/mount_namespaces.7.html) — Danh sách mount riêng cho mỗi namespace.
- [Tmpfs — Kernel docs](https://docs.kernel.org/filesystems/tmpfs.html) — Filesystem trong bộ nhớ.
