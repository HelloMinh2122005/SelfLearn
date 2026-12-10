# 6_2_5 Choosing a Base Image

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes  
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_2 Container Image Engineering  
> **Chủ đề**: Chọn, ghim (pin) và làm mới base image (`FROM`) cho image Java: libc, công cụ debug, nhịp vá lỗi, tên đầy đủ trên Podman  
> **Phiên bản áp dụng**: Podman 5.x trên Fedora 43 (lab ghi nhận Podman 5.8.9), Docker Engine hiện hành, JDK 21 LTS, Debian 12, UBI 9  
> **Trạng thái**: Đã viết (WRITE-CTR-6_2_5, 10-12-2026)  
> **Phạm vi**: [Topic README](./README.md#6_2_5-chọn-base-image) · **Checkpoint của người học**: [CHECKLIST](../../CHECKLIST.md#6_2-container-image-engineering)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

**Bức tranh lớn.** Dòng `FROM` đầu tiên của Dockerfile quyết định phần lớn nội dung image của bạn. Ứng dụng Java của bạn chỉ là vài file JAR; phần còn lại (thư viện C, shell, chứng chỉ, JVM) đến từ base image. Vì vậy base image là nơi chứa phần lớn lỗ hổng bảo mật và phần lớn rủi ro tương thích. Bài này trả lời ba câu: chọn base image nào, ghim nó thế nào, và làm mới nó ra sao. <!-- ev: C5.2 -->

### 1.1 Base image cung cấp gì, và không cung cấp gì

- **Base image** là image bạn kế thừa qua `FROM`; các layer của bạn được xếp lên trên nó (xem [6_1_4 Images Layers and Overlay Filesystem](<../6_1 Container Fundamentals/6_1_4 Images Layers and Overlay Filesystem.md>)). <!-- ev: C5.11 -->
- Base image chỉ chứa **userland**: các file chương trình và thư viện chạy ở user space. Kernel luôn là kernel của host, vì mọi container trên một host dùng chung kernel đó (xem [6_1_1 Containers vs Virtual Machines](<../6_1 Container Fundamentals/6_1_1 Containers vs Virtual Machines.md>)). <!-- ev: C5.1 -->
- Tùy image, userland có thể gồm: thư viện C (**libc**, thư viện mà gần như mọi chương trình gọi tới để mở file, cấp phát bộ nhớ, phân giải DNS), shell, trình quản lý gói, chứng chỉ CA (để gọi HTTPS) và dữ liệu múi giờ (tzdata). Mỗi image chọn khác nhau, nên đừng giả định image nào cũng có đủ. <!-- ev: C5.2 -->

### 1.2 glibc và musl: khác biệt quan trọng nhất

- **Debian và Ubuntu** dùng **glibc** (GNU C Library) và trình quản lý gói `apt`. <!-- ev: C5.3 -->
- **Alpine Linux** dùng **musl libc**, **BusyBox** (một file chứa nhiều lệnh nhỏ như `sh`, `ls`) và trình quản lý gói `apk`. <!-- ev: C5.4 -->
- Một chương trình biên dịch sẵn, liên kết động (dynamically linked) với glibc, cần trình nạp (dynamic loader) của glibc. Alpine không có trình nạp đó, nên chạy file như vậy thường báo lỗi khó hiểu kiểu `not found`, dù file nằm ngay đó. <!-- ev: C5.5 -->
- Với Java, rủi ro nằm ở **JNI** (Java Native Interface, cách Java gọi thư viện `.so` viết bằng C). Một thư viện native chỉ được build cho glibc sẽ không nạp được trên musl, và JVM ném `java.lang.UnsatisfiedLinkError`. <!-- ev: C5.6 -->
- **JVM phải khớp libc của image**: bản JDK build cho glibc dùng trên Debian/Ubuntu/UBI; Alpine cần bản JDK build riêng cho musl. Image `eclipse-temurin` có biến thể `-alpine` dùng bản Temurin build cho Alpine. <!-- ev: C5.7 -->
- Bộ phân giải DNS (resolver) của musl hoạt động khác glibc: musl gửi truy vấn tới các nameserver song song, và chỉ hỗ trợ chuyển sang TCP khi trả lời DNS quá lớn từ musl 1.2.4. <!-- ev: C5.8 -->
- Alpine có gói `gcompat`, một lớp tương thích glibc. Nó giúp một số chương trình chạy được, nhưng không bảo đảm mọi chương trình glibc chạy đúng. <!-- ev: C5.9 -->

### 1.3 Bốn họ base image

| Họ | libc | Kích thước (cỡ) | Shell / công cụ debug | Trình quản lý gói | Nhịp hỗ trợ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Debian / Ubuntu (`-slim` nhỏ hơn) | glibc | vài chục MB trở lên | Có `bash`/`sh`, cài thêm được | `apt` | Debian stable: theo bảng bên dưới |
| Alpine | musl | vài MB | `sh` của BusyBox | `apk` | Theo nhánh phát hành Alpine |
| Distroless | glibc (dựa trên Debian) | nhỏ nhất trong nhóm có glibc | Không có shell | Không có | Theo dự án distroless |
| Red Hat UBI | glibc | vài chục MB trở lên (biến thể micro nhỏ hơn) | Tùy biến thể | `dnf` / `microdnf` / không có | Theo vòng đời RHEL |

<!-- ev: C5.10 -->

- **Distroless** (dự án GoogleContainerTools/distroless) chỉ chứa ứng dụng và các phụ thuộc runtime: không có shell, không có trình quản lý gói. Các image dựa trên Debian. <!-- ev: C5.10 -->
- Distroless có tag `:debug` thêm shell BusyBox, dùng khi cần gỡ lỗi, không dùng cho production. <!-- ev: C5.12 -->
- **Red Hat UBI** (Universal Base Image) được tự do phân phối lại (redistribute) theo điều khoản UBI EULA, kể cả khi bạn không có subscription RHEL. <!-- ev: C5.13 -->
- UBI có các biến thể: `ubi` (đầy đủ, có `dnf`), `ubi-minimal` (có `microdnf`) và `ubi-micro` (không có trình quản lý gói). <!-- ev: C5.10 -->
- **Nhịp vá lỗi**: Alpine ra bản mới hai lần mỗi năm, và main repository của mỗi nhánh được hỗ trợ khoảng 2 năm. <!-- ev: C5.15 --> Một bản Debian stable thường nhận security support khoảng 3 năm, sau đó Debian LTS kéo dài tổng thời gian lên khoảng 5 năm. <!-- ev: C5.16 -->

### 1.4 Base image JRE cho dịch vụ Java 21

Ba lựa chọn phổ biến, tất cả đều có JRE 21 dựng sẵn: <!-- ev: C5.17 -->

```text
docker.io/library/eclipse-temurin:21-jre              # Ubuntu, glibc
docker.io/library/eclipse-temurin:21-jre-alpine       # Alpine, musl
gcr.io/distroless/java21-debian12                     # distroless, glibc, không shell
registry.access.redhat.com/ubi9/openjdk-21-runtime    # UBI 9, glibc
```

Nếu bạn tự tạo runtime bằng jlink, xem cách chọn base cho stage chạy ở [6_2_4 Multi-Stage Builds for Java](<./6_2_4 Multi-Stage Builds for Java.md>).

### 1.5 Ghim (pin) base image

Một **tag** là một cái nhãn có thể di chuyển: nhà phát hành build lại image để vá lỗi rồi gắn cùng tag đó vào image mới. <!-- ev: C5.19 --> Tag càng cụ thể thì càng ít thay đổi:

| Mức ghim | Ví dụ | Điều gì có thể đổi |
| :--- | :--- | :--- |
| Chỉ major | `eclipse-temurin:21-jre` | Bản vá JDK, cả bản Ubuntu bên dưới khi tag chuyển sang bản mới |
| Major + hệ điều hành | `eclipse-temurin:21-jre-noble` | Bản vá JDK và gói Ubuntu 24.04 |
| Phiên bản đầy đủ | `eclipse-temurin:21.0.N_B-jre-noble` (N, B: số cụ thể) | Chỉ các bản build lại của chính phiên bản đó |
| Digest | `eclipse-temurin:21-jre-noble@sha256:...` | Không gì cả: nội dung cố định |

<!-- ev: C5.19 -->

- Khi `FROM` có cả tag và digest (`name:tag@sha256:...`), image được kéo theo digest; tag chỉ giúp người đọc biết đó là bản nào. <!-- ev: C5.20 -->
- **Đánh đổi**: digest cho build lặp lại được (reproducible), nhưng bạn sẽ không nhận bản vá nào cho tới khi tự đổi digest. Vì vậy ghim phải đi kèm **lịch build lại** (ví dụ hằng tuần) và một công cụ tự mở merge request cập nhật pin, như Renovate hoặc Dependabot (chỉ nêu khái niệm, không đi sâu ở đây).
- Xem thêm: bài 6_2_7 (ý nghĩa của tag và digest, cách promote image) và bài 6_2_6 (quét lỗ hổng, người dùng không phải root).

### 1.6 Short name trên Podman

- **Short name** là tên image không có registry, ví dụ `eclipse-temurin:21-jre`. Docker luôn hiểu short name là `docker.io`, và tên một thành phần như `eclipse-temurin` là `docker.io/library/eclipse-temurin`. <!-- ev: C5.21 -->
- Podman không mặc định Docker Hub. Nó đọc file `registries.conf` (thường là `/etc/containers/registries.conf`, rootless có thể thêm `~/.config/containers/registries.conf`): <!-- ev: C5.22 -->
  - `unqualified-search-registries`: danh sách registry để thử khi gặp short name. <!-- ev: C5.22 -->
  - `short-name-mode`: `enforcing` (có nhiều registry và đang ở terminal thì hỏi người dùng chọn, không ở terminal thì báo lỗi), `permissive` (giống `enforcing` nhưng không ở terminal thì thử lần lượt các registry), `disabled` (thử lần lượt, không hỏi). <!-- ev: C5.18 -->
- Fedora cài file `registries.conf` (gói containers-common) đặt `short-name-mode="enforcing"`. Kiểm tra trên máy của bạn bằng lệnh ở mục 4. <!-- ev: C5.23 -->
- **Alias**: bảng `[aliases]` (thường trong `/etc/containers/registries.conf.d/`) ánh xạ short name tới tên đầy đủ, và được ưu tiên hơn việc dò danh sách registry. <!-- ev: C5.24 -->
- **Vì sao dùng tên đầy đủ**: nếu Podman dò nhiều registry, kẻ tấn công có thể đẩy một image trùng tên lên registry được dò trước (spoofing). Tên `docker.io/library/eclipse-temurin:21-jre` không còn gì để đoán: cùng một kết quả trên Podman, Docker, CI và mọi máy. <!-- ev: C5.22 -->

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

**Base image giống `<parent>` POM trong Maven.**

- Khi khai báo `<parent>`, project của bạn kế thừa mọi thứ parent khai báo: plugin hữu ích, nhưng cũng cả bug và dependency có lỗ hổng. `FROM` cũng vậy.
- Bạn ghim `<parent><version>` để build hôm nay và build tháng sau giống nhau. Đó là ghim tag hoặc digest.
- Nhưng nếu không bao giờ tăng version parent, bạn mang lỗ hổng cũ mãi mãi. Đó là lý do cần lịch build lại.
- Chọn Alpine, Debian hay distroless giống chọn parent: một parent tối giản nhưng khác "chuẩn" (Alpine, musl), một parent đầy đủ như Spring Boot starter parent (Debian, nhiều công cụ), hay một parent không cho bạn chạy gì bằng tay (distroless, không shell).
- Short name giống khai báo dependency mà không ghi `groupId`: Maven sẽ không biết lấy từ đâu, còn người khác có thể đăng một artifact trùng tên ở repository được tìm trước.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Cây quyết định chọn base image cho dịch vụ Java:

```mermaid
flowchart TD
    A[Dịch vụ Java 21] --> B{Có thư viện native<br/>hoặc binary build cho glibc?}
    B -- Có --> C[Loại Alpine<br/>chọn image glibc]
    B -- Không / chưa rõ --> D{Cần shell để debug<br/>trong production?}
    C --> D
    D -- Có --> E[Debian/Ubuntu JRE<br/>hoặc UBI openjdk-runtime]
    D -- Không --> F[distroless java21<br/>debug bằng :debug hoặc container phụ]
    E --> G{Cần hỗ trợ theo<br/>vòng đời RHEL?}
    G -- Có --> H[UBI]
    G -- Không --> I[eclipse-temurin JRE]
    F --> J[Viết FROM bằng tên đầy đủ<br/>+ ghim tag cụ thể hoặc digest]
    H --> J
    I --> J
    J --> K[Lịch build lại + công cụ<br/>cập nhật pin tự động]
    K --> J
```

Luồng Podman phân giải một short name:

```mermaid
flowchart LR
    S[podman pull eclipse-temurin:21-jre] --> Q{Có registry trong tên?}
    Q -- Có --> P[Kéo đúng tên đó]
    Q -- Không --> AL{Có alias?}
    AL -- Có --> P
    AL -- Không --> M{short-name-mode}
    M -- enforcing + terminal --> ASK[Hỏi người dùng chọn registry]
    M -- enforcing, không terminal --> ERR[Lỗi]
    M -- permissive / disabled --> TRY[Thử lần lượt<br/>unqualified-search-registries]
```

---

## 4. Thực Hành (Hands-on)

> Môi trường: Fedora 43, Podman 5.x (lab ghi nhận 5.8.9). Lệnh `docker` tương đương được ghi khi khác.
> Thực hành sâu với Dockerfile Java: [lab-6_2_1 java-multistage-image](<./labs/lab-6_2_1-java-multistage-image/README.md>).

### 4.1 Kéo và so sánh ba ứng viên

> ⚠️ Chưa chạy thử (not executed by the squad)

```bash
podman --version
podman pull docker.io/library/eclipse-temurin:21-jre
podman pull docker.io/library/eclipse-temurin:21-jre-alpine
podman pull gcr.io/distroless/java21-debian12
podman images            # docker: docker images
```

Output minh họa (illustrative, không phải số đo thật):

```text
REPOSITORY                          TAG             IMAGE ID      CREATED      SIZE
gcr.io/distroless/java21-debian12   latest          <id>          <date>       <nhỏ hơn bản Ubuntu>
docker.io/library/eclipse-temurin   21-jre-alpine   <id>          <date>       <nhỏ nhất>
docker.io/library/eclipse-temurin   21-jre          <id>          <date>       <lớn nhất>
```

### 4.2 Xem image dùng libc nào

`ldd --version` in ra tên thư viện C mà image dùng. Ví dụ: <!-- ev: C5.25 -->

> ⚠️ Chưa chạy thử (not executed by the squad)

```bash
podman run --rm docker.io/library/eclipse-temurin:21-jre ldd --version
podman run --rm docker.io/library/eclipse-temurin:21-jre-alpine ldd --version
```

Output minh họa (illustrative):

```text
ldd (Ubuntu GLIBC ...) ...      # image Ubuntu: glibc
musl libc (x86_64)              # image Alpine: musl
Version ...
```

Image distroless không có shell và không có `ldd`, nên lệnh kiểu này sẽ thất bại. Ta dùng `podman image inspect` thay thế (mục 4.3). <!-- ev: C5.10 -->

### 4.3 Lấy digest và xem lịch sử layer

> ⚠️ Chưa chạy thử (not executed by the squad)

```bash
# Digest để ghim vào FROM (docker: cùng cú pháp với docker image inspect)
podman image inspect --format '{{index .RepoDigests 0}}' docker.io/library/eclipse-temurin:21-jre

# Các layer và lệnh đã tạo ra chúng (docker: docker history)
podman history docker.io/library/eclipse-temurin:21-jre
```

Output minh họa (illustrative):

```text
docker.io/library/eclipse-temurin@sha256:<64 ký tự hex>
```

Ghim vào Dockerfile, giữ tag để người đọc biết đó là bản nào:

```dockerfile
FROM docker.io/library/eclipse-temurin:21-jre@sha256:<digest-vừa-lấy>
```

### 4.4 Xem cấu hình short name trên máy

> ⚠️ Chưa chạy thử (not executed by the squad)

```bash
grep -E 'unqualified-search-registries|short-name-mode' /etc/containers/registries.conf
ls /etc/containers/registries.conf.d/
```

Thêm alias (thay đổi cấu hình hệ thống):

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only)

