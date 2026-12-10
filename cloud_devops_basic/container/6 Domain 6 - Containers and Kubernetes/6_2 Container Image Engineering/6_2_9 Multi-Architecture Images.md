# 6_2_9 Multi-Architecture Images

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes  
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_2 Container Image Engineering  
> **Chủ đề**: Một tag phục vụ cả `amd64` và `arm64` (image index / manifest list), cách client chọn platform, build image đa kiến trúc bằng Podman và Docker Buildx  
> **Phiên bản áp dụng**: Podman 5.x (Fedora 43), Docker Buildx/BuildKit bản hiện hành, OCI Image Spec v1.1  
> **Trạng thái**: Đã viết (WRITE-CTR-6_2_9, 10-12-2026)  
> **Phạm vi**: [Topic README](./README.md#6_2_9-image-đa-kiến-trúc) · **Checkpoint của người học**: [CHECKLIST](../../CHECKLIST.md#6_2-container-image-engineering)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

**Bức tranh lớn.** Một container chạy trực tiếp trên CPU của máy chủ, không có lớp dịch như máy ảo. Vì vậy file thực thi trong image phải được biên dịch cho đúng kiến trúc CPU: `amd64` (Intel/AMD x86-64) hay `arm64` (AWS Graviton, Ampere, Apple Silicon). Khi cluster có cả node `amd64` lẫn `arm64`, ta không muốn mỗi kiến trúc một tag (`hello-svc:1.0-amd64`, `hello-svc:1.0-arm64`). Giải pháp là **image đa kiến trúc (multi-arch image)**: một tag trỏ tới một "mục lục", và mục lục đó liệt kê một image riêng cho từng platform. <!-- ev: C9.17 -->

Bài này giả định bạn đã biết manifest, config và layer từ [6_1_5 Open Container Initiative Specifications](<../6_1 Container Fundamentals/6_1_5 Open Container Initiative Specifications.md>). Ngữ nghĩa tag vs digest được dạy kỹ ở bài 6_2_7.

### 1.1 Image index và manifest list

- **Platform** là cặp `os/architecture`, đôi khi thêm `variant`, ví dụ `linux/amd64`, `linux/arm64/v8`, `linux/arm/v7`. <!-- ev: C9.4 -->
- **Image index** (OCI) là một tài liệu JSON có media type `application/vnd.oci.image.index.v1+json`. <!-- ev: C9.1 -->
- **Manifest list** là định dạng tương đương của Docker, media type `application/vnd.docker.distribution.manifest.list.v2+json`. Registry và client hiện đại hiểu cả hai. <!-- ev: C9.2 -->
- Index có mảng `manifests`; mỗi phần tử là một **descriptor** gồm `mediaType`, `digest`, `size` và trường `platform`. <!-- ev: C9.3 -->
- Trong `platform`, `architecture` và `os` là bắt buộc; `variant` là tùy chọn, dùng để phân biệt đời CPU, ví dụ `v8` cho `arm64`, `v7` cho `arm`. <!-- ev: C9.4 -->
- Giá trị `os` và `architecture` theo cách đặt tên `GOOS`/`GOARCH` của Go, nên ta thấy `amd64` chứ không phải `x86_64`, `arm64` chứ không phải `aarch64`. <!-- ev: C9.5 -->

Quan hệ giữa các đối tượng:

- Tag `hello-svc:1.0` trỏ tới **index**. Index có digest riêng của nó. <!-- ev: C9.6 -->
- Mỗi **platform manifest** (một manifest cho `amd64`, một cho `arm64`) cũng có digest riêng, và trỏ tới config + layer của kiến trúc đó. <!-- ev: C9.6 -->

Hệ quả: ghim theo digest của index thì vẫn đa kiến trúc; ghim theo digest của một platform manifest thì chỉ còn một kiến trúc. <!-- ev: C9.6 -->

### 1.2 Client chọn platform như thế nào

- Khi pull một tag trỏ tới index, client (Podman, containerd, Docker) đọc index rồi chọn entry khớp với platform của máy chủ. <!-- ev: C9.7 -->
- Muốn lấy kiến trúc khác, dùng `--platform`, ví dụ `podman pull --platform linux/arm64 <image>` hoặc `docker pull --platform linux/arm64 <image>`. <!-- ev: C9.8 -->
- Nếu index không có entry nào khớp, việc pull thất bại với lỗi kiểu "no matching manifest"; client không tự lấy kiến trúc khác thay thế. <!-- ev: C9.9 -->
- Nếu tag chỉ trỏ tới **một** manifest (không có index), client không có gì để chọn. Image vẫn được kéo về; lỗi chỉ lộ ra lúc chạy. <!-- ev: C9.10 -->

### 1.3 Ba chiến lược build

| Chiến lược | Cách làm | Ưu | Nhược |
| :--- | :--- | :--- | :--- |
| Native builder | Build `amd64` trên máy `amd64`, `arm64` trên máy `arm64`, rồi gộp vào một index | Nhanh, không giả lập | Cần nhiều máy build |
| Giả lập QEMU | Một máy chạy lệnh `RUN` của kiến trúc khác qua QEMU user-mode | Một máy là đủ | Rất chậm với bước biên dịch nặng |
| Cross-compilation | Stage build chạy native (`BUILDPLATFORM`), chỉ sinh ra output cho `TARGETPLATFORM` | Nhanh, một máy | Toolchain phải biết cross-compile |

**QEMU user-mode emulation** là chế độ QEMU chạy một chương trình Linux biên dịch cho CPU khác: nó dịch từng lệnh máy, còn system call được chuyển cho kernel của máy chủ. <!-- ev: C9.11 -->
Vì dịch từng lệnh nên chậm hơn nhiều so với chạy native, đặc biệt với bước biên dịch (Maven, `gcc`). <!-- ev: C9.11 -->

**`binfmt_misc`** là tính năng kernel Linux cho phép đăng ký một "trình thông dịch" cho một định dạng file thực thi, nhận diện qua magic bytes ở đầu file. <!-- ev: C9.12 -->
Khi đăng ký QEMU cho magic bytes của ELF `aarch64`, kernel tự chạy `qemu-aarch64 <file>` mỗi khi có ai exec một binary `arm64`. Container không cần biết gì về QEMU. <!-- ev: C9.12 -->

### 1.4 Platform ARG tự động trong Dockerfile

BuildKit tự định nghĩa các build arg sau: `TARGETPLATFORM`, `TARGETOS`, `TARGETARCH`, `TARGETVARIANT` (platform đích) và `BUILDPLATFORM`, `BUILDOS`, `BUILDARCH`, `BUILDVARIANT` (platform của máy build). <!-- ev: C9.13 -->
Muốn dùng trong một stage, phải khai báo lại bằng `ARG TARGETARCH` (không gán giá trị) trong stage đó. <!-- ev: C9.13 -->
`FROM --platform=$BUILDPLATFORM ...` buộc stage đó chạy native trên máy build, kể cả khi đang build cho platform khác. <!-- ev: C9.14 -->
Podman/Buildah cũng hỗ trợ `--platform` trong `FROM` và các ARG này; mức hỗ trợ từng ARG có thể khác BuildKit, nên kiểm tra với bản Buildah bạn dùng. <!-- ev: C9.15 -->

### 1.5 Góc nhìn Java

- Bytecode trong JAR là portable: cùng một `app.jar` chạy được trên `amd64` và `arm64`. <!-- ev: C9.16 -->
- Nhưng JVM (`java`) là binary native, nên base image chứa JVM phải đúng kiến trúc. Các image chính thức như `eclipse-temurin:21-jre` được phát hành dạng multi-arch, có cả `amd64` và `arm64`. <!-- ev: C9.16 -->
- Thư viện JNI (file `.so` đi kèm trong JAR) cũng là code native. Nếu thư viện chỉ đóng gói `.so` cho `x86_64`, app sẽ lỗi khi load trên `arm64` dù JVM đúng kiến trúc. <!-- ev: C9.16 -->
- Hệ quả hay: với Java, stage Maven có thể chạy native qua `FROM --platform=$BUILDPLATFORM`, vì JAR sinh ra giống nhau cho mọi kiến trúc. Chỉ stage runtime lấy base image theo `TARGETPLATFORM`. <!-- ev: C9.14 -->

**`exec format error`** là thông báo của lỗi `ENOEXEC`: kernel không nhận ra định dạng file được yêu cầu thực thi, ví dụ một binary `amd64` trên node `arm64` không có `binfmt_misc` handler. <!-- ev: C9.17 -->

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

**Trang tải phần mềm tự nhận diện hệ điều hành.**

- Trang có một nút "Download" duy nhất: đó là **tag**.
- Bấm vào, website xem bạn dùng Windows hay macOS rồi đưa file `.exe` hoặc `.dmg`: đó là các **platform manifest**.
- Danh sách "bản nào cho máy nào" mà website tra cứu: đó là **image index**.
- Nếu bạn dùng Linux mà trang chỉ có `.exe` và `.dmg`, trang báo "không có bản cho máy của bạn": đó là lỗi "no matching manifest".
- Nếu bạn tải nhầm `.exe` về Mac bằng link trực tiếp, file tải được nhưng không mở được: đó là `exec format error`.

**Góc Java.** File JAR giống tài liệu PDF: mở được ở mọi máy. Nhưng bộ cài JDK bạn tải từ trang Adoptium thì chia theo hệ điều hành và CPU. Base image dưới JAR của bạn chính là "bộ cài JDK" đó, nên nó cũng phải đúng kiến trúc.

**Giả lập QEMU** giống thuê phiên dịch đọc từng câu: hiểu được, nhưng chậm hơn nhiều so với người bản xứ (native builder).

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Cấu trúc một tag đa kiến trúc:

<!-- ev: C9.3 C9.6 -->
```mermaid
flowchart LR
    T["Tag hello-svc:1.0"] --> I["Image index<br/>digest sha256:idx..."]
    I -->|"platform linux/amd64"| M1["Manifest amd64<br/>digest sha256:aaa..."]
    I -->|"platform linux/arm64/v8"| M2["Manifest arm64<br/>digest sha256:bbb..."]
    M1 --> C1["Config + layers amd64"]
    M2 --> C2["Config + layers arm64"]
```

Luồng pull trên một node `arm64`: <!-- ev: C9.7 -->

<!-- ev: C9.7 C9.9 -->
```mermaid
sequenceDiagram
    participant N as Node arm64 (Podman/containerd)
    participant R as Registry
    N->>R: GET manifest cho tag hello-svc:1.0
    R-->>N: Image index (danh sách platform)
    N->>N: Chọn entry khớp linux/arm64
    alt Có entry arm64
        N->>R: GET manifest theo digest arm64
        N->>R: GET config + layers
    else Không có entry khớp
        N-->>N: Pull thất bại (no matching manifest)
    end
```

## 4. Thực Hành (Hands-on)

Môi trường: Fedora 43, Podman 5.x, image `hello-svc` (Java) từ [6_2_4 Multi-Stage Builds for Java](<./6_2_4 Multi-Stage Builds for Java.md>). Docker chỉ là phần tương đương. <!-- ev: C9.20 -->

### 4.1 Soi một image đa kiến trúc công khai

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C9.18 -->
```bash
# Podman: in index (nếu image không có ở local, Podman hỏi registry)
podman manifest inspect docker.io/library/eclipse-temurin:21-jre

# Docker Buildx: bảng tóm tắt các platform
docker buildx imagetools inspect docker.io/library/eclipse-temurin:21-jre

# skopeo: JSON thô đúng như registry trả về
skopeo inspect --raw docker://docker.io/library/eclipse-temurin:21-jre
```

Trích đoạn output (minh họa, illustrative; digest rút gọn):

```json
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.oci.image.index.v1+json",
  "manifests": [
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:aaa...",
      "size": 1234,
      "platform": { "architecture": "amd64", "os": "linux" }
    },
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:bbb...",
      "size": 1234,
      "platform": { "architecture": "arm64", "os": "linux", "variant": "v8" }
    }
  ]
}
```

### 4.2 Bật giả lập QEMU (chỉ khi cần build `RUN` cho kiến trúc khác)

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only): cài package và đăng ký `binfmt_misc` là thay đổi hệ thống.

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C9.19 -->
```bash
# Fedora 43: package đăng ký handler binfmt_misc qua systemd-binfmt
sudo dnf install qemu-user-static
ls /proc/sys/fs/binfmt_misc/ | grep qemu      # mong đợi có qemu-aarch64

# Thử: chạy container arm64 trên máy amd64
podman run --rm --platform linux/arm64 docker.io/library/alpine:latest uname -m
```

