# 6_2_11 Building Images in CI

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes  
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_2 Container Image Engineering  
> **Chủ đề**: Đánh đổi khi build image trong CI job: mount Docker socket, Docker-in-Docker (privileged), builder rootless không cần daemon (Buildah/Podman, BuildKit rootless, Kaniko); cache qua registry; chuyển digest sang bước deploy  
> **Phiên bản áp dụng**: Docker Engine 28/29 + Buildx (BuildKit), Podman 5.x / Buildah 1.3x trên Fedora 43; phiên bản cụ thể có thể đã thay đổi, đối chiếu tài liệu ở mục 7  
> **Trạng thái**: Đã viết (WRITE-CTR-6_2_11, 10-12-2026)  
> **Phạm vi**: [Topic README](./README.md#6_2_11-build-image-trong-ci) · **Checkpoint của người học**: [CHECKLIST](../../CHECKLIST.md#6_2-container-image-engineering)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

### 1.1 Bức tranh lớn

Trên máy cá nhân, bạn gõ lệnh build và có image. Trong CI, bản thân job thường đã chạy **bên trong một container** do runner tạo ra. Muốn build image từ bên trong container đó, bạn cần một "động cơ build". Câu hỏi của bài này: động cơ đó nằm ở đâu, và nó cần bao nhiêu quyền trên máy host?

Có ba hướng chính. Mỗi hướng đổi bảo mật lấy tiện lợi theo một cách khác nhau. Bài này chỉ nói phần đánh đổi chung; cách cấu hình cụ thể trên GitLab nằm ở [6_6_5 Building and Pushing Container Images in CI](<../6_6 GitLab CI-CD and Release Strategies/6_6_5 Building and Pushing Container Images in CI.md>).

### 1.2 Vấn đề gốc: lệnh build cần một daemon

- **Daemon** là một tiến trình chạy nền, nhận yêu cầu và làm việc thay cho client. <!-- ev: C11.1 -->
- Lệnh `docker build` chỉ là client: nó gửi build context tới daemon `dockerd`, và daemon (qua BuildKit) mới thực sự chạy các bước trong Dockerfile. <!-- ev: C11.1 -->
- Theo mặc định `dockerd` chạy với quyền root; Docker có chế độ rootless riêng nhưng phải cài đặt và bật thêm. <!-- ev: C11.3 -->

Vậy CI job lấy daemon ở đâu? Ba lựa chọn dưới đây trả lời câu hỏi đó.

### 1.3 Lựa chọn 1: mount Docker socket ("Docker outside of Docker")

- **Docker socket** là file Unix socket mà client dùng để nói chuyện với daemon, thường ở đường dẫn `/var/run/docker.sock`. <!-- ev: C11.4 -->
- Cách làm: chạy container của job với `-v /var/run/docker.sock:/var/run/docker.sock`, để lệnh `docker` trong job điều khiển daemon của chính máy host. <!-- ev: C11.4 -->
- Ai điều khiển được daemon thì gần như có quyền root trên host: tài liệu Docker nói chỉ người dùng tin cậy mới nên được điều khiển daemon, và nhóm `docker` cấp quyền tương đương root. <!-- ev: C11.5 -->
- Ví dụ rủi ro: job có thể chạy `docker run` một container mới, mount thư mục `/` của host vào, rồi sửa file hệ thống của host. <!-- ev: C11.5 -->
- Container do job tạo ra là "anh em" (sibling) chạy trên host, không phải con của container job; mọi job dùng chung image cache, container và network của cùng một daemon. <!-- ev: C11.6 -->

Hệ quả: build nhanh vì cache còn từ job trước, nhưng các job (và các dự án) có thể thấy và đụng vào image, container của nhau.

### 1.4 Lựa chọn 2: Docker-in-Docker (DinD, image `docker:dind`)

- Cách làm: chạy thêm một container `docker:dind` chứa nguyên một `dockerd` riêng; job gọi tới daemon này qua mạng. <!-- ev: C11.7 -->
- Daemon bên trong cần chạy container `--privileged`, vì nó phải tự tạo namespace, cgroup và mount filesystem. <!-- ev: C11.7 -->
- `--privileged` bật toàn bộ Linux capabilities, cho truy cập mọi thiết bị của host, và tắt profile seccomp và AppArmor mặc định. Nói cách khác, gần như mọi lớp bảo vệ đã học ở [6_1_7 Container Security Fundamentals](<../6_1 Container Fundamentals/6_1_7 Container Security Fundamentals.md>) bị gỡ bỏ. <!-- ev: C11.8 -->
- Kết nối client tới daemon DinD nên dùng TLS: image `docker:dind` tự sinh chứng chỉ khi biến `DOCKER_TLS_CERTDIR` được đặt, và lắng nghe TLS ở cổng `2376` (cổng `2375` là không mã hoá). <!-- ev: C11.9 -->
- Mỗi job thường có một daemon DinD mới với kho image trống, nên cache layer bị mất ("cold cache") trừ khi bạn kéo cache về từ registry. <!-- ev: C11.10 -->

### 1.5 Lựa chọn 3: builder không cần daemon, chạy rootless

**Rootless** nghĩa là tiến trình build chạy dưới một user thường, không phải root của host. Cơ chế nền là **user namespace**: UID 0 ("root") bên trong namespace được ánh xạ tới một UID thường bên ngoài. <!-- ev: C11.11 -->

- File `/etc/subuid` và `/etc/subgid` cấp cho mỗi user một dải UID/GID phụ (subordinate), ví dụ `ci:100000:65536`; các công cụ setuid `newuidmap` và `newgidmap` dùng dải này để dựng bảng ánh xạ. <!-- ev: C11.12 -->

Các công cụ chính:

- **Buildah / `podman build`**: build image từ Dockerfile mà không có daemon thường trực. Khi chạy bên trong một container, Buildah thường dùng `--isolation chroot` vì không tạo được container lồng đầy đủ. <!-- ev: C11.13 -->
- **Storage driver** (cách lưu layer trên đĩa) là điểm hay vướng khi chạy trong container: `vfs` chạy ở gần như mọi nơi nhưng chép đầy đủ mỗi layer nên chậm và tốn đĩa; `overlay` nhanh hơn nhưng cần kernel cho phép overlay trong user namespace, hoặc dùng `fuse-overlayfs` (cần thiết bị `/dev/fuse`). <!-- ev: C11.14 -->
- **BuildKit rootless**: dự án BuildKit cung cấp image `moby/buildkit:rootless` và script `buildctl-daemonless.sh` (khởi động `buildkitd` tạm thời cho một lần build rồi tắt). Tài liệu `rootless.md` mô tả rằng khi chạy trong container không privileged, bạn vẫn phải nới seccomp/AppArmor hoặc tắt process sandbox của worker. <!-- ev: C11.15 -->
- **Kaniko**: chạy các lệnh Dockerfile ngay trong userspace của container executor, không cần daemon và không cần `--privileged`. Kho mã gốc của Google đã được lưu trữ (archived) trong năm 2025 theo hiểu biết của bài viết; hãy mở trực tiếp kho GitHub và trang docs.gitlab.com để xem trạng thái và khuyến nghị hiện tại. <!-- ev: C11.16 C11.17 -->

Chi tiết bên trong của build không daemon (namespace, chroot, snapshot) nằm ở [6_6_5_1 Container Lifecycle and Daemonless Build Internals](<../6_6 GitLab CI-CD and Release Strategies/6_6_5_1 Container Lifecycle and Daemonless Build Internals.md>).

### 1.6 Bảng đánh đổi

<!-- ev: C11.5 C11.8 C11.10 C11.18 -->
| Tiêu chí | Socket mount | DinD (privileged) | Buildah/Podman rootless | BuildKit rootless | Kaniko |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Cần privileged? | Không, nhưng socket ≈ root host | Có | Không (cần user namespace) | Không, nhưng phải nới seccomp/AppArmor | Không |
| Rủi ro host | Cao nhất | Cao | Thấp | Thấp | Thấp |
| Cache giữa các job | Có sẵn (chung daemon) | Mất, phải lấy từ registry | Lấy từ registry | Lấy từ registry | Lấy từ registry |
| `RUN --mount` (cache, secret) | Có (BuildKit) | Có (BuildKit) | Có ở bản Buildah mới | Có | Hạn chế |
| Độ phức tạp vận hành | Thấp | Trung bình (TLS, service) | Trung bình (subuid, storage) | Trung bình | Thấp, nhưng tương lai dự án không chắc |

Cột `RUN --mount` cho thấy vì sao builder không phải BuildKit có thể không build được một Dockerfile dùng cú pháp BuildKit mới. <!-- ev: C11.18 -->

### 1.7 Cache trong CI tạm thời

Runner CI thường xoá môi trường sau mỗi job, nên layer cache (xem [6_2_3 Layer Caching](<./6_2_3 Layer Caching.md>)) biến mất. Cách phổ biến là **đưa cache lên registry** rồi kéo về ở job sau:

- Buildx: `--cache-to type=registry,ref=<repo>:buildcache,mode=max` đẩy cache lên, `--cache-from type=registry,ref=<repo>:buildcache` lấy cache về. `mode=min` (mặc định) chỉ xuất layer của image cuối; `mode=max` xuất cả layer của các stage trung gian. <!-- ev: C11.19 -->
- Driver `docker` mặc định của Buildx không xuất được registry cache, trừ khi bật containerd image store; trong CI thường tạo builder với driver `docker-container`. <!-- ev: C11.20 -->
- Podman/Buildah: `podman build --layers --cache-from <repo> --cache-to <repo>` đẩy và kéo layer trung gian qua một repository. Tính năng này có từ các bản Podman 4.x / Buildah 1.2x; hãy xem `podman build --help` trên máy bạn để chắc chắn. <!-- ev: C11.21 -->

### 1.8 Ghi lại digest, không phải tag

Tag (như `:1.4.0`) có thể bị trỏ lại sang image khác; **digest** (`sha256:...`) là hash của manifest nên gắn chặt với đúng nội dung đã push (ngữ nghĩa digest xem bài 6_2_7). Vì vậy bước push nên ghi digest ra file, và bước deploy dùng `<repo>@sha256:...`: <!-- ev: C11.2 -->

- `podman push --digestfile <file>` ghi digest của manifest đã push vào file. <!-- ev: C11.22 -->
- `docker buildx build --push --metadata-file <file>` ghi file JSON có khoá `containerimage.digest`. <!-- ev: C11.23 -->
- Cẩn thận: `--iidfile` ghi **image ID** (digest của config cục bộ), không phải digest của manifest trên registry. <!-- ev: C11.24 -->

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Bạn có nền Java, nên hãy nghĩ tới JDBC.

- **Lệnh `docker build` giống một JDBC client.** Tự nó không làm gì được. Nó cần một database server (ở đây là `dockerd`) phía sau.
- **Mount socket** giống như đưa cho CI job **mật khẩu root của DBA** vào server production. Job chạy nhanh, dùng chung dữ liệu, nhưng nó cũng có thể xoá bảng của dự án khác.
- **DinD** giống như cài nguyên một database server riêng bên trong căn phòng của job. Nghe an toàn hơn, nhưng để cài được, bạn phải xin **chủ nhà đưa chìa khoá phá tường** (privileged). Và mỗi lần thuê phòng mới, database trống trơn (cold cache).
- **Buildah / BuildKit rootless** giống như **database nhúng H2**: thư viện chạy ngay trong tiến trình của bạn, không cần server chạy bằng root.
- **Registry cache** giống như lưu kết quả query vào một cache dùng chung, để lần chạy sau không phải tính lại từ đầu.
- **Digest thay vì tag** giống như ghi lại **số phiên bản bản ghi** thay vì chỉ ghi "bản mới nhất": người sau lấy đúng thứ bạn đã kiểm tra.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

### 3.1 Ba cách lấy "động cơ build"

```mermaid
flowchart TB
    subgraph HOST["Máy host của runner"]
        D["dockerd (root)"]
        subgraph J1["Job A: socket mount"]
            C1["docker CLI"]
        end
        subgraph J2["Job B: DinD"]
            C2["docker CLI"] -->|"TLS :2376"| DD["dockerd riêng (privileged)"]
        end
        subgraph J3["Job C: rootless"]
            B3["buildah / buildctl-daemonless.sh<br/>(user namespace)"]
        end
    end
    C1 -->|"/var/run/docker.sock = quyền root host"| D
    REG[("Registry: image + cache")]
    D --> REG
    DD --> REG
    B3 --> REG
```

### 3.2 Luồng pipeline chung (không phụ thuộc công cụ CI)

```mermaid
sequenceDiagram
    participant B as build
    participant T as test
    participant S as scan
    participant P as push
    participant R as Registry
    participant DE as deploy
    B->>R: kéo cache (--cache-from)
    B->>B: build image (rootless)
    B->>R: đẩy cache (--cache-to)
    B->>T: image cục bộ / tag tạm
    T->>S: test đạt
    S->>P: scan đạt (bài 6_2_6)
    P->>R: push image
    R-->>P: digest sha256:...
    P->>DE: file digest (artifact)
    DE->>DE: deploy repo@sha256:...
```

Điểm mấu chốt của sơ đồ: bước deploy **không đọc tag**, nó nhận digest đã được ghi ở bước push.

---

## 4. Thực Hành (Hands-on)

> Môi trường giả định: Fedora 43, Podman 5.x, Buildah 1.3x, Docker Engine + Buildx chỉ dùng cho mục 4.2. Thư mục hiện tại chứa Dockerfile của `shared/hello-svc`. Registry `registry.example.com` là địa chỉ giả, thay bằng registry lab của bạn. Không dùng mật khẩu thật trong lệnh; trong CI, credential đến từ biến bí mật.

### 4.1 Podman rootless: build với registry cache, push, ghi digest

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C11.21 C11.22 -->
```bash
# Biến dùng chung cho cả bài (ví dụ)
REPO=registry.example.com/lab/hello-svc
TAG=ci-001

# 1. Đăng nhập: mật khẩu đọc từ stdin, lấy từ biến bí mật của CI
echo "$REGISTRY_TOKEN" | podman login --username ci-bot --password-stdin registry.example.com

# 2. Build: kéo cache cũ, đẩy layer trung gian mới lên repo cache
podman build --layers \
  --cache-from "$REPO/cache" \
  --cache-to   "$REPO/cache" \
  -t "$REPO:$TAG" .

# 3. Push và ghi digest ra file
podman push --digestfile image.digest "$REPO:$TAG"

# 4. Tạo tham chiếu bất biến cho bước deploy
echo "$REPO@$(cat image.digest)" > image-ref.txt
cat image-ref.txt
```

Ví dụ output (minh hoạ, không phải kết quả thật):

```text
registry.example.com/lab/hello-svc@sha256:3f1c...e9a2
```

File tham chiếu vừa tạo là thứ bạn chuyển cho job deploy (dưới dạng artifact của CI). Job deploy dùng chuỗi này, không dùng tag.

### 4.2 Buildx (BuildKit) với registry cache và metadata

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C11.19 C11.20 C11.23 -->
```bash
# Builder dùng driver docker-container để xuất được registry cache
docker buildx create --name ci-builder --driver docker-container --use

docker buildx build \
  --cache-from "type=registry,ref=$REPO:buildcache" \
  --cache-to   "type=registry,ref=$REPO:buildcache,mode=max" \
  --metadata-file build-meta.json \
  --push -t "$REPO:$TAG" .

# Đọc digest từ file metadata (cần jq)
jq -r '."containerimage.digest"' build-meta.json
```

Ví dụ output (minh hoạ): một chuỗi dạng sha256:3f1c...e9a2.

### 4.3 Mô phỏng "CI container" chạy build rootless trên máy bạn

Mục tiêu: thấy Buildah chạy **bên trong** một container, không có daemon, không chạy chế độ privileged.

> ⚠️ Chưa chạy thử (not executed by the squad)  
> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)

