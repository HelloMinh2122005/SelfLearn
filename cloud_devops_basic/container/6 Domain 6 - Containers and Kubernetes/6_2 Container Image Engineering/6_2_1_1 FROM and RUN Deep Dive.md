# 6_2_1_1 FROM and RUN Deep Dive

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_2 Container Image Engineering
> **Chủ đề**: Bài đọc thêm cho [6_2_1](<./6_2_1 Dockerfile Instructions.md>): `FROM` (base image, tag/digest, build stage, `ARG` trước `FROM`) và `RUN` (chạy ở đâu, giữ lại gì, bẫy xóa file, cache, `RUN --mount`).
> **Trạng thái**: Draft (10-12-2026). Hai lab ở mục 4 đã chạy thật trên máy người học (Podman 5.8.9, Fedora 43). Trích dẫn ở ledger `TASK-CTR-6_2_1` (R1.27–R1.42); chưa qua verifier.
> **Bài chính**: [6_2_1 Dockerfile Instructions](<./6_2_1 Dockerfile Instructions.md>) · **Liên quan**: [6_1_4 Images Layers and Overlay Filesystem](<../6_1 Container Fundamentals/6_1_4 Images Layers and Overlay Filesystem.md>), [6_2_3 Layer Caching](<./6_2_3 Layer Caching.md>), [6_2_4 Multi-Stage Builds for Java](<./6_2_4 Multi-Stage Builds for Java.md>)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

### 1.1 `FROM`: "Khởi Tạo Build Stage Mới Và Đặt Base Image"

Câu định nghĩa này có hai vế. Mỗi vế trả lời một câu hỏi khác nhau.

**Vế 1, "đặt base image": image của tôi bắt đầu từ đâu?**

Image bạn build **không bắt đầu từ rỗng**. Nó bắt đầu bằng **toàn bộ layer của base image**, rồi mỗi lệnh sau đó chồng thêm layer lên trên. <!-- ev: R1.1 --> Các layer của base được **dùng chung theo nội dung** chứ không chép lại ([6_1_4](<../6_1 Container Fundamentals/6_1_4 Images Layers and Overlay Filesystem.md>)). Lab 4.1 cho thấy layer đầu tiên của image cuối có **cùng digest** với layer của `alpine:3.20`.

Cú pháp đầy đủ: <!-- ev: R1.31 -->
```text
FROM [--platform=<platform>] <image>[:<tag>][@<digest>] [AS <name>]
```

| Phần | Ý nghĩa | Lưu ý thực tế |
| :--- | :--- | :--- |
| `<image>` | Base image, ví dụ `docker.io/library/eclipse-temurin` | Ghi đủ registry giúp Podman không phải hỏi nên lấy từ registry nào |
| `:<tag>` | Phiên bản theo tên, ví dụ `:21-jre` | **Bỏ trống thì mặc định là `latest`** <!-- ev: R1.30 --> `latest` có thể trỏ sang nội dung mới bất cứ lúc nào, nên hai lần build có thể ra hai kết quả khác nhau. Hãy ghi tag cụ thể. |
| `@<digest>` | Định danh theo **nội dung** (`sha256:...`) | Digest là mã băm của nội dung ([6_1_4](<../6_1 Container Fundamentals/6_1_4 Images Layers and Overlay Filesystem.md>)), nên nó luôn trỏ đúng một nội dung duy nhất. Đây là cách ghim phiên bản chặt nhất (suy ra từ cơ chế content-addressable). |
| `--platform` | Chọn nền tảng (ví dụ `linux/arm64`) khi base là image đa nền tảng <!-- ev: R1.31 --> | Bỏ trống thì builder chọn theo máy đang build |
| `AS <name>` | Đặt tên cho stage <!-- ev: R1.29 --> | Dùng ở vế 2 |

Base đặc biệt: `FROM scratch` là image tối thiểu được Docker **dành riêng**. Lệnh ngay sau nó sẽ trở thành **layer filesystem đầu tiên** của image. <!-- ev: R1.34 --> Cách này dùng cho binary tĩnh (Go, Rust) không cần hệ điều hành bên dưới.