Output minh họa (illustrative): `aarch64`. QEMU user-mode báo kiến trúc được giả lập cho chương trình bên trong. <!-- ev: C9.11 -->

### 4.3 Containerfile tận dụng cross-build cho Java

> ⚠️ Chưa chạy thử (not executed by the squad). Phác thảo; Containerfile thật của `hello-svc` ở 6_2_4 có thể khác.

<!-- ev: C9.13 C9.14 -->
```dockerfile
# Stage build chạy NATIVE trên máy build: không giả lập Maven
FROM --platform=$BUILDPLATFORM docker.io/library/maven:3-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn -q package -DskipTests

# Stage runtime: base image được chọn theo TARGETPLATFORM
FROM docker.io/library/eclipse-temurin:21-jre
ARG TARGETARCH
RUN echo "Building runtime for $TARGETARCH"
COPY --from=build /src/target/*.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

Dòng `RUN echo` trong stage runtime chạy qua QEMU khi build cho kiến trúc khác. Bỏ mọi `RUN` khỏi stage runtime nếu muốn tránh giả lập hoàn toàn. <!-- ev: C9.14 -->

### 4.4 Build hai platform bằng Podman, push lên registry local

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C9.20 C9.21 -->
```bash
# 1. Registry local trên cổng 5000 (HTTP, không TLS)
podman run -d --name registry -p 5000:5000 docker.io/library/registry:2

