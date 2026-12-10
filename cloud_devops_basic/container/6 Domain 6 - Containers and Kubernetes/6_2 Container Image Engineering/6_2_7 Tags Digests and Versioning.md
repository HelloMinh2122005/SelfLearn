# 6_2_7 Tags Digests and Versioning

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes  
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_2 Container Image Engineering  
> **Chủ đề**: Tag (có thể ghi đè) và digest (bất biến), chiến lược đặt tag, build once / deploy many, ghim digest khi deploy  
> **Phiên bản áp dụng**: Podman 5.x (Fedora 43; lab chạy Podman 5.8.9), skopeo 1.x, Docker Engine hiện hành, Kubernetes 1.3x  
> **Trạng thái**: Đã viết (WRITE-CTR-6_2_7, 10-12-2026)  
> **Phạm vi**: [Topic README](./README.md#6_2_7-tag-digest-và-phiên-bản) · **Checkpoint của người học**: [CHECKLIST](../../CHECKLIST.md#6_2-container-image-engineering)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

**Bức tranh lớn.** Một image trên registry có hai kiểu tên. Tag như `1.4.2` là tên dễ đọc cho con người. Digest như `sha256:9f2c...` là "vân tay" của nội dung. Tag có thể bị trỏ sang image khác bất cứ lúc nào, digest thì không. Vì vậy staging và prod có thể cùng ghi `1.4.2` mà chạy hai build khác nhau. Bài này dạy cách dùng digest để biết chắc mình đang chạy gì. Bài này là nơi duy nhất trong track giải thích tag và digest; các bài khác link về đây. <!-- ev: C7.2 C7.6 -->

### 1.1 Tag: một cái tên có thể dời đi
- **Tag** là một tên trong repository, trỏ tới một **manifest** (file JSON mô tả image: config và danh sách layer). <!-- ev: C7.1 -->
- Push một manifest mới với tag đã có thì tag đó trỏ sang manifest mới; manifest cũ vẫn còn trên registry, chỉ mất tên. <!-- ev: C7.2 -->
- Tag theo OCI Distribution Spec phải khớp regex `[a-zA-Z0-9_][a-zA-Z0-9._-]{0,127}`, tức tối đa 128 ký tự và **không có dấu `+`**. <!-- ev: C7.3 -->
- Khi bạn không ghi tag (`podman pull nginx`), công cụ dùng tag mặc định `latest`. <!-- ev: C7.4 -->
- `latest` chỉ là một cái tên như mọi tag khác. Nó **không** có nghĩa là "bản mới nhất": nếu không ai push lại `latest`, nó có thể là bản cũ nhất. <!-- ev: C7.4 -->

### 1.2 Digest: tên sinh ra từ chính nội dung
- **Digest** có dạng `<thuật toán>:<giá trị hash>`, ví dụ `sha256:` theo sau là 64 ký tự hex. <!-- ev: C7.5 -->
- Digest được tính trên **chính các byte** của nội dung. Đổi một byte thì digest đổi. Vì vậy cùng digest luôn là cùng nội dung (content-addressable: địa chỉ = nội dung). <!-- ev: C7.6 -->
- Manifest liệt kê config và từng layer **bằng digest** của chúng. Vậy digest của manifest khóa luôn toàn bộ image: không thể đổi một layer mà giữ nguyên digest manifest. <!-- ev: C7.7 -->
- Client tải theo digest sẽ tự kiểm tra hash của dữ liệu nhận được; dữ liệu sai thì bị từ chối. <!-- ev: C7.6 -->

### 1.3 Ba con số "sha256" dễ nhầm

| Tên | Là hash của | Bạn thấy ở đâu |
| :--- | :--- | :--- |
| **Manifest digest** (repo digest) | Byte của manifest trên registry | `podman images --digests`, `skopeo inspect`, `RepoDigests` |
| **Config digest** | Byte của file config JSON | Trường `config.digest` trong manifest |
| **Image ID** (local) | Với Podman: chính config digest, hiển thị rút gọn 12 ký tự | Cột `IMAGE ID` của `podman images` |

<!-- ev: C7.8 -->
- Image ID **không** phải thứ bạn dùng để pull từ registry. Pull theo digest luôn dùng manifest digest. <!-- ev: C7.8 -->
- Trên Docker, ý nghĩa của image ID phụ thuộc image store: với containerd image store, ID hiển thị có thể là digest của manifest hoặc index. <!-- ev: C7.9 -->

### 1.4 Vì sao digest có thể "tự đổi" dù code không đổi
Digest là hash của byte manifest. Bất cứ thứ gì làm đổi byte manifest đều sinh digest mới:
- Podman lưu layer **không nén** trong local storage và nén khi push. Do đó digest trên registry có thể khác digest local; hãy tin digest mà lệnh push báo về. <!-- ev: C7.10 -->
- Đổi định dạng manifest khi push (`podman push --format oci` hoặc `--format v2s2`, tức Docker v2 schema 2) đổi media type trong manifest, nên đổi digest. <!-- ev: C7.11 -->
- Đổi kiểu nén (`podman push --compression-format gzip|zstd`) đổi byte của layer, nên đổi digest layer và digest manifest. <!-- ev: C7.11 -->
- Build lại từ cùng Dockerfile thường cho digest khác (timestamp, package mới). Vì vậy "build lại cho prod" nghĩa là ship một thứ **chưa được test**.

### 1.5 Tag đa kiến trúc
Một tag multi-arch (ví dụ chạy được cả `amd64` và `arm64`) trỏ tới một **image index** (Docker gọi là manifest list). Digest của tag là digest của index; mỗi manifest con theo platform có digest riêng. <!-- ev: C7.12 -->
Cấu trúc index được dạy ở bài 6_2_9. Ở đây chỉ cần nhớ: ghim digest của index vẫn bất biến, và mỗi node tự chọn manifest đúng platform.

### 1.6 Chiến lược đặt tag
- **Semantic version** (semver.org): `MAJOR.MINOR.PATCH`, tăng MAJOR khi phá tương thích, MINOR khi thêm tính năng tương thích, PATCH khi sửa lỗi. <!-- ev: C7.13 -->
- Semver cho phép pre-release sau dấu `-` (`1.5.0-rc.1`) và build metadata sau dấu `+` (`1.4.2+build.57`). <!-- ev: C7.14 -->
- Vì tag OCI không chấp nhận `+`, build metadata phải viết khác, ví dụ `1.4.2-build.57` hoặc `1.4.2_57` (quy ước của nhóm bạn). <!-- ev: C7.3 -->
- **Tag trôi** (floating) `1.4` và `1` được push lại mỗi lần ra bản vá mới. Tiện cho người dùng, nhưng chính vì "trôi" nên không dùng để deploy prod. <!-- ev: C7.2 -->
- **Commit SHA** (`a1b2c3d`) cho biết image đến từ commit nào; **build number** (`build-57`) cho biết pipeline nào tạo ra nó. Một image có thể mang nhiều tag cùng lúc. <!-- ev: C7.1 -->
- **Tag bất biến**: một số registry có thể cấm ghi đè tag, ví dụ thiết lập tag immutability của Amazon ECR hoặc immutable tag rule của Harbor. <!-- ev: C7.15 -->
- Kubernetes khuyên tránh `:latest` khi deploy production, vì khó biết đang chạy bản nào và khó rollback. <!-- ev: C7.16 -->

Cách tự động hóa semver trong GitLab: [6_6_9 Versioning and Release Management](<../6_6 GitLab CI-CD and Release Strategies/6_6_9 Versioning and Release Management.md>). Tổng quan các spec OCI: [6_1_5 Open Container Initiative Specifications](<../6_1 Container Fundamentals/6_1_5 Open Container Initiative Specifications.md>).

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

**Tag là tên nhánh Git, digest là commit SHA.**
- Nhánh `main` di chuyển mỗi khi có người push. Hôm nay `main` là commit A, mai là commit B.
- Commit SHA được tính từ nội dung. `4f1e9a0` mãi mãi là đúng commit đó, không thể trỏ sang thứ khác.
- Không ai deploy prod bằng câu "lấy `main` lúc này". Ta deploy **một commit cụ thể**.

Với image cũng vậy: tag `1.4.2` là tên nhánh, digest là commit. Deploy digest.

**Build once, deploy many = một hộp hàng đã niêm phong.** Nhà máy đóng gói một hộp và dán tem niêm phong có mã số. Hộp đi qua kho kiểm định (staging) rồi tới cửa hàng (prod). Không ai mở hộp đóng gói lại ở mỗi chặng. Đến cửa hàng, chỉ cần so mã tem là biết đây đúng hộp đã kiểm định.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

```mermaid
flowchart LR
    B["CI build một lần<br/>hello-svc"] -->|"push, ghi digestfile"| D["sha256:9f2c...<br/>(manifest digest)"]
    D --> T1["staging/hello-svc:1.4.2"]
    D --> T2["prod/hello-svc:1.4.2"]
    T1 -.->|"skopeo copy<br/>không build lại"| T2
    T2 --> K["Deployment<br/>image: ...@sha256:9f2c..."]
    K --> N["kubelet pull theo digest<br/>kiểm tra hash"]
```

Luồng đúng: build **một lần**, ghi lại digest, promote cùng digest qua các môi trường, và manifest Kubernetes ghim digest đó.

```mermaid
flowchart TB
    subgraph Truoc["Trước khi push lại"]
      tagA["tag 1.4.2"] --> mA["manifest sha256:9f2c..."]
    end
    subgraph Sau["Sau khi ai đó push lại 1.4.2"]
      tagB["tag 1.4.2"] --> mB["manifest sha256:77ab..."]
      mA2["manifest sha256:9f2c...<br/>vẫn còn, pull theo digest vẫn được"]
    end
```

Tag dời đi; manifest cũ vẫn tồn tại và pull theo digest vẫn ra đúng bản cũ (trừ khi registry dọn rác xóa nó).

---

## 4. Thực Hành (Hands-on)

> 🧪 Thực hành sâu: [lab Tag, Digest, Registry Cục Bộ](<./labs/lab-6_2_2-tags-digests-and-registry/README.md#phần-a-tag-và-digest>), phần A. Ví dụ xuyên suốt dùng image hello-svc và registry cục bộ của lab đó.

> ⚠️ Chưa chạy thử (not executed by the squad). Mọi output bên dưới là **minh họa** (illustrative): digest của bạn sẽ khác.
> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only): các lệnh `push`/`copy` ghi vào registry.

### Bước 1: Tag, push và ghi lại digest
`podman tag` thêm một tên mới cho image local, không tạo bản sao. `podman push --digestfile` ghi digest mà registry nhận được vào một file. <!-- ev: C7.17 -->

```bash
podman tag hello-svc:dev localhost:5000/staging/hello-svc:1.4.2
podman push --tls-verify=false --digestfile /tmp/hello.digest \
  localhost:5000/staging/hello-svc:1.4.2
cat /tmp/hello.digest
# sha256:9f2c4e...e81a        (minh họa)
```
Docker: `docker tag` + `docker push`; dòng cuối của `docker push` in `1.4.2: digest: sha256:... size: ...`. <!-- ev: C7.18 -->

### Bước 2: Xem digest ở local và trên registry
`podman images --digests` thêm cột DIGEST; `podman image inspect` cho trường `Digest` và danh sách `RepoDigests`. <!-- ev: C7.19 -->

```bash
podman images --digests localhost:5000/staging/hello-svc
# REPOSITORY                          TAG    DIGEST            IMAGE ID      ...
# localhost:5000/staging/hello-svc    1.4.2  sha256:9f2c4e...  3c1d0b7a92e4  ...
podman image inspect --format '{{.Digest}}' localhost:5000/staging/hello-svc:1.4.2
podman image inspect --format '{{.RepoDigests}}' localhost:5000/staging/hello-svc:1.4.2
```
Để thấy digest **trên registry** mà không cần pull image, dùng `skopeo inspect`: nó chỉ đọc manifest và config. <!-- ev: C7.20 -->

```bash
skopeo inspect --tls-verify=false --format '{{.Digest}}' \
  docker://localhost:5000/staging/hello-svc:1.4.2
# sha256:9f2c4e...e81a        (minh họa, phải trùng /tmp/hello.digest)
```
Docker tương đương: `docker buildx imagetools inspect localhost:5000/staging/hello-svc:1.4.2`. <!-- ev: C7.18 -->

### Bước 3: Ghi đè tag, digest cũ vẫn dùng được
```bash
# Build bản khác rồi push đè cùng tag 1.4.2 (cố tình làm sai để quan sát)
podman push --tls-verify=false hello-svc:hotfix localhost:5000/staging/hello-svc:1.4.2
skopeo inspect --tls-verify=false --format '{{.Digest}}' \
  docker://localhost:5000/staging/hello-svc:1.4.2
# sha256:77ab10...            (minh họa: tag đã dời)
podman pull --tls-verify=false \
  localhost:5000/staging/hello-svc@sha256:9f2c4e...e81a   # vẫn ra bản cũ
```
Quan sát: cùng tên `1.4.2`, hai digest khác nhau. Đây chính là bẫy của tag. <!-- ev: C7.2 -->

### Bước 4: Promote bằng digest, không build lại
`skopeo copy` chép image giữa hai registry/repository mà không cần lưu vào local storage. `--preserve-digests` làm lệnh **thất bại** thay vì âm thầm tạo digest mới. <!-- ev: C7.21 -->

```bash
skopeo copy --preserve-digests \
  --src-tls-verify=false --dest-tls-verify=false \
  docker://localhost:5000/staging/hello-svc@sha256:9f2c4e...e81a \
  docker://localhost:5000/prod/hello-svc:1.4.2
skopeo inspect --tls-verify=false --format '{{.Digest}}' \
  docker://localhost:5000/prod/hello-svc:1.4.2
# sha256:9f2c4e...e81a        (minh họa: trùng staging)
```
Cách thay thế: `podman pull ...@sha256:...`, `podman tag`, `podman push --digestfile`, rồi **so** digest mới với digest cũ. Nếu Podman nén lại layer theo cách khác, digest có thể đổi (mục 1.4). <!-- ev: C7.10 -->

### Bước 5: Ghim digest trong Kubernetes
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-svc
spec:
  replicas: 2
  selector:
    matchLabels: {app: hello-svc}
  template:
    metadata:
      labels: {app: hello-svc}
    spec:
      containers:
      - name: hello-svc
        # tag chỉ để người đọc; digest quyết định image được chạy
        image: localhost:5000/prod/hello-svc:1.4.2@sha256:9f2c4e...e81a
```
> ⚠️ Chỉ chạy trên cluster thử nghiệm (lab cluster only). Với kind, registry phải được cấu hình để node trong cluster truy cập được; tên `localhost:5000` ở đây là minh họa.

- Viết `name@sha256:...` hoặc `name:tag@sha256:...` đều được. Khi có cả hai, Podman, Docker và kubelet dùng digest; tag bị bỏ qua khi chọn image. <!-- ev: C7.22 -->
- Không ghi `imagePullPolicy` thì Kubernetes tự đặt: tag `:latest` hoặc không có tag → `Always`; tag khác → `IfNotPresent`; có digest → `IfNotPresent`. <!-- ev: C7.23 -->
- Giá trị mặc định này được đặt **lúc tạo object** và không tự cập nhật nếu sau đó bạn đổi tag. <!-- ev: C7.24 -->

Kiểm tra pod đang chạy đúng digest nào (trường `imageID` trong trạng thái container): <!-- ev: C7.25 -->
```bash
kubectl get pods -l app=hello-svc \
  -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.status.containerStatuses[0].imageID}{"\n"}{end}'