```toml
# /etc/containers/registries.conf.d/50-temurin-alias.conf
[aliases]
"eclipse-temurin" = "docker.io/library/eclipse-temurin"
```

Sau đó `podman pull eclipse-temurin:21-jre` sẽ đi thẳng tới Docker Hub, không hỏi. Dù vậy, trong Dockerfile và CI vẫn nên viết tên đầy đủ. <!-- ev: C5.24 -->

### 4.5 Debug một container distroless (không có shell)

> ⚠️ Chưa chạy thử (not executed by the squad)

<!-- ev: C5.14 -->
```bash
# Container phụ dùng chung PID và network namespace với container "app"
podman run -it --rm --pid=container:app --network=container:app \
  docker.io/library/busybox:latest sh
# Lấy file ra ngoài mà không cần shell trong container
podman cp app:/app/logs ./logs
```

Trên Kubernetes, cách tương đương là ephemeral container: `kubectl debug -it <pod> --image=busybox --target=<container>`. Cách khác: build tạm bằng tag `:debug` của distroless. <!-- ev: C5.14 C5.12 -->

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

- **"Alpine nhỏ hơn nên tốt hơn" không luôn đúng.** Với Java, phần lớn kích thước là JRE, không phải hệ điều hành. Tiết kiệm vài chục MB có thể đổi lấy lỗi `UnsatisfiedLinkError` hoặc khác biệt DNS chỉ xuất hiện trên production. <!-- ev: C5.6 C5.8 -->
- **Kiểm tra dependency native trước khi chọn Alpine.** Các thư viện như driver, nén, crypto đôi khi đóng gói `.so` bên trong JAR. Chạy bộ test tích hợp trên đúng image sẽ dùng cho production. <!-- ev: C5.6 -->
- **Không dùng `latest` cho base image.** Hôm nay `latest` là bản này, tuần sau là bản khác; build không lặp lại được. <!-- ev: C5.19 -->
- **Ghim mà không build lại = đóng băng lỗ hổng.** Đặt lịch build lại và để công cụ cập nhật pin mở merge request; pipeline test sẽ bắt lỗi trước khi merge.
- **Luôn dùng tên đầy đủ** trong `FROM`, trong manifest Kubernetes và trong CI. Short name chạy được trên laptop có thể hỏi (rồi lỗi) trong CI vì không có terminal. <!-- ev: C5.18 -->
- **Distroless cần kế hoạch debug từ trước**: chuẩn bị sẵn quy trình dùng container phụ, `kubectl debug` hoặc tag `:debug`, trước khi có sự cố lúc 2 giờ sáng. <!-- ev: C5.14 C5.12 -->
- **UBI khi môi trường chạy là RHEL/OpenShift** và cần hỗ trợ theo vòng đời RHEL; ngoài trường hợp đó, Debian/Ubuntu hay distroless đều là lựa chọn hợp lý.
- **Một base image cho cả đội**: chuẩn hóa 1–2 base image giúp vá một lần cho mọi dịch vụ.

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1 (interview).** *"Your Java service works on a Debian-based image but crashes on Alpine. How would you investigate?"*