<!-- ev: C11.13 C11.14 -->
```bash
# Chạy bằng user thường (rootless Podman trên host)
podman run --rm \
  --device /dev/fuse \
  -v "$PWD":/src:Z -w /src \
  quay.io/buildah/stable \
  buildah build --isolation chroot --storage-driver vfs -t hello-svc:sim .
```

Nếu lệnh lỗi, xem mục 5.2. Đổi `--storage-driver vfs` thành `overlay` để so sánh thời gian build. <!-- ev: C11.14 -->

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

### 5.1 Thực tiễn nên làm

- **Tránh mount socket trên runner dùng chung.** Một job xấu (hoặc một dependency bị chiếm quyền) có thể chiếm cả host. <!-- ev: C11.5 -->
- **Tránh DinD privileged trên runner dùng chung**; nếu buộc phải dùng, dành riêng runner cho dự án tin cậy và bật TLS. Cấu hình privileged của runner xem [6_6_4 GitLab Runner Architecture and Registration](<../6_6 GitLab CI-CD and Release Strategies/6_6_4 GitLab Runner Architecture and Registration.md>). <!-- ev: C11.8 C11.9 -->
- **Ưu tiên builder rootless**, đưa cache về qua registry, và tách repo cache khỏi repo image chính để dễ dọn dẹp.
- **Đẩy digest, không đẩy tag**, sang bước deploy. Ký và quét image ở bài 6_2_6; build đa kiến trúc ở bài 6_2_9.
- **Kaniko**: nếu pipeline cũ còn dùng, hãy lên kế hoạch kiểm tra lại vì kho gốc đã archived (xem mục 1.5). <!-- ev: C11.17 -->

