# 6_2_6 Image Security

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes  
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_2 Container Image Engineering  
> **Chủ đề**: Image chạy với quyền tối thiểu, không chứa secret, và chứng minh được nội dung lẫn nguồn gốc (scan, SBOM, chữ ký)  
> **Phiên bản áp dụng**: Podman 5.x (Fedora 43), Docker Engine có BuildKit, Trivy và Grype bản hiện hành, cosign v2.x  
> **Trạng thái**: Đã viết (WRITE-CTR-6_2_6, 10-12-2026)  
> **Phạm vi**: [Topic README](./README.md#6_2_6-bảo-mật-image) · **Checkpoint của người học**: [CHECKLIST](../../CHECKLIST.md#6_2-container-image-engineering)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

**Bức tranh lớn.** Một image là gói phần mềm bạn giao cho người khác chạy. Nếu image chạy bằng root, có nhiều gói thừa, giấu một token trong lớp cũ, hoặc không ai biết ai đã build nó, thì một lỗ hổng nhỏ trong app sẽ thành sự cố lớn. Bài này gom bốn thói quen: **quyền tối thiểu khi chạy**, **không secret trong layer**, **biết image chứa gì** (scan + SBOM), **chứng minh ai build** (ký theo digest). Cơ chế cô lập của kernel (namespaces, capabilities, seccomp) nằm ở [6_1_7 Container Security Fundamentals](<../6_1 Container Fundamentals/6_1_7 Container Security Fundamentals.md>); chọn base image nằm ở bài 6_2_5.

> **Ví dụ xuyên suốt**: service Java `hello-svc`. Lúc build, Maven cần một file `settings.xml` chứa token để tải thư viện từ repository nội bộ.

### 1.1 Chạy bằng user không phải root, dạng UID số

- Nếu Dockerfile không có `USER`, process trong container chạy bằng root (UID 0). <!-- ev: C6.1 -->
- `USER` ghi user (và group nếu có) vào cấu hình image, và áp dụng cho các lệnh `RUN`, `CMD`, `ENTRYPOINT` phía sau (xem [6_2_1 Dockerfile Instructions](<./6_2_1 Dockerfile Instructions.md>)). <!-- ev: C6.2 -->
- **Vì sao dùng số (`USER 10001:10001`) thay vì tên (`USER app`)?** Kubernetes có trường `runAsNonRoot: true`. Khi bật, kubelet chỉ khởi động container nếu chứng minh được user khác UID 0. Nếu image khai báo user bằng **tên**, kubelet không tra được UID và từ chối chạy container. Phần cấu hình Pod (`securityContext`) thuộc bài [6_7_2 Bảo Mật Pod](<../6_7 Kubernetes Security Scheduling and Scaling/6_7_2 Bảo Mật Pod.md>). <!-- ev: C6.3 -->
- **Quyền sở hữu file.** File chép bằng `COPY` mặc định thuộc UID 0, GID 0. <!-- ev: C6.4 -->
  `COPY --chown=10001:10001 ...` gán chủ sở hữu ngay khi chép, không cần thêm một lớp `RUN chown`. Nếu dùng tên user trong `--chown`, image phải có `/etc/passwd` và `/etc/group` chứa tên đó; dạng số thì không cần. <!-- ev: C6.4 -->
- **Port dưới 1024.** Trên Linux, bind port nhỏ hơn 1024 đòi hỏi capability `CAP_NET_BIND_SERVICE`; user thường không có. <!-- ev: C6.5 -->
  Ngưỡng này do sysctl `net.ipv4.ip_unprivileged_port_start` quyết định, mặc định là 1024; một số runtime hạ nó trong network namespace của container, nhưng đừng dựa vào điều đó. <!-- ev: C6.5 -->
  Cách đơn giản và phổ biến: app nghe `8080`, rồi map ra port 80 ở tầng ngoài (port mapping, Service, Ingress). <!-- ev: C6.5 -->

### 1.2 Image tối thiểu

Mỗi gói cài thêm (curl, gcc, shell, trình quản lý gói) là thêm mã có thể có lỗ hổng, và thêm công cụ cho kẻ tấn công dùng nếu chúng chiếm được process. Vì vậy stage chạy (runtime stage) chỉ nên chứa app và thứ app cần lúc chạy. Không có shell và package manager thì kẻ xâm nhập khó tải thêm công cụ. Build nhiều stage giúp tách công cụ build khỏi runtime; image "distroless" là một lựa chọn cho stage chạy.

### 1.3 Secret trong layer: vì sao `rm` không cứu được

- Mỗi layer của image là một bản tar chứa **phần thay đổi** của filesystem so với lớp dưới. <!-- ev: C6.6 -->
- Xóa file ở lớp sau không sửa lớp trước: lớp sau chỉ thêm một file đánh dấu "whiteout" tên `.wh.<tên-file>`. Bytes gốc vẫn nằm trong tar của lớp trước, và ai có image đều tải được lớp đó. <!-- ev: C6.6 -->
  Chi tiết về layer và overlay filesystem: [6_1_4 Images Layers and Overlay Filesystem](<../6_1 Container Fundamentals/6_1_4 Images Layers and Overlay Filesystem.md>).
- Giá trị `ENV` được lưu trong cấu hình image; `podman image inspect` hiện ra ngay. <!-- ev: C6.7 -->
- Giá trị `ARG` dùng trong `RUN` có thể hiện trong lịch sử image (`history`); tài liệu Docker khuyến cáo không truyền secret bằng build argument. <!-- ev: C6.8 -->

**Khuyến nghị (best practice):** không bao giờ để secret trong bất kỳ layer nào của image. Nếu lỡ đẩy image có secret lên registry, coi secret đó đã lộ và thu hồi (rotate) nó; xóa image không đủ.

### 1.4 Build secret: secret chỉ tồn tại trong một lệnh `RUN`

- `RUN --mount=type=secret,id=<id>` gắn secret vào container build **chỉ trong thời gian chạy lệnh `RUN` đó**; nội dung không được ghi vào layer. <!-- ev: C6.9 -->
- Mặc định secret xuất hiện dưới dạng file `/run/secrets/<id>`. <!-- ev: C6.9 -->
- Phía Docker: `docker build --secret id=<id>,src=<file>`; tính năng này cần BuildKit, builder mặc định từ Docker Engine 23.0. <!-- ev: C6.10 -->
- Phía Podman: `podman build --secret id=<id>,src=<file>` với cùng cú pháp `RUN --mount=type=secret` trong Containerfile. <!-- ev: C6.11 -->
- Nếu build cần SSH (ví dụ `git clone` repo riêng), dùng `RUN --mount=type=ssh` kèm `docker build --ssh default`; khóa SSH không bị chép vào image. <!-- ev: C6.12 -->

### 1.5 Quét lỗ hổng (vulnerability scanning)

- Scanner như Trivy hay Grype đọc image, tìm **gói hệ điều hành** (từ cơ sở dữ liệu của dpkg, rpm, apk) và **gói ngôn ngữ** (từ lockfile, file JAR, `package-lock.json`...), rồi đối chiếu tên + phiên bản với cơ sở dữ liệu lỗ hổng (CVE). <!-- ev: C6.13 -->
- **Điểm mù:** file nhị phân chép thẳng vào image (tải bằng `curl`, build tay) không có metadata gói, nên scanner thường không nhận ra nó và không báo CVE của nó. <!-- ev: C6.14 -->
- `trivy image --severity HIGH,CRITICAL --exit-code 1 <image>` chỉ báo lỗi mức cao và trả mã thoát 1 khi có phát hiện, dùng làm cổng chặn (gate) trong CI. <!-- ev: C6.15 -->
- `--ignore-unfixed` bỏ qua lỗ hổng chưa có bản vá. <!-- ev: C6.16 -->
- Grype là lựa chọn thay thế: `grype <image> --fail-on high` trả lỗi khi có lỗ hổng từ mức high trở lên. <!-- ev: C6.17 -->
  Cách gắn gate vào pipeline GitLab thuộc bài [6_6_6 Testing and Quality Gates in CI](<../6_6 GitLab CI-CD and Release Strategies/6_6_6 Testing and Quality Gates in CI.md>).

**Phân loại (triage) khi báo cáo dài:** (1) có bản vá chưa? Có thì nâng gói hoặc nâng base image, thường xóa được nhiều CVE một lần. (2) Gói đó có thực sự được dùng lúc chạy không, hay chỉ nằm trong công cụ build? Nếu chỉ ở build, build nhiều stage loại nó khỏi runtime. (3) Đoạn mã lỗi có đi tới được từ app không (reachability)? (4) Với CVE chưa vá hoặc không khai thác được, ghi lý do chấp nhận rủi ro có thời hạn, đừng chỉ tắt cảnh báo.

### 1.6 SBOM: danh sách thành phần

SBOM (Software Bill of Materials) là danh sách mọi gói và phiên bản có trong image, giống bảng thành phần in trên bao bì thực phẩm. Khi một CVE mới công bố, bạn tra SBOM để biết image nào bị ảnh hưởng, không cần quét lại toàn bộ.

- Hai định dạng phổ biến: **SPDX**, dự án của Linux Foundation, đã thành chuẩn ISO/IEC 5962:2021. <!-- ev: C6.18 -->
- **CycloneDX**, dự án của OWASP. <!-- ev: C6.19 -->
- Trivy sinh SBOM bằng `--format cyclonedx` hoặc `--format spdx-json`, ghi ra file bằng `--output`. <!-- ev: C6.20 -->
- Nên lưu SBOM cạnh image trong registry, gắn với digest, ví dụ bằng `cosign attest --type cyclonedx`, để SBOM luôn khớp đúng bản image. <!-- ev: C6.25 -->

### 1.7 Ký image theo digest

- Tag (`:1.0`) có thể bị trỏ sang image khác; digest (`sha256:...`) là băm của nội dung nên ứng với đúng một bản. Vì vậy cosign ký **digest**. Ngữ nghĩa digest học kỹ ở bài 6_2_7. <!-- ev: C6.24 -->
- **Cặp khóa (key pair):** `cosign generate-key-pair` tạo `cosign.key` (khóa riêng, mã hóa bằng mật khẩu) và `cosign.pub`; ký bằng `cosign sign --key`, kiểm tra bằng `cosign verify --key`. <!-- ev: C6.21 -->
- **Keyless (Sigstore):** bạn đăng nhập OIDC, Fulcio cấp một chứng chỉ ngắn hạn gắn với danh tính đó, chữ ký được ghi vào Rekor, một sổ cái công khai chỉ ghi thêm (transparency log). <!-- ev: C6.22 -->
- Khi verify keyless, phải nêu danh tính mong đợi bằng `--certificate-identity` và `--certificate-oidc-issuer`. <!-- ev: C6.23 -->
- Ép cluster chỉ chạy image đã ký (admission policy) thuộc bài [6_7_4 Bảo Vệ Secret và Chuỗi Cung Ứng](<../6_7 Kubernetes Security Scheduling and Scaling/6_7_4 Bảo Vệ Secret và Chuỗi Cung Ứng.md>).

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

- **Secret trong layer = mật khẩu commit vào Git.** Bạn commit file chứa mật khẩu, commit sau xóa nó. `git log -p` vẫn hiện mật khẩu, vì lịch sử Git chỉ ghi thêm. Layer image cũng vậy: `RUN rm` ở lớp sau chỉ che file đi.
- **Build secret = thợ mượn chìa khóa kho.** Thợ mượn chìa để lấy vật liệu, trả lại ngay khi xong việc. Chìa không bao giờ nằm trong ngôi nhà giao cho khách.
- **Non-root = nhân viên ca đêm chỉ có thẻ ra vào tầng mình.** Nếu thẻ bị đánh cắp, kẻ trộm cũng chỉ vào được tầng đó, không phải cả tòa nhà.
- **SBOM = bảng thành phần trên hộp sữa.** Khi có thông báo thu hồi một nguyên liệu, bạn đọc nhãn là biết hộp nào bị ảnh hưởng.
- **Ký image = tag Git có chữ ký, hoặc file JAR có chữ ký.** Nó chứng minh ai đã tạo ra **đúng những bytes này**, không phải "một thứ tên là 1.0".

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Luồng an toàn cho ví dụ xuyên suốt, từ build tới lúc triển khai:

```mermaid
flowchart LR
    S["settings.xml (token)<br/>trên máy build"] -- "--secret id=maven_settings" --> B
    subgraph B["Build (BuildKit / Buildah)"]
      R["RUN --mount=type=secret<br/>/run/secrets/maven_settings<br/>(chỉ trong lệnh RUN)"] --> L["Layers: không có token"]
    end
    L --> I["Image runtime<br/>USER 10001:10001"]
    I --> SC{"trivy image<br/>--exit-code 1"}
    SC -- "có HIGH/CRITICAL" --> X["Dừng pipeline, triage"]
    SC -- "đạt" --> SB["SBOM CycloneDX"]
    SB --> P["Push registry<br/>→ lấy digest"]
    P --> SG["cosign sign @sha256:..."]
    SG --> V["Lúc deploy: cosign verify @sha256:..."]
```

So sánh hai cách đưa token vào build:

| | Secret chép bằng `COPY` rồi `rm` | Build secret (`--mount=type=secret`) |
| :--- | :--- | :--- |
| Token nằm trong layer? | Có, trong lớp `COPY` | Không |
| Lớp sau | Thêm whiteout `.wh.settings.xml` | Không có gì để xóa |
| Lộ qua `podman save` | Có | Không |

---

## 4. Thực Hành (Hands-on)

> **Môi trường**: Fedora 43, Podman 5.x; lệnh `docker` tương đương ghi kèm khi khác. Không dùng token thật trong ví dụ.

### 4.1 Trước: token bị "nướng" vào image, chạy bằng root

> ⚠️ Chưa chạy thử (not executed by the squad)

```dockerfile
# Containerfile.bad — KHÔNG làm theo
FROM maven:3.9-eclipse-temurin-21
WORKDIR /src
COPY settings.xml /root/.m2/settings.xml   # chứa token → nằm trong layer này
COPY . .
RUN mvn -q package && rm /root/.m2/settings.xml   # chỉ thêm whiteout
CMD ["java", "-jar", "target/hello-svc.jar"]       # không có USER → chạy root
```

Kẻ có image lấy lại token như sau (minh họa cơ chế, output là ví dụ):

> ⚠️ Chưa chạy thử (not executed by the squad)

```bash
podman build -f Containerfile.bad -t hello-svc:bad .
podman history --no-trunc hello-svc:bad      # xem từng lệnh đã tạo layer
podman save -o bad.tar hello-svc:bad         # docker save -o bad.tar hello-svc:bad
mkdir bad && tar -xf bad.tar -C bad
# Mỗi layer là một tar: tìm layer còn chứa settings.xml
for f in $(find bad -type f); do
  tar -tf "$f" 2>/dev/null | grep -q 'settings.xml' && echo "found in $f"
done
# Ví dụ output (minh họa):
# found in bad/3f1c...e9.tar    ← lớp COPY, còn nguyên file
# found in bad/8a7b...42.tar    ← lớp RUN, chỉ có .wh.settings.xml
```

### 4.2 Sau: build secret + runtime non-root

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C6.9 C6.2 C6.4 -->
```dockerfile
# Containerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY . .
# Secret chỉ có mặt trong lệnh RUN này, tại /run/secrets/maven_settings
RUN --mount=type=secret,id=maven_settings \
    mvn -q -s /run/secrets/maven_settings package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build --chown=10001:10001 /src/target/hello-svc.jar app.jar
USER 10001:10001          # UID số → runAsNonRoot kiểm tra được
EXPOSE 8080               # port > 1024, không cần CAP_NET_BIND_SERVICE
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

<!-- ev: C6.11 C6.10 -->
```bash
# Podman 5.x
podman build --secret id=maven_settings,src=$HOME/.m2/settings.xml -t hello-svc:1.0 .
# Docker (BuildKit)
docker build --secret id=maven_settings,src=$HOME/.m2/settings.xml -t hello-svc:1.0 .
```

Kiểm tra user trong cấu hình image và lịch sử không còn token:

<!-- ev: C6.2 -->
```bash
podman image inspect --format '{{.Config.User}}' hello-svc:1.0   # docker image inspect ... tương tự
# Ví dụ output (minh họa): 10001:10001
podman history --no-trunc hello-svc:1.0 | grep -i token          # kỳ vọng: không có dòng nào
```

### 4.3 Quét lỗ hổng và sinh SBOM bằng Trivy

Để Trivy đọc image local của Podman mà không cần socket, xuất image ra file rồi quét file đó (`--input`). <!-- ev: C6.15 -->

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C6.15 C6.16 C6.20 -->
```bash
podman save -o hello.tar hello-svc:1.0
# Cổng chặn: thoát mã 1 nếu có HIGH/CRITICAL đã có bản vá
trivy image --input hello.tar --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1
echo "exit code: $?"
# SBOM CycloneDX
trivy image --input hello.tar --format cyclonedx --output sbom.cdx.json
```

Thay thế bằng Grype: `grype hello-svc:1.0 --fail-on high`. <!-- ev: C6.17 -->

### 4.4 Ký và kiểm tra theo digest bằng cosign v2.x

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only): lệnh push và ký ghi dữ liệu lên registry.  
> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C6.21 -->
```bash
REG=registry.example.com/team/hello-svc
podman push --digestfile digest.txt hello-svc:1.0 $REG:1.0
DIGEST=$(cat digest.txt)                    # dạng sha256:...
cosign generate-key-pair                    # tạo cosign.key + cosign.pub, hỏi mật khẩu
cosign sign --key cosign.key $REG@$DIGEST   # nếu báo lỗi xác thực: cosign login <registry>
cosign verify --key cosign.pub $REG@$DIGEST
```

Keyless (mở trình duyệt để đăng nhập OIDC khi ký):

<!-- ev: C6.22 C6.23 -->
```bash
cosign sign $REG@$DIGEST
cosign verify \
  --certificate-identity=dev@example.com \
  --certificate-oidc-issuer=https://accounts.google.com \
  $REG@$DIGEST
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

- **`rm` trong cùng Dockerfile không xóa secret.** Muốn xóa phải build lại image không có secret; secret đã đẩy lên registry thì phải rotate. <!-- ev: C6.6 -->
- **`ENV`/`ARG` không phải nơi cho mật khẩu.** Cả hai để lại dấu vết trong cấu hình hoặc lịch sử image. <!-- ev: C6.7 C6.8 -->
- **`USER app` làm Pod không khởi động** khi cluster bật `runAsNonRoot`. Dùng UID số. <!-- ev: C6.3 -->
- **Quên `--chown`:** app chạy bằng UID 10001 nhưng file thuộc root, nên không ghi được log hay file tạm. Chỉ cấp quyền ghi cho thư mục thật sự cần. <!-- ev: C6.4 -->
- **Scan "sạch" không có nghĩa là an toàn.** Binary chép tay không được nhận diện; ưu tiên cài qua package manager hoặc build từ nguồn trong stage build. <!-- ev: C6.14 -->
- **Scan một lần là chưa đủ.** CVE mới được công bố hằng ngày; quét lại image đang chạy theo lịch, hoặc tra SBOM đã lưu.
- **Ký tag thay vì digest:** tag có thể bị trỏ lại sau khi ký. Luôn ký và verify `@sha256:...`. <!-- ev: C6.24 -->
- **Giữ khóa riêng cosign như mọi secret khác:** để trong secret store của CI, không commit vào repo.

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1.** Đồng nghiệp viết `COPY .npmrc /root/.npmrc` rồi `RUN npm ci && rm /root/.npmrc`. Họ nói "đã xóa rồi, an toàn". Bạn giải thích thế nào và sửa ra sao?

<details><summary>Đáp án</summary>

Lớp `COPY` là một tar riêng chứa `.npmrc`; lệnh `rm` ở lớp sau chỉ thêm whiteout, bytes cũ vẫn tải được bằng `podman save`. Sửa: bỏ `COPY`, dùng `RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci` và build với `--secret id=npmrc,src=$HOME/.npmrc`. Nếu image cũ đã lên registry, rotate token.
</details>

**Câu 2.** Pod báo lỗi không xác minh được user non-root, dù Dockerfile đã có `USER appuser`. Vì sao?

<details><summary>Đáp án</summary>

Với `runAsNonRoot: true`, kubelet cần biết UID. Tên `appuser` không cho kubelet biết UID là bao nhiêu, nên nó từ chối. Đổi thành `USER 10001:10001` (hoặc đặt `runAsUser` trong Pod, bài 6_7_2).
</details>

**Câu 3 (interview, English).** *An image scan reports 200 CVEs right before a release. How do you triage them?*

<details><summary>Đáp án</summary>

First filter by severity and by "fix available"; most findings usually come from the base image, so bump the base image or the OS packages and rescan. Then check whether the vulnerable package is present only for building: a multi-stage build removes it from the runtime image. For the remaining HIGH/CRITICAL ones, assess reachability and exposure (is the vulnerable code path used, is the service exposed). Unfixable or unreachable findings get a documented, time-boxed risk acceptance in the scanner's ignore file, not a silent suppression. Keep the SBOM so the image can be re-checked when new CVEs appear.
</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [Build secrets](https://docs.docker.com/build/building/secrets/) - Docker Docs: `RUN --mount=type=secret`, `--secret`, SSH mount.
- [Building best practices](https://docs.docker.com/build/building/best-practices/) - Docker Docs: `USER`, image tối thiểu, multi-stage.
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) - Docker Docs: `USER`, `COPY --chown`, cảnh báo về `ARG` và secret.
- [podman-build](https://docs.podman.io/en/latest/markdown/podman-build.1.html) - Podman Docs: tùy chọn `--secret`.
- [OCI Image Layer Specification](https://github.com/opencontainers/image-spec/blob/main/layer.md) - OCI: changeset dạng tar và whiteout.
- [Signing Containers](https://docs.sigstore.dev/cosign/signing/signing_with_containers/) - Sigstore Docs: `cosign sign`, ký theo digest.
- [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) - Kubernetes Docs: `runAsNonRoot`, `runAsUser`.
- [capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html) - Linux man-pages: `CAP_NET_BIND_SERVICE`.
- [Grype](https://github.com/anchore/grype) - Anchore (Tier-2): cách dùng và `--fail-on`.