# 2. Build cả hai platform, gom vào manifest list local "hello-svc:1.0"
podman build --platform linux/amd64,linux/arm64 --manifest hello-svc:1.0 .

# 3. Xem list local: mong đợi 2 entry amd64 + arm64
podman manifest inspect hello-svc:1.0

# 4. Push list VÀ mọi image nó tham chiếu
podman manifest push --all --tls-verify=false hello-svc:1.0 docker://localhost:5000/hello-svc:1.0

# 5. Kiểm tra index trên registry
skopeo inspect --raw --tls-verify=false docker://localhost:5000/hello-svc:1.0
```

Cách ghép thủ công (khi mỗi kiến trúc được build trên một máy native riêng rồi push theo tag riêng):

<!-- ev: C9.21 -->
```bash
podman manifest create hello-svc:1.0
podman manifest add hello-svc:1.0 docker://localhost:5000/hello-svc:1.0-amd64
podman manifest add hello-svc:1.0 docker://localhost:5000/hello-svc:1.0-arm64
podman manifest push --all --tls-verify=false hello-svc:1.0 docker://localhost:5000/hello-svc:1.0
```

### 4.5 Tương đương bằng Docker Buildx

Driver mặc định `docker` lưu vào image store cổ điển của Docker Engine, vốn không chứa được image đa platform. Có hai hướng: tạo builder dùng driver `docker-container`, hoặc bật containerd image store. <!-- ev: C9.22 -->
Một số bản Docker Desktop/Engine mới bật sẵn containerd image store cho cài đặt mới; hãy kiểm tra với bản bạn dùng. <!-- ev: C9.22 -->

> ⚠️ Chưa chạy thử (not executed by the squad). `registry.example.com` là placeholder: builder `docker-container` chạy trong container riêng nên `localhost:5000` của host không tự động là `localhost` của nó.

<!-- ev: C9.23 -->
```bash
# Đăng ký QEMU qua image binfmt (cách trong tài liệu Docker; thay đổi hệ thống)
docker run --privileged --rm tonistiigi/binfmt --install all

