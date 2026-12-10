# 6_1_10 Container Data Storage

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes  
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_1 Container Fundamentals  
> **Chủ đề**: Volume vs bind mount vs tmpfs, dữ liệu mất khi xóa container, quyền sở hữu file khi rootless  
> **Phiên bản áp dụng**: Docker Engine docs, Podman (trang `latest`)  
> **Trạng thái**: Draft (WRITE-CTR-6_1_10, 16-11-2026): qua G1–G4, chưa qua G5 (verifier độc lập)  
> **Phạm vi**: [Topic README](./README.md#6_1_10-lưu-trữ-dữ-liệu) · **Checkpoint của người học**: [CHECKLIST](../../CHECKLIST.md#6_1-container-fundamentals)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

### 1.1 Ba Cách Đưa Dữ Liệu Vào/Ra Container

Từ [6_1_4](<./6_1_4 Images Layers and Overlay Filesystem.md>): dữ liệu ghi vào **lớp ghi** của container bị xóa cùng container, nên dữ liệu cần giữ phải nằm ở nơi khác. <!-- ev: R10.15 --> Có ba cơ chế:

| Cơ chế | Nó là gì | Đặc điểm chính |
| :--- | :--- | :--- |
| **Volume** | Kho dữ liệu bền do Docker tạo và quản lý <!-- ev: R10.1 --> | Cơ chế **được ưu tiên** để lưu dữ liệu do container sinh ra và dùng <!-- ev: R10.3 --> |
| **Bind mount** | File/thư mục **của máy chủ** được mount vào container <!-- ev: R10.4 --> | Có quyền ghi vào file máy chủ theo mặc định <!-- ev: R10.5 --> |
| **tmpfs** | Mount tạm thời **chỉ nằm trong bộ nhớ** máy chủ <!-- ev: R10.7 --> | Bị xóa khi container dừng <!-- ev: R10.7 --> |

### 1.2 Volume

- Có thể tạo tường minh bằng `docker volume create` hoặc để Docker tự tạo khi tạo container/service. <!-- ev: R10.2 -->
- Khi dùng volume, một thư mục **mới** được tạo trong vùng lưu trữ của Docker trên máy chủ, thay vì dùng một thư mục có sẵn của bạn. <!-- ev: R10.4 -->
- Podman: `-v SOURCE-VOLUME:/CONTAINER-DIR` mount named volume vào container; **nếu chưa có volume đó, Podman tạo mới**. `-v /HOST-DIR:/CONTAINER-DIR` thì tạo bind mount. <!-- ev: R10.9 -->

#### 1.2.1 Hiểu Sai Thường Gặp: "Volume = Lớp Ghi Không Bị Xóa"

Đây là cách hiểu **sai**. Volume **không** ghi lên lớp ghi. Dữ liệu ghi vào volume **đi vòng qua lớp ghi** và xuống thẳng filesystem của máy chủ:

- Ghi vào lớp ghi phải đi qua **storage driver**, lớp quản lý union filesystem ([6_1_4](<./6_1_4 Images Layers and Overlay Filesystem.md>)). <!-- ev: R10.16 -->
- Docker nói rõ: lớp trừu tượng này làm giảm hiệu năng so với volume, **vì volume ghi trực tiếp vào filesystem máy chủ**. <!-- ev: R10.17 -->
- Vì vậy volume **không làm tăng kích thước container** dùng nó. <!-- ev: R10.18 --> Nếu volume nằm trong lớp ghi thì kích thước container phải tăng.

#### 1.2.2 Volume Hoạt Động Thế Nào: Một Mount Đè Lên Một Đường Dẫn

Ôn lại [6_1_4_1](<./6_1_4_1 How Linux Manages Files.md>): Linux có **một cây thư mục duy nhất**, và mỗi nhánh của cây có thể do một filesystem khác nhau phục vụ (mount). Container nhìn thấy một cây như vậy trong **mount namespace** riêng:

| Đường dẫn trong container | Do ai phục vụ | Dữ liệu thực sự nằm ở |
| :--- | :--- | :--- |
| `/` (và `/etc`, `/root`, `/app`...) | `overlay` = các layer image (chỉ đọc) + **lớp ghi** | Lớp ghi: mất khi xóa container |
| `/data` (mount volume vào đây) | **Một mount riêng**, đè lên `/data` | Một thư mục do runtime quản lý trên máy chủ |

Khi process ghi `/data/a.txt`, kernel thấy đường dẫn này nằm dưới mount point `/data` nên chuyển nó sang filesystem của volume. Overlay **không hề nhìn thấy** file đó. Lab 4.1b kiểm chứng điều này bằng `/proc/mounts` và `podman diff`. <!-- ev: R10.16 R10.17 -->

Thư mục của volume trên máy chủ (đừng sửa tay, hãy quản lý qua lệnh `volume`): <!-- ev: R10.21 R10.27 -->
- Docker: ví dụ trong tài liệu là `/var/lib/docker/volumes/<tên>/_data`. <!-- ev: R10.21 -->
- Podman rootless: `~/.local/share/containers/storage/volumes/<tên>/_data`, xem bằng `podman volume inspect <tên> --format '{{.Mountpoint}}'`. <!-- ev: R10.27 -->

#### 1.2.3 Vòng Đời: Volume Sống Độc Lập Với Container

Lớp ghi và volume khác nhau ở **thời điểm bị xóa**:

| | `stop` / `restart` container | `rm` container | Ai xóa nó |
| :--- | :--- | :--- | :--- |
| Lớp ghi | Còn | **Mất** | Xóa container là mất ([6_1_4](<./6_1_4 Images Layers and Overlay Filesystem.md>)) |
| Named volume | Còn | **Còn** <!-- ev: R10.20 --> | Chỉ khi bạn chạy `volume rm` / `volume prune` |
| Anonymous volume | Còn | Còn, **trừ khi** dùng `--rm` (Docker) hoặc `podman rm -v` <!-- ev: R10.24 R10.28 --> | Theo container nếu dùng các cờ trên |

Lưu ý: lớp ghi cũng **không** mất khi container chỉ dừng. Điểm khác biệt của volume là nội dung của nó **tồn tại ngoài vòng đời của bất kỳ container nào**. <!-- ev: R10.19 --> Vì vậy bạn có thể xóa container cũ, chạy container mới (ví dụ image database phiên bản mới hơn) và gắn lại đúng volume đó.

- **Named volume**: bạn đặt tên (`-v pgdata:/var/lib/postgresql/data`), dễ tìm và dùng lại. <!-- ev: R10.9 -->
- **Anonymous volume**: chỉ ghi đường dẫn đích (`-v /data`), runtime tự đặt một tên ngẫu nhiên. <!-- ev: R10.24 --> Rất khó dùng lại, nên hãy ưu tiên named volume cho dữ liệu cần giữ.

#### 1.2.4 Hai Hành Vi Cần Biết Khi Mount

1. **Volume rỗng mount vào thư mục image đã có file**: các file đó được **chép vào volume** theo mặc định. <!-- ev: R10.22 --> Ví dụ: mount volume mới vào thư mục cấu hình mặc định của image thì volume sẽ nhận sẵn bản cấu hình đó. Lab 4.1b kiểm chứng điều này trên Podman.
2. **Volume đã có dữ liệu**: file sẵn có của image tại đường dẫn đó **bị che khuất** (vẫn nằm trong image, nhưng không nhìn thấy được). <!-- ev: R10.23 --> Bind mount luôn hành xử theo kiểu che khuất này, kể cả khi thư mục máy chủ rỗng.

#### 1.2.5 Vì Sao Volume Được Ưu Tiên Hơn Bind Mount

- **Runtime quản lý vị trí**: bạn dùng tên (`pgdata`) thay cho đường dẫn máy chủ, nên lệnh chạy được trên mọi máy. <!-- ev: R10.4 -->
- **Chia sẻ**: một volume có thể mount vào **nhiều container cùng lúc**. <!-- ev: R10.25 -->
- **Volume driver**: tách ứng dụng khỏi hệ thống lưu trữ bên dưới, ví dụ lưu dữ liệu lên cloud mà không phải sửa ứng dụng. <!-- ev: R10.26 --> Đây là tiền thân của ý tưởng PersistentVolume/StorageClass trong Kubernetes (6_4_6).
- **Hiệu năng**: không đi qua storage driver. <!-- ev: R10.17 -->

### 1.3 Bind Mount Và Rủi Ro

Bind mount gắn trực tiếp thư mục của máy chủ, rất tiện cho phát triển. Cái giá: **process trong container có thể tạo/sửa/xóa file hệ thống quan trọng trên máy chủ**. <!-- ev: R10.6 --> Đây là hệ quả bảo mật cần nhớ.

### 1.4 tmpfs

- tmpfs mount là tạm thời, chỉ lưu trong bộ nhớ máy chủ; khi container dừng, mount bị xóa và file ghi vào đó không còn. <!-- ev: R10.7 -->
- Dữ liệu tmpfs **tính vào giới hạn bộ nhớ cgroup** của container ([6_1_3](<./6_1_3 Control Groups v2 for Containers.md>)). <!-- ev: R10.8 --> Vì vậy ghi quá nhiều vào tmpfs có thể làm container bị OOM (suy luận từ việc nó tính vào giới hạn bộ nhớ).
- Podman: `--tmpfs` gắn một tmpfs vào container. <!-- ev: R10.10 -->

### 1.5 Quyền Sở Hữu File Khi Rootless/Non-root

Khi container rootless hoặc chạy bằng user không phải root, **UID trong container khác UID trên máy chủ** (user namespace, [6_1_7](<./6_1_7 Container Security Fundamentals.md>)). Nên thư mục bạn mount có thể không ghi được. Podman cung cấp:
- `--userns=keep-id`: ánh xạ user của bạn sang **cùng UID** trong container. <!-- ev: R10.13 -->
- Tùy chọn volume `U`/`chown`: đổi đệ quy chủ sở hữu của volume nguồn dựa trên UID/GID của container. <!-- ev: R10.12 -->
- Trên SELinux (Fedora/RHEL), thêm nhãn: `:Z` gắn nhãn **riêng**, chỉ container hiện tại dùng được. <!-- ev: R10.14 -->

### 1.6 Cú Pháp `--mount`

Podman còn có `--mount=type=...`; các loại hiện hỗ trợ theo trang `latest` gồm artifact, bind, devpts, glob, image, ramfs, tmpfs và volume. <!-- ev: R10.11 --> *Danh sách này phụ thuộc phiên bản Podman, hãy đối chiếu bản bạn dùng.*

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

**Thuê phòng khách sạn và kho đồ.**
- **Lớp ghi của container = đồ để trên bàn trong phòng khách sạn**: ra ngoài rồi về (stop/start) đồ vẫn còn, nhưng trả phòng (xóa container) là bị dọn sạch.
- **Volume = tủ gửi đồ của khách sạn, có một "cửa thông" mở thẳng từ phòng bạn**: bạn mở ngăn kéo `/data` trong phòng, nhưng ngăn kéo đó thực chất là cửa thông sang tủ gửi đồ ở tầng hầm. Đồ cất vào **chưa bao giờ nằm trong phòng** (lớp ghi). Trả phòng thì tủ vẫn còn; nhận phòng mới thì khách sạn nối lại cửa thông vào đúng tủ đó. Khách sạn (runtime) giữ chìa khóa và chọn vị trí tủ; bạn chỉ cần nhớ **tên tủ** (`pgdata`). Nhiều phòng có thể nối chung vào một tủ (chia sẻ volume).
- **Bind mount = bạn mở cửa cho khách sạn bước thẳng vào phòng của bạn ở nhà**: tiện, nhưng khách sạn (container) có thể sắp xếp lại, thậm chí vứt đồ ở nhà bạn.
- **tmpfs = bảng trắng trong phòng**: viết nhanh, cuối ngày bị lau sạch, và chiếm không gian (bộ nhớ) của phòng.
- **Rootless UID = bạn và khách sạn đánh số phòng khác nhau**: cùng một "phòng" nhưng tên trên cửa khác nhau nên đôi khi bạn không có chìa.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

<!-- ev: R10.1 R10.4 R10.7 R10.8 R10.15 -->
```mermaid
flowchart TB
    subgraph CTR ["Container"]
        WL["Writable layer<br/>mất khi xóa container"]
        MV["/data (volume)"]
        MB["/work (bind mount)"]
        MT["/tmp (tmpfs)"]
    end
    VOL["Docker/Podman volume<br/>(do runtime quản lý)"] --> MV
    HD["Thư mục máy chủ<br/>(đường dẫn có sẵn)"] --> MB
    RAM["Bộ nhớ máy chủ<br/>(tính vào memory limit)"] --> MT
    MB -. "ghi được vào file máy chủ" .-> HD
```

**Đường đi của một lệnh ghi** (vì sao volume không nằm trong lớp ghi): <!-- ev: R10.16 R10.17 R10.19 -->
```mermaid
flowchart TD
    W["Process ghi một file"] --> Q{"Đường dẫn nằm dưới<br/>mount point nào?"}
    Q -->|"/root/b.txt<br/>(thuộc root fs)"| OV["overlay (storage driver)"]
    OV --> UP["upperdir = lớp ghi<br/>mất khi rm container"]
    Q -->|"/data/a.txt<br/>(dưới mount /data)"| VD["Thư mục volume trên máy chủ<br/>.../volumes/demo-vol/_data<br/>còn sau rm container"]
```

---

## 4. Thực Hành (Hands-on)

> **Môi trường**: Linux, Podman 5.x (Fedora 43, SELinux). Với Docker, đổi `podman` thành `docker`.  
> ⚠️ Chưa chạy thử (not executed by the squad). Kết quả là **dự đoán theo tài liệu**.

### 4.1 Chứng Minh Volume Sống Sót Khi Xóa Container

<!-- ev: R10.9 R10.15 -->
```bash
podman run --rm -v mydata:/data docker.io/library/alpine sh -c 'echo giu-lai > /data/f.txt'
# Container đã bị xóa (--rm). Tạo container mới mount lại cùng volume:
podman run --rm -v mydata:/data docker.io/library/alpine cat /data/f.txt   # dự đoán: giu-lai
podman volume rm mydata
```

### 4.1b Nhìn Tận Mắt: Volume Nằm Ngoài Lớp Ghi

> ✅ **Đã chạy thật** (10-12-2026, Podman 5.8.9, Fedora 43, rootless, ổ btrfs). Output bên dưới là output thật, đã rút gọn.

<!-- ev: R10.16 R10.19 R10.20 R10.22 R10.27 -->
```bash
podman volume create demo-vol
podman run -d --name c1 -v demo-vol:/data docker.io/library/alpine sleep 300

# Ghi 1 file vào volume, 1 file vào root fs (lớp ghi)
podman exec c1 sh -c 'echo vol > /data/a.txt; echo layer > /root/b.txt'

# (1) Lớp ghi đã thay đổi những gì?
podman diff c1
# A /data          <- chỉ là thư mục rỗng làm mount point, tạo trong lớp ghi
# C /etc
# C /root
# A /root/b.txt    <- file ghi vào root fs: NẰM trong lớp ghi
#                     /data/a.txt KHÔNG xuất hiện: nó không nằm trong lớp ghi

# (2) "/" và "/data" là hai mount khác nhau
podman exec c1 sh -c "grep -E ' / | /data ' /proc/mounts"
# /dev/nvme0n1p5 /data btrfs rw,...          <- filesystem của máy chủ
# overlay / overlay rw,...,lowerdir=...,upperdir=.../diff,...   <- image + lớp ghi

# (3) File thật sự nằm trên máy chủ, ở thư mục của volume
MP=$(podman volume inspect demo-vol --format '{{.Mountpoint}}')
echo "$MP"         # ~/.local/share/containers/storage/volumes/demo-vol/_data
cat "$MP/a.txt"    # vol

# (4) Xóa container: lớp ghi (và /root/b.txt) mất, volume còn
podman rm -f c1
podman run --rm -v demo-vol:/data docker.io/library/alpine cat /data/a.txt   # vol

# (5) Copy-up: volume RỖNG mount vào thư mục image đã có file -> nhận bản chép của các file đó
podman run --rm -v fresh-vol:/etc/apk docker.io/library/alpine ls /etc/apk
# arch  keys  protected_paths.d ...   <- nội dung mặc định của image đã được chép vào fresh-vol

podman volume rm demo-vol fresh-vol
```

**Đọc kết quả**:
- (1) và (2) là bằng chứng then chốt: `/data` **không phải** một thư mục của overlay, mà là một mount khác đè lên đường dẫn đó. Mọi thứ ghi dưới `/data` đi thẳng xuống filesystem máy chủ. <!-- ev: R10.17 -->
- (4): xóa container chỉ xóa lớp ghi; volume là một đối tượng riêng, phải xóa bằng `podman volume rm`. <!-- ev: R10.20 R10.19 -->
- `podman rm -f c1` có thể in cảnh báo `StopSignal SIGTERM failed ... resorting to SIGKILL`. Lý do: `sleep` chạy làm PID 1 và không xử lý SIGTERM (xem [6_1_8](<./6_1_8 Container Lifecycle PID 1 and Signals.md>)). Cảnh báo này không liên quan đến volume.

### 4.2 Bind Mount Và Quyền Sở Hữu (Rootless)

<!-- ev: R10.9 R10.13 R10.14 R10.12 -->
```bash
mkdir -p ~/lab-data && echo hello > ~/lab-data/a.txt

# Thử ghi vào thư mục mount bằng user mặc định trong container, kèm nhãn SELinux :Z
podman run --rm -v ~/lab-data:/data:Z docker.io/library/alpine sh -c 'echo them >> /data/a.txt; ls -ln /data'

# Giữ UID của bạn trong container
podman run --rm --userns=keep-id -v ~/lab-data:/data:Z docker.io/library/alpine sh -c 'id; ls -ln /data'
```

Quan sát: UID/GID hiển thị trong `ls -ln` khác nhau thế nào giữa hai lần chạy; so sánh với UID của bạn trên máy chủ.

### 4.3 tmpfs

<!-- ev: R10.10 R10.7 -->
```bash
podman run --rm --tmpfs /scratch docker.io/library/alpine sh -c 'echo x > /scratch/t && ls /scratch'
# Khi container dừng, nội dung tmpfs không còn
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

### 5.1 Cạm Bẫy: Dữ Liệu Mất Khi Container Bị Thay Thế
- **Bản chất**: lớp ghi của container bị xóa cùng container; dữ liệu cần tồn tại, ghi nhiều hoặc chia sẻ nên dùng volume. <!-- ev: R10.15 -->
- **Thực tiễn**: đặt dữ liệu của database, upload... trên volume; ở Kubernetes dùng PersistentVolume (6_4_6).

### 5.2 Cạm Bẫy: Bind Mount Mở Quyền Quá Rộng
- **Bản chất**: bind mount có quyền ghi mặc định, container có thể sửa/xóa file quan trọng của máy chủ. <!-- ev: R10.5 R10.6 -->
- **Thực tiễn**: chỉ mount đúng thư mục cần; cân nhắc mount chỉ đọc (cờ `:ro`; tôi chưa trích dẫn cờ này, hãy đọc trang `podman-run`/Docker bind mounts).

### 5.3 Cạm Bẫy: Permission Denied Với Rootless/Non-root
- **Bản chất**: UID trong container ≠ UID máy chủ (user namespace). <!-- ev: R10.13 -->
- **Thực tiễn**: dùng `--userns=keep-id`, tùy chọn volume `U`, hoặc chỉnh quyền thư mục; trên SELinux thêm `:Z`. <!-- ev: R10.13 R10.12 R10.14 -->

### 5.4 Cạm Bẫy: tmpfs "Ăn" Bộ Nhớ
- **Bản chất**: dữ liệu tmpfs tính vào giới hạn bộ nhớ cgroup. <!-- ev: R10.8 -->
- **Thực tiễn**: đặt kích thước tmpfs hợp lý và tính vào `--memory`.

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

### Câu Hỏi 1: Khi nào dùng volume, khi nào dùng bind mount, khi nào dùng tmpfs?

<details>
<summary>Đáp án</summary>

Volume: dữ liệu cần bền do runtime quản lý (cơ chế được ưu tiên). Bind mount: cần đưa thư mục có sẵn của máy chủ vào container (ví dụ mã nguồn khi dev), nhớ rủi ro ghi vào máy chủ. tmpfs: dữ liệu tạm, chỉ ở bộ nhớ, mất khi container dừng và tính vào giới hạn bộ nhớ.
</details>

### Câu Hỏi 2: Vì sao container rootless không ghi được vào thư mục mount, và sửa thế nào?

<details>
<summary>Đáp án</summary>

UID trong container khác UID trên máy chủ do user namespace. Dùng `--userns=keep-id`, tùy chọn volume `U`/`chown`, hoặc chỉnh quyền; trên SELinux thêm `:Z`.
</details>

### Câu Hỏi 3: Khi `rm` container, dữ liệu ghi vào root fs (không mount gì) và dữ liệu ghi vào volume đi đâu? "Volume là lớp ghi không bị xóa", đúng hay sai, chứng minh thế nào?

<details>
<summary>Đáp án</summary>

Dữ liệu ghi vào root fs nằm ở lớp ghi nên bị xóa cùng container; image gốc không đổi. Dữ liệu ghi vào volume vẫn còn, vì volume **không phải** lớp ghi. Nó là **một mount riêng** đè lên một đường dẫn trong container, và dữ liệu ghi thẳng vào thư mục của volume trên máy chủ, không qua storage driver. Chứng minh (lab 4.1b): `podman diff` không liệt kê file đã ghi vào volume; `/proc/mounts` cho thấy `/` là `overlay` còn mount point của volume là một filesystem khác; `podman volume inspect --format '{{.Mountpoint}}'` chỉ ra nơi file thực sự nằm.
</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [Docker Docs — Volumes](https://docs.docker.com/engine/storage/volumes/) — Volume, cách tạo, khi nào dùng.
- [Docker Docs — Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) — Bind mount và cân nhắc bảo mật.
- [Docker Docs — tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/) — tmpfs và giới hạn bộ nhớ.
- [Docker Docs — Storage drivers](https://docs.docker.com/engine/storage/drivers/) — Lớp ghi của container.
- [podman-run(1)](https://docs.podman.io/en/latest/markdown/podman-run.1.html) — `--volume`, `--mount`, `--tmpfs`, `--userns`, tùy chọn `U`, `z`/`Z`.
- [Docker Docs — Volumes: Mounting a volume over existing data](https://docs.docker.com/engine/storage/volumes/#mounting-a-volume-over-existing-data) — Chép vào volume rỗng, che khuất khi volume đã có dữ liệu.
- [Docker Docs — Volumes: Named and anonymous volumes](https://docs.docker.com/engine/storage/volumes/#named-and-anonymous-volumes) — Anonymous volume và cờ `--rm`.
- [podman-volume-inspect(1)](https://docs.podman.io/en/latest/markdown/podman-volume-inspect.1.html) — Trường `Mountpoint` của volume.
- [podman-rm(1)](https://docs.podman.io/en/latest/markdown/podman-rm.1.html) — `-v`/`--volumes` chỉ xóa anonymous volume.