### 5.2 Gỡ lỗi build rootless trong container (mức khái niệm)

<!-- ev: C11.12 C11.14 C11.25 -->
| Triệu chứng | Nguyên nhân thường gặp | Hướng xử lý |
| :--- | :--- | :--- |
| `potentially insufficient UIDs or GIDs available in user namespace` | Dải trong `/etc/subuid` / `/etc/subgid` quá nhỏ so với UID/GID chủ sở hữu file trong image | Cấp dải lớn hơn (ví dụ 65536), rồi chạy `podman system migrate` |
| Lỗi mount liên quan `fuse-overlayfs` hoặc không thấy `/dev/fuse` | Container CI không được cấp thiết bị FUSE | Thêm `--device /dev/fuse`, hoặc chuyển sang `vfs` (chậm hơn) |
| `unshare` / tạo user namespace báo `operation not permitted` | Profile seccomp (hoặc chính sách của host) chặn tạo namespace | Dùng profile seccomp cho phép, kiểm tra host có bật user namespace không; tránh vội dùng `--privileged` |

Thông báo lỗi chính xác có thể khác giữa các phiên bản Podman/Buildah; hãy đọc nguyên văn lỗi và đối chiếu tutorial rootless ở mục 7. <!-- ev: C11.25 -->

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1.** Nhóm bạn mount `/var/run/docker.sock` vào mọi job để build nhanh. Một bạn nói: "Container job không chạy privileged nên an toàn." Bạn phản biện thế nào?