<details><summary>Đáp án</summary>

1. Đọc stack trace: `java.lang.UnsatisfiedLinkError` cho thấy một thư viện native (JNI) không nạp được, thường vì nó chỉ được build cho glibc mà Alpine dùng musl.
2. Kiểm tra libc của hai image bằng `ldd --version`, và kiểm tra JDK trong image Alpine có phải bản build cho musl không.
3. Nếu lỗi là timeout hoặc phân giải tên sai, nghi ngờ khác biệt resolver DNS giữa musl và glibc.
4. Cách sửa thực tế: quay về image glibc (Debian/Ubuntu, distroless, UBI). Chỉ thử `gcompat` hoặc build lại thư viện native cho musl khi có lý do rõ ràng để giữ Alpine.

</details>

**Câu 2.** Đội của bạn ghim `FROM docker.io/library/eclipse-temurin:21-jre@sha256:...` từ 8 tháng trước và chưa đổi. Máy quét báo nhiều CVE trong OpenSSL của image. Vấn đề là gì và quy trình đúng là gì?

<details><summary>Đáp án</summary>

Digest cố định nội dung, nên image không bao giờ nhận bản vá OpenSSL mới. Ghim là đúng (build lặp lại được), nhưng thiếu nửa còn lại: lịch build lại định kỳ và công cụ (Renovate/Dependabot) tự mở merge request đổi digest khi nhà phát hành ra bản mới, sau đó pipeline test xác nhận rồi mới merge.