# hello-svc-7d9f...-abcde  localhost:5000/prod/hello-svc@sha256:9f2c4e...e81a   (minh họa)
```

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

**Sự cố: "Prod chạy build khác staging dù cả hai đều ghi 1.4.2."** Cách chứng minh bằng digest:
1. Lấy digest mà pod **thật sự** đang chạy ở mỗi môi trường bằng `kubectl get pods ... imageID` (Bước 5). <!-- ev: C7.25 -->
2. Lấy digest hiện tại của tag trên registry bằng `skopeo inspect --format '{{.Digest}}'` (Bước 2). <!-- ev: C7.20 -->
3. So với digest CI ghi trong `--digestfile` lúc build. Khác nhau ở đâu thì lỗi ở đó: tag bị push đè, có ai build lại cho prod, hoặc node còn giữ image cũ với `IfNotPresent`. <!-- ev: C7.23 -->
4. Sửa gốc: deploy theo digest, bật tag bất biến nếu registry hỗ trợ, và chỉ promote bằng copy.

**Thực tiễn tốt:**
- Build **một lần** trong CI. Mọi môi trường sau đó nhận **cùng digest**, không build lại.
- Lưu digest như một artifact của pipeline (`--digestfile`) để audit và rollback. Rollback = deploy lại digest cũ: [6_6_8 Release Strategies and Rollback](<../6_6 GitLab CI-CD and Release Strategies/6_6_8 Release Strategies and Rollback.md>). <!-- ev: C7.17 -->
- Gắn nhiều tag cho con người (`1.4.2`, `sha-a1b2c3d`, `build-57`) nhưng manifest deploy luôn có `@sha256:`. <!-- ev: C7.22 -->
- Không deploy `latest` hoặc tag trôi (`1.4`, `1`). <!-- ev: C7.16 -->
- Khi promote image multi-arch bằng skopeo, cần chép cả index (cờ `--all`), nếu không có thể chỉ chép một platform và digest đổi. Chi tiết ở 6_2_9. <!-- ev: C7.21 -->
- Đừng so image ID local với digest registry: chúng là hash của hai thứ khác nhau (mục 1.3). <!-- ev: C7.8 -->
- Registry có thể dọn rác các manifest không còn tag; nếu deploy theo digest, đảm bảo chính sách dọn dẹp giữ lại digest đang chạy. Chi tiết registry ở 6_2_8.

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1.** Bạn chạy `podman images` thấy IMAGE ID `3c1d0b7a92e4`, còn `skopeo inspect` trên registry báo `sha256:9f2c...`. Đồng nghiệp kết luận "registry đang chứa image khác". Đúng không?

<details><summary>Đáp án</summary>

Chưa chắc. IMAGE ID của Podman là config digest (rút gọn), còn `skopeo inspect` báo manifest digest. Hai hash của hai file khác nhau thì luôn khác nhau. Hãy so cùng loại: `podman image inspect --format '{{.RepoDigests}}'` hoặc file `--digestfile` với kết quả `skopeo inspect`. Lưu ý thêm: Podman nén layer khi push, nên `Digest` local có thể khác digest trên registry.
</details>

**Câu 2.** Pipeline đang build lại image ở mỗi môi trường (dev, staging, prod) từ cùng commit. Vì sao đây là vấn đề và sửa thế nào?

<details><summary>Đáp án</summary>

Mỗi lần build có thể cho digest khác (timestamp, package cập nhật), nên prod chạy một image chưa ai test. Sửa: build một lần, ghi digest bằng `podman push --digestfile`, promote bằng `skopeo copy --preserve-digests` (hoặc pull theo digest + tag + push rồi so digest), và manifest mỗi môi trường ghim `image: ...@sha256:...`.
</details>

**Question 3 (interview, English).** *Why should production manifests reference images by digest rather than by tag?*

<details><summary>Answer</summary>

A tag is a mutable pointer: anyone with push rights can move `1.4.2` to a different manifest, and nodes may keep an older image cached. A digest is the hash of the manifest bytes, and the manifest lists the config and layers by digest, so `@sha256:...` identifies exactly one image and the runtime verifies it on pull. Pinning by digest guarantees prod runs the artifact that was tested in staging, makes rollbacks exact (redeploy the previous digest), and gives an audit trail. Keep the tag next to it (`name:1.4.2@sha256:...`) for readability; the digest is what is used.
</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [OCI Image Spec: Descriptors](https://github.com/opencontainers/image-spec/blob/main/descriptor.md) - Định dạng digest và cách xác minh nội dung.
- [OCI Image Spec: Image Manifest](https://github.com/opencontainers/image-spec/blob/main/manifest.md) - Manifest tham chiếu config và layer bằng digest.
- [OCI Distribution Spec](https://github.com/opencontainers/distribution-spec/blob/main/spec.md) - Tag, reference, regex của tag, pull theo digest.
- [Kubernetes: Images](https://kubernetes.io/docs/concepts/containers/images/) - Tag, digest, `imagePullPolicy` mặc định.
- [podman-push](https://docs.podman.io/en/latest/markdown/podman-push.1.html) - Các cờ `--digestfile`, `--format`, `--compression-format`.
- [skopeo-copy (Tier-2)](https://github.com/containers/skopeo/blob/main/docs/skopeo-copy.1.md) - Cờ `--preserve-digests`, `--all`.
- [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) - Quy tắc MAJOR.MINOR.PATCH, pre-release, build metadata.