<details><summary>Đáp án</summary>

Không privileged không có nghĩa là an toàn. Ai gọi được daemon thì có thể ra lệnh cho daemon (đang chạy root) tạo một container mới, mount `/` của host vào và sửa bất cứ thứ gì. Socket chính là quyền root của host. Ngoài ra mọi job dùng chung cache, image và container của daemon đó, nên các dự án có thể ảnh hưởng nhau.

</details>

**Câu 2.** Sau khi chuyển từ socket mount sang builder rootless, thời gian build tăng từ 1 phút lên 6 phút. Vì sao, và sửa thế nào?

<details><summary>Đáp án</summary>

Trước đây cache layer nằm sẵn trên daemon của host. Builder rootless trong job tạm thời bắt đầu với kho trống mỗi lần (cold cache). Cách sửa: đưa cache lên registry (`--cache-to` / `--cache-from` với Buildx hoặc Podman), dùng `mode=max` nếu Dockerfile multi-stage. Kiểm tra thêm storage driver: `vfs` chậm hơn `overlay` đáng kể.

</details>

**Question 3 (interview, English).** *Why is Docker-in-Docker considered risky on shared CI runners, and what would you use instead?*

<details><summary>Đáp án</summary>

DinD needs the container to run with `--privileged`, which enables all capabilities, gives access to all host devices and disables the default seccomp and AppArmor profiles. A compromised job on a shared runner can then escape to the host and reach other projects' jobs. It also starts with a cold cache every job. Instead, use a daemonless, rootless builder (Buildah or `podman build` with user namespaces, or BuildKit rootless), bring the cache back through a registry cache, and pass the pushed digest, not a tag, to the deploy stage.