# Tạo builder docker-container và dùng nó
docker buildx create --name multi --driver docker-container --use

# Build 2 platform và push index thẳng lên registry
docker buildx build --platform linux/amd64,linux/arm64 \
  -t registry.example.com/team/hello-svc:1.0 --push .

docker buildx imagetools inspect registry.example.com/team/hello-svc:1.0
```

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

**Troubleshooting nhanh**

| Triệu chứng | Nguyên nhân thường gặp | Kiểm tra / sửa |
| :--- | :--- | :--- |
| Pod trên node ARM crash với `exec format error` | Image chỉ có `amd64`, hoặc binary/JNI trong image sai kiến trúc | Soi index; build lại có `linux/arm64` |
| Container chạy chậm bất thường trên laptop | Đang chạy image kiến trúc khác qua QEMU | `podman image inspect --format '{{.Architecture}}' <image>` |
| Pull trên node ARM báo "no matching manifest" | Index thiếu entry `arm64` | `skopeo inspect --raw docker://...` và build thêm platform |

- `podman image inspect --format '{{.Architecture}}' <image>` in ra kiến trúc của image đã có ở local, ví dụ `amd64`. <!-- ev: C9.24 -->
- **Push đè tag bằng image một kiến trúc.** Một job CI chạy `podman push hello-svc:1.0` từ máy `amd64` sẽ đổi tag sang manifest đơn, xóa mất bản `arm64` khỏi tag. Chỉ một quy trình duy nhất được push tag đa kiến trúc. <!-- ev: C9.6 -->
- **Build lại vào cùng manifest list cũ.** `podman build --manifest` thêm entry vào list local nếu list đã tồn tại. Xóa list cũ bằng `podman manifest rm hello-svc:1.0` trước khi build lại để tránh entry trùng. <!-- ev: C9.25 -->
- **Entry `unknown/unknown` trong index.** Buildx mặc định gắn attestation (provenance) vào index dưới dạng manifest có platform `unknown/unknown`. Đây không phải một kiến trúc thật; đừng hoảng khi `manifest inspect` liệt kê nó. Hành vi mặc định này phụ thuộc phiên bản Buildx. <!-- ev: C9.23 -->
- **Giả lập làm build chậm.** Đưa bước nặng (Maven, compile native) vào stage `FROM --platform=$BUILDPLATFORM`. Với cluster lớn, ưu tiên native builder cho từng kiến trúc. <!-- ev: C9.11 C9.14 -->
- **Kiểm tra trước khi deploy.** Trước khi rollout lên node pool hỗn hợp, chạy `manifest inspect` và xác nhận đủ platform. Tạm thời có thể ghim workload vào node `amd64` bằng label `kubernetes.io/arch` trong `nodeSelector` cho tới khi image `arm64` sẵn sàng. <!-- ev: C9.24 -->
- **JNI.** Kiểm tra mọi dependency có `.so` (driver, codec, nén) có bản cho `aarch64` trước khi chuyển sang ARM. <!-- ev: C9.16 -->
- Build đa kiến trúc trong pipeline GitLab: xem [6_6_5 Building and Pushing Container Images in CI](<../6_6 GitLab CI-CD and Release Strategies/6_6_5 Building and Pushing Container Images in CI.md>). Registry API đứng sau các lệnh trên: bài 6_2_8.

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1 (interview, English).** Your pods on new ARM nodes crash with `exec format error`, while the same image runs fine on the old x86 nodes. What happened, and how do you fix the build?