**Vế 2, "khởi tạo build stage mới": vì sao lại là "stage"?**

- **Build stage** = đoạn Dockerfile tính từ một `FROM` đến ngay trước `FROM` kế tiếp (hoặc đến hết file). Mỗi stage dựng một filesystem riêng. <!-- ev: R1.28 -->
- Một Dockerfile có thể có **nhiều `FROM`**, và **mỗi `FROM` xóa sạch trạng thái** do các lệnh trước nó tạo ra. <!-- ev: R1.28 --> Sang stage mới thì `ENV`, `WORKDIR`, `USER` và file của stage cũ đều không còn (lab 4.1: `$STAGE` rỗng ở stage 2).
- Muốn mang thứ gì từ stage trước sang, phải đặt tên stage bằng `AS` và chép **có chọn lọc** bằng `COPY --from=<name>`. <!-- ev: R1.29 --> Đó là ý tưởng của **multi-stage build**: chép artifact cần thiết, bỏ lại mọi thứ không muốn có trong image cuối. <!-- ev: R1.33 --> Lab 4.1: `/junk.txt` của stage build không có mặt trong image cuối. Chi tiết và `--target` xem [6_2_4](<./6_2_4 Multi-Stage Builds for Java.md>).
- Với Dockerfile chỉ có một `FROM`, cả file là một stage duy nhất. Phần lớn Dockerfile bạn gặp đều như vậy. <!-- ev: R1.1 R1.28 -->

**Quy tắc vị trí và `ARG`:**
- `FROM` phải là lệnh đầu tiên. <!-- ev: R1.1 --> Ngoại lệ duy nhất là `ARG` được phép đứng trước `FROM`. <!-- ev: R1.27 -->
- `ARG` đứng trước `FROM` nằm **ngoài mọi stage**: dùng được ngay trong dòng `FROM` (ví dụ `FROM alpine:${ALPINE_TAG}`), nhưng **không dùng được ở các lệnh sau `FROM`**, trừ khi khai báo lại `ARG ALPINE_TAG` bên trong stage. <!-- ev: R1.32 --> Lab 4.1: `$ALPINE_TAG` rỗng trong `RUN` của stage.

### 1.2 `RUN`: "Thực Thi Lệnh Để Tạo Một Layer Mới Trên Image Hiện Tại"

Câu định nghĩa có ba cụm: "thực thi lệnh", "layer mới", và "trên image hiện tại". <!-- ev: R1.35 -->

**Cụm 1, "thực thi lệnh": lệnh chạy ở đâu?**

- Lệnh chạy **bên trong filesystem của image hiện tại**, không chạy trên máy bạn. Vì vậy bạn dùng công cụ có trong image: `apk` với Alpine, `apt-get` với Debian/Ubuntu, `mvn` với image Maven. Lab 4.2: trên máy Fedora, `RUN cat /etc/alpine-release` vẫn in ra `3.20.10`.
- Kernel vẫn là **kernel của máy chủ** ([6_1_1](<../6_1 Container Fundamentals/6_1_1 Containers vs Virtual Machines.md>)): `uname -s` in ra `Linux`.
- Mô hình tư duy: builder lấy image hiện tại, chạy lệnh trong một container tạm, rồi lưu lại **phần filesystem đã thay đổi** thành layer. (Tài liệu Docker minh họa việc dựng layer bằng tay với `docker container commit`.)
- Hai dạng: **shell form** (`RUN apk add curl`) chạy qua shell, còn **exec form** (`RUN ["apk","add","curl"]`) thì không. <!-- ev: R1.36 --> Docker chạy shell form bằng `/bin/sh -c`. <!-- ev: R1.36 --> Lab 4.2: `podman history` ghi từng bước là `/bin/sh -c ...`. Khác biệt về biến và signal xem [6_2_1](<./6_2_1 Dockerfile Instructions.md>) mục 1.4.