</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [Docker Engine security: Docker daemon attack surface](https://docs.docker.com/engine/security/#docker-daemon-attack-surface) - Docker Docs về lý do chỉ người dùng tin cậy mới được điều khiển daemon.
- [Rootless mode](https://docs.docker.com/engine/security/rootless/) - Docker Docs về chạy `dockerd` không cần root.
- [Registry cache backend](https://docs.docker.com/build/cache/backends/registry/) - Docker Docs về `--cache-to` / `--cache-from type=registry` và `mode=max`.
- [Cache storage backends](https://docs.docker.com/build/cache/backends/) - Docker Docs về các backend cache và giới hạn của driver `docker`.
- [podman-build](https://docs.podman.io/en/latest/markdown/podman-build.1.html) - Podman Docs về `--layers`, `--cache-from`, `--cache-to`, `--isolation`.
- [podman-push](https://docs.podman.io/en/latest/markdown/podman-push.1.html) - Podman Docs về `--digestfile`.
- [Podman rootless tutorial](https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md) - Tier-2, hướng dẫn `/etc/subuid`, `/etc/subgid`, storage rootless.
- [BuildKit rootless mode](https://github.com/moby/buildkit/blob/master/docs/rootless.md) - Tier-2, `moby/buildkit:rootless` và `buildctl-daemonless.sh`.
- [Kaniko repository](https://github.com/GoogleContainerTools/kaniko) - Tier-2, kiểm tra trạng thái archived hiện tại.
- [user_namespaces(7)](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) - Man page Linux về user namespace và ánh xạ UID/GID.
- [Use Docker to build Docker images (GitLab)](https://docs.gitlab.com/ci/docker/using_docker_build/) - Chỉ để tham khảo; phần GitLab thuộc bài 6_6_5.