<details><summary>Đáp án</summary>

The tag points to a single `amd64` manifest (or an index without an `arm64` entry that was bypassed), so the ARM node pulled an `amd64` image and the kernel cannot execute its binaries (`ENOEXEC`). Verify with `skopeo inspect --raw docker://<image>` or `docker buildx imagetools inspect <image>`. Fix: build for `linux/amd64,linux/arm64` (`podman build --platform ... --manifest` + `podman manifest push --all`, or `docker buildx build --platform ... --push`), use a multi-arch base image, and check that JNI libraries ship `aarch64` builds. Short-term: pin the workload to `kubernetes.io/arch: amd64` nodes.
</details>

**Câu 2.** Đồng đội build `hello-svc` cho `arm64` trên laptop `amd64` mất 25 phút, gần hết thời gian ở `mvn package`. Bạn sửa Containerfile thế nào?

<details><summary>Đáp án</summary>

Stage Maven đang chạy qua QEMU. Thêm `FROM --platform=$BUILDPLATFORM` cho stage build để Maven chạy native; JAR là bytecode nên dùng được cho mọi kiến trúc. Chỉ stage runtime theo `TARGETPLATFORM`, và nên hạn chế `RUN` trong stage đó.
</details>

**Câu 3.** Bạn deploy bằng digest lấy từ `podman image inspect` trên laptop `amd64`. Node `arm64` lỗi, dù tag gốc là multi-arch. Vì sao?

<details><summary>Đáp án</summary>

Digest đó có thể là digest của platform manifest `amd64`, không phải digest của index. Ghim digest của index (lấy từ `skopeo inspect --raw` hoặc `buildx imagetools inspect`) để giữ khả năng chọn platform.
</details>

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [OCI Image Index Specification](https://github.com/opencontainers/image-spec/blob/main/image-index.md) - Đặc tả chính thức của image index, trường `manifests` và `platform`.
- [Docker Docs: Multi-platform builds](https://docs.docker.com/build/building/multi-platform/) - Chiến lược QEMU, nhiều node native, cross-compilation và yêu cầu về image store.
- [Docker Docs: docker buildx imagetools inspect](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/) - Lệnh soi index trên registry.
- [Podman Docs: podman-manifest-push](https://docs.podman.io/en/latest/markdown/podman-manifest-push.1.html) - Push manifest list và các image nó tham chiếu.
- [Podman Docs: podman-build](https://docs.podman.io/en/latest/markdown/podman-build.1.html) - Tùy chọn `--platform` và `--manifest`.
- [Linux Kernel Docs: binfmt_misc](https://docs.kernel.org/admin-guide/binfmt-misc.html) - Cơ chế đăng ký trình thông dịch theo định dạng file thực thi.
- [QEMU Docs: User Mode Emulation](https://www.qemu.org/docs/master/user/main.html) - Cách QEMU chạy binary Linux của CPU khác.