</details>

**Câu 3.** Trên laptop Fedora, `podman build` với `FROM eclipse-temurin:21-jre` hỏi bạn chọn registry. Trong CI, cùng Dockerfile báo lỗi. Vì sao, và sửa thế nào?

<details><summary>Đáp án</summary>

`short-name-mode` là `enforcing`: khi có nhiều `unqualified-search-registries`, Podman hỏi nếu đang ở terminal và báo lỗi nếu không có terminal (như trong CI). Sửa: viết tên đầy đủ `FROM docker.io/library/eclipse-temurin:21-jre`. Tên đầy đủ cũng loại bỏ rủi ro kéo nhầm image trùng tên từ registry khác.

</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [Building best practices](https://docs.docker.com/build/building/best-practices/) - Docker Docs: chọn base image phù hợp, ghim base image theo digest.
- [Dockerfile reference: FROM](https://docs.docker.com/reference/dockerfile/#from) - Docker Docs: cú pháp `FROM` với tag và digest.
- [containers-registries.conf(5)](https://github.com/containers/image/blob/main/docs/containers-registries.conf.5.md) - containers/image: `unqualified-search-registries`, `short-name-mode`, `[aliases]`.
- [podman-image-inspect](https://docs.podman.io/en/latest/markdown/podman-image-inspect.1.html) - Podman Docs: xem metadata và digest của image.
- [podman-history](https://docs.podman.io/en/latest/markdown/podman-history.1.html) - Podman Docs: xem lịch sử layer.
- [GoogleContainerTools/distroless README](https://github.com/GoogleContainerTools/distroless/blob/main/README.md) - Dự án distroless: danh sách image, tag `:debug`.