**Cụm 2, "layer mới": cái gì được giữ lại?**

- **Chỉ thay đổi filesystem** được lưu: file thêm, sửa, xóa. <!-- ev: R1.41 -->
- Mọi thứ khác **biến mất khi `RUN` kết thúc**: process đang chạy, biến tạo bằng `export`, thư mục hiện tại sau `cd`. Lab 4.2: `RUN export FOO=bar && cd /tmp` xong thì sang `RUN` kế tiếp `FOO` rỗng và `pwd` quay về `/`.
  - Cần biến tồn tại lâu dài thì dùng `ENV` ([6_2_1](<./6_2_1 Dockerfile Instructions.md>) mục 1.2). Cần đổi thư mục thì dùng `WORKDIR`.
- Mỗi `RUN` tạo **một** layer. Lab 4.2: 6 lệnh `RUN` cho ra 6 layer chồng lên layer của alpine. Trên Podman, `RUN` không đổi file nào vẫn tạo một layer, nhưng là **layer rỗng** (các layer này có cùng digest `sha256:5f70bf18...`).

**Cụm 3, "trên image hiện tại": chồng lên, không sửa được lớp dưới.**

- Layer vừa tạo trở thành nền cho bước kế tiếp. <!-- ev: R1.35 --> Layer đã tạo thì **không bao giờ thay đổi**. <!-- ev: R1.41 -->
- Hệ quả quan trọng nhất: **xóa file ở `RUN` sau không làm image nhỏ đi**. Lệnh xóa chỉ được ghi lại ở layer trên (whiteout, [6_1_4](<../6_1 Container Fundamentals/6_1_4 Images Layers and Overlay Filesystem.md>)), file vẫn nằm nguyên ở layer dưới. Lab 4.2: tạo file 20 MB ở một `RUN`, xóa ở `RUN` sau, image vẫn nặng thêm 21 MB. Tạo rồi xóa **trong cùng một `RUN`** thì layer chỉ khoảng 1 kB.
- Vì vậy best practice của Docker là **gộp** `apt-get update` với `apt-get install` vào cùng một `RUN`. <!-- ev: R1.39 --> Dọn `/var/lib/apt/lists` ngay trong `RUN` đó thì image nhỏ hơn, vì apt cache không bị lưu vào layer. <!-- ev: R1.40 --> Lệnh dài thì tách dòng bằng `\`. <!-- ev: R1.42 -->
  ```dockerfile
  RUN apt-get update && apt-get install -y --no-install-recommends \
          curl \
          ca-certificates \
      && rm -rf /var/lib/apt/lists/*
  ```

**Cache của `RUN`:** ở lần build sau, cache của `RUN` **không tự mất**. Ví dụ `RUN apt-get dist-upgrade -y` sẽ dùng lại kết quả cũ, kể cả khi repo đã có bản cập nhật. Muốn chạy lại thì build với `--no-cache`. <!-- ev: R1.37 --> Quy tắc cache chi tiết xem [6_2_3](<./6_2_3 Layer Caching.md>).

**`RUN --mount`:** tạo mount mà bước build dùng được trong lúc chạy lệnh. Các loại: `bind` (mặc định), `cache`, `tmpfs`, `secret`, `ssh`. <!-- ev: R1.38 --> Cache mount xem [6_2_3](<./6_2_3 Layer Caching.md>); build secret xem 6_2_6.

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Tiếp nối ví dụ ở [6_2_1](<./6_2_1 Dockerfile Instructions.md>): `FROM` = chọn **nồi nền** có sẵn (nước dùng hầm sẵn).
- **Tag** là tên món trên thực đơn ("phở bò"), còn **`latest`** là "món của ngày hôm nay": hôm nay và tuần sau có thể khác nhau. **Digest** là mã lô hàng in trên đúng nồi nước dùng đó: không thể nhầm.
- **Nhiều `FROM` = nhiều gian bếp.** Bước sang `FROM` mới là bước vào một gian bếp sạch trơn: dao thớt, gia vị, rác của gian trước đều ở lại (state bị xóa). Chỉ món đã nấu xong được bưng sang bằng `COPY --from`. Khách (image cuối) chỉ thấy gian bếp cuối cùng.
- **`RUN` = nấu một bước rồi chụp ảnh nồi** để dán vào album công thức (layer).
- Ảnh chỉ chụp **cái nồi** (filesystem), không chụp **người nấu** (process) hay **ghi chú trong đầu họ** (`export`, `cd`). Bước sau là một người nấu mới, chỉ nhìn thấy cái nồi.
- Muốn "bỏ" một thứ đã có trong ảnh trước, bạn chỉ dán được nhãn "đã bỏ" ở ảnh sau. Ảnh cũ vẫn nằm trong album, nên album **không nhẹ đi**. Vì vậy hãy vớt bỏ rác **trước khi chụp**, tức là xóa ngay trong cùng một `RUN`.
---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

<!-- ev: R1.28 R1.29 R1.33 R1.35 R1.41 -->
```mermaid
flowchart TD
    subgraph S1 ["Stage builder (FROM ... AS builder)"]
        B0["Layer của base image"] --> B1["RUN → layer: thay đổi file"]
        B1 --> B2["RUN → layer: thêm artifact + rác"]
    end
    subgraph S2 ["Stage cuối (FROM mới: trạng thái cũ bị xóa)"]
        F0["Layer của base image<br/>(dùng chung, cùng digest)"] --> F1["RUN → layer"]
        F1 --> F2["COPY --from=builder<br/>chỉ chép artifact"]
    end
    B2 -. "chỉ artifact được chọn" .-> F2
    F2 --> IMG["Image cuối = các layer của stage cuối"]
    X["process, export, cd<br/>trong RUN"] -. "mất khi RUN kết thúc" .-> Z(("✗"))
```

---

## 4. Thực Hành (Hands-on)

> **Môi trường**: Podman 5.8.9 (Fedora 43). Với Docker, đổi `podman` thành `docker`. Docker BuildKit có thể hiển thị output và số layer rỗng khác Podman.

### 4.1 `FROM`: Base Image, Nhiều Stage, Và `ARG` Trước `FROM`

> ✅ **Đã chạy thật** (10-12-2026, Podman 5.8.9, Fedora 43). Output bên dưới là output thật, đã rút gọn.

<!-- ev: R1.27 R1.28 R1.29 R1.32 R1.33 -->
```dockerfile
ARG ALPINE_TAG=3.20                       # ARG toàn cục: đứng trước FROM được
FROM docker.io/library/alpine:${ALPINE_TAG} AS builder
ENV STAGE=builder
RUN echo "build output" > /artifact.txt && echo "rac build" > /junk.txt

FROM docker.io/library/alpine:${ALPINE_TAG}   # stage mới: trạng thái cũ bị xóa
RUN echo "STAGE='$STAGE' ALPINE_TAG='$ALPINE_TAG'"
COPY --from=builder /artifact.txt /artifact.txt
```

```bash
podman build -t from-demo:1 .
# [1/2] STEP 1/3: FROM docker.io/library/alpine:3.20 AS builder   <- ${ALPINE_TAG} dùng được trong dòng FROM
# ...
# [2/2] STEP 2/3: RUN echo "STAGE='$STAGE' ALPINE_TAG='$ALPINE_TAG'"
# STAGE='' ALPINE_TAG=''      <- ENV của stage 1 đã mất; ARG trước FROM không dùng được sau FROM

podman run --rm from-demo:1 sh -c 'ls /artifact.txt /junk.txt'
# ls: /junk.txt: No such file or directory    <- "rác" của stage builder bị bỏ lại
# /artifact.txt                               <- chỉ thứ được COPY --from mới đi theo

# Base image = layer đầu tiên của image cuối
podman image inspect docker.io/library/alpine:3.20 --format '{{.RootFS.Layers}}'
# [sha256:08bc4e53...]
podman image inspect from-demo:1 --format '{{.RootFS.Layers}}'
# [sha256:08bc4e53... sha256:5f70bf18... sha256:4662ba78...]   <- cùng layer đầu với alpine, rồi thêm layer của mình
```

Thử thêm: khai báo lại `ARG ALPINE_TAG` ngay dưới `FROM` thứ hai rồi build lại. Dòng `RUN` lúc đó sẽ in ra `3.20`. <!-- ev: R1.32 -->

### 4.2 `RUN`: Chạy Ở Đâu, Giữ Lại Gì, Và Bẫy Xóa File

> ✅ **Đã chạy thật** (10-12-2026, Podman 5.8.9, máy chủ Fedora 43). Output bên dưới là output thật, đã rút gọn.

<!-- ev: R1.35 R1.36 R1.41 -->
```dockerfile
FROM docker.io/library/alpine:3.20
RUN cat /etc/alpine-release && uname -s
RUN export FOO=bar && cd /tmp && echo "trong RUN 1: FOO=$FOO pwd=$(pwd)"
RUN echo "sang RUN 2: FOO='$FOO' pwd=$(pwd)"
RUN dd if=/dev/zero of=/big.bin bs=1M count=20 2>/dev/null
RUN rm /big.bin
RUN dd if=/dev/zero of=/big2.bin bs=1M count=20 2>/dev/null && rm /big2.bin
```

```bash
podman build --no-cache -t run-demo:1 .
# STEP 2/7: RUN cat /etc/alpine-release && uname -s
# 3.20.10                  <- filesystem của image (máy chủ là Fedora)
# Linux                    <- kernel của máy chủ
# STEP 3/7: RUN export FOO=bar && cd /tmp && ...
# trong RUN 1: FOO=bar pwd=/tmp
# STEP 4/7: RUN echo "sang RUN 2: ..."
# sang RUN 2: FOO='' pwd=/  <- biến shell và cd KHÔNG sang RUN sau

podman history --format '{{.Size}}\t{{.CreatedBy}}' run-demo:1
# 1.02kB  /bin/sh -c dd ... of=/big2.bin ... && rm /big2.bin   <- tạo + xóa cùng RUN: ~1 kB
# 1.54kB  /bin/sh -c rm /big.bin                               <- chỉ ghi lại "đã xóa"
# 21MB    /bin/sh -c dd ... of=/big.bin ...                    <- 20 MB vẫn nằm đây
# 1.02kB  /bin/sh -c echo "sang RUN 2: ...
# ...
# 8.09MB  ADD alpine-minirootfs-3.20.10-x86_64.tar.gz ...      <- layer của base image

podman image inspect docker.io/library/alpine:3.20 --format '{{.Size}}'   # 8104044
podman image inspect run-demo:1 --format '{{.Size}} layers={{len .RootFS.Layers}}'
# 29076645 layers=7        <- 1 layer alpine + 6 RUN; image nặng thêm ~21 MB dù /big.bin đã bị xóa
podman rmi run-demo:1
```

**Đọc kết quả**:
- Cột `CreatedBy` cho thấy mỗi `RUN` shell form chạy qua `/bin/sh -c`.
- Ba `RUN` không đổi file (bước 2, 3, 4) vẫn là ba layer, nhưng rỗng. Xem bằng `podman image inspect run-demo:1 --format '{{range .RootFS.Layers}}{{println .}}{{end}}'`: chúng có cùng digest `sha256:5f70bf18...`.
---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

### 5.1 Cạm Bẫy: `FROM image` Không Ghi Tag
- **Bản chất**: không ghi tag thì mặc định là `latest`, và `latest` có thể trỏ sang nội dung mới. <!-- ev: R1.30 -->
- **Thực tiễn**: ghi tag cụ thể (`eclipse-temurin:21-jre`); pipeline cần tái lập chính xác thì ghim thêm digest.

### 5.2 Cạm Bẫy: Xóa File Ở `RUN` Sau Để "Làm Nhỏ" Image
- **Bản chất**: layer bất biến, xóa chỉ được ghi đè ở layer trên. <!-- ev: R1.41 -->
- **Thực tiễn**: tải, dùng và dọn trong cùng một `RUN`; dọn apt cache ngay trong `RUN` cài gói. <!-- ev: R1.39 R1.40 --> Thứ chỉ cần lúc build thì để ở stage builder (multi-stage). <!-- ev: R1.33 -->

### 5.3 Cạm Bẫy: Dùng `RUN export` / `RUN cd` Cho Các Bước Sau
- **Bản chất**: `RUN` chỉ giữ lại thay đổi filesystem. <!-- ev: R1.41 -->
- **Thực tiễn**: dùng `ENV` và `WORKDIR`.

### 5.4 Cạm Bẫy: Tưởng `RUN apt-get upgrade` Luôn Lấy Bản Mới
- **Bản chất**: cache của `RUN` không tự mất ở lần build sau. <!-- ev: R1.37 -->
- **Thực tiễn**: build định kỳ với `--no-cache` để lấy bản vá bảo mật.

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

### Câu Hỏi 1: Một Dockerfile có hai `FROM`. File, `ENV` và `WORKDIR` của stage đầu có trong image cuối không? Muốn lấy file từ stage đầu thì làm gì?

<details>
<summary>Đáp án</summary>

Không. Mỗi `FROM` xóa sạch trạng thái trước đó, và image cuối được dựng từ stage cuối. Muốn lấy file thì đặt tên stage đầu bằng `AS builder`, rồi ở stage cuối dùng `COPY --from=builder <src> <dest>` để chỉ chép đúng artifact cần.
</details>

### Câu Hỏi 2: Vì sao `RUN wget big.tar.gz` rồi `RUN rm big.tar.gz` không làm image nhỏ đi? Viết lại thế nào?

<details>
<summary>Đáp án</summary>

Mỗi `RUN` là một layer bất biến. File đã nằm trong layer của `RUN` đầu; `RUN` sau chỉ ghi lại "đã xóa" ở layer trên. Viết lại thành một `RUN`: `RUN wget ... && tar xzf ... && rm big.tar.gz`, hoặc tải ở stage builder rồi `COPY --from` sang.
</details>

### Câu Hỏi 3: `ARG VERSION=1.0` đứng trước `FROM`. Dùng `${VERSION}` ở dòng `FROM` và ở một `RUN` trong stage thì kết quả thế nào?

<details>
<summary>Đáp án</summary>

Ở dòng `FROM` thì dùng được. Ở `RUN` thì rỗng, vì `ARG` trước `FROM` nằm ngoài mọi stage. Muốn dùng trong stage thì khai báo lại `ARG VERSION` (không cần giá trị) ngay sau `FROM`.
</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [Dockerfile reference — FROM](https://docs.docker.com/reference/dockerfile/#from) — Cú pháp, `AS`, `--platform`, tag mặc định `latest`, nhiều `FROM`.
- [Dockerfile reference — Understand how ARG and FROM interact](https://docs.docker.com/reference/dockerfile/#understand-how-arg-and-from-interact) — `ARG` trước `FROM`.
- [Dockerfile reference — RUN](https://docs.docker.com/reference/dockerfile/#run) — Định nghĩa, shell/exec form, cache của `RUN`, `RUN --mount`.
- [Docker Docs — Understanding image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/) — Layer là tập thay đổi filesystem, bất biến sau khi tạo.
- [Docker Docs — Building best practices: RUN](https://docs.docker.com/build/building/best-practices/#run) — Gộp `apt-get update` với `install`, dọn apt cache, tách dòng.
- [Docker Docs — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) — Nhiều stage, `COPY --from`, `--target`.
- [Docker Docs — Base images](https://docs.docker.com/build/building/base-images/) — `FROM scratch`.