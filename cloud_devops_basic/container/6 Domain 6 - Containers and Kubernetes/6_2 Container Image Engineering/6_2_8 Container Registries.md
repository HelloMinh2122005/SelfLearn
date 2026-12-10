# 6_2_8 Container Registries

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes  
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_2 Container Image Engineering  
> **Chủ đề**: Registry lưu gì, luồng pull/push của OCI Distribution API, xác thực, registry không TLS, rate limit và mirror, kéo image riêng trong Kubernetes  
> **Phiên bản áp dụng**: OCI Distribution Spec v1.1, Podman 5.x (Fedora 43), Docker Engine (bản hiện hành theo docs.docker.com), skopeo 1.x, Kubernetes 1.3x  
> **Trạng thái**: Đã viết (WRITE-CTR-6_2_8, 10-12-2026)  
> **Phạm vi**: [Topic README](./README.md#6_2_8-registry) · **Checkpoint của người học**: [CHECKLIST](../../CHECKLIST.md#6_2-container-image-engineering)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

**Bức tranh lớn.** Bạn build image trên laptop, nhưng server, CI runner và node Kubernetes cần lấy được image đó. Registry là "kho" trung gian: bạn `push` image lên, máy khác `pull` về. Về bản chất, registry chỉ là một kho lưu blob theo checksum, đứng sau một HTTP API nhỏ. <!-- ev: C8.2 C8.3 --> Hiểu API này giúp bạn tự chẩn đoán hầu hết lỗi pull trong production.

### 1.1 Registry lưu gì

- **Repository**: một "tên" image, ví dụ `demo/alpine` trong `localhost:5000/demo/alpine:3.20`. <!-- ev: C8.1 -->
- **Manifest**: file JSON mô tả image: trỏ tới một config blob và danh sách layer blob, mỗi cái bằng digest. <!-- ev: C8.1 -->
- **Blob**: dữ liệu thô: các layer (file tar nén) và config (JSON chứa cấu hình chạy). <!-- ev: C8.1 -->
- **Tag**: nhãn dễ đọc (`3.20`, `latest`) trỏ tới một manifest; tag có thể bị dời sang manifest khác. <!-- ev: C8.1 -->

Định dạng manifest và layer do OCI Image Spec quy định, xem [6_1_5 Open Container Initiative Specifications](<../6_1 Container Fundamentals/6_1_5 Open Container Initiative Specifications.md>). Ý nghĩa tag và digest, cách promote image là phần của bài 6_2_7.

**Content-addressable (định địa chỉ theo nội dung)** nghĩa là blob được gọi bằng digest của chính nó, ví dụ `sha256:3f5a...`. Cùng nội dung thì cùng digest, nên registry chỉ cần lưu một bản, dù 10 image dùng chung layer đó. <!-- ev: C8.2 --> Client cũng tự tính lại digest sau khi tải để phát hiện dữ liệu hỏng. <!-- ev: C8.2 -->

Khi push một layer đã có ở repository khác trên cùng registry, client có thể xin **cross-repository mount**: `POST /v2/<name>/blobs/uploads/?mount=<digest>&from=<repo-khác>`. Nếu registry đồng ý (trả `201 Created`), layer được "gắn" sang mà không phải upload lại. <!-- ev: C8.5 -->

### 1.2 OCI Distribution API: các endpoint chính

Distribution Spec (v1.1) chuẩn hóa API mà mọi registry tương thích OCI phải có. `<name>` là tên repository, `<reference>` là tag hoặc digest. <!-- ev: C8.3 -->

<!-- ev: C8.3 -->
| Endpoint | Dùng để | Ví dụ |
| :--- | :--- | :--- |
| `GET /v2/` | Kiểm tra registry có hỗ trợ API v2 không; trả `200` hoặc `401` nếu cần đăng nhập | `curl -v https://registry.example.internal/v2/` |
| `GET` / `HEAD /v2/<name>/manifests/<reference>` | Lấy manifest (GET) hoặc chỉ lấy header như digest (HEAD); client gửi header `Accept` liệt kê media type nó hiểu | `Accept: application/vnd.oci.image.manifest.v1+json` |
| `GET /v2/<name>/blobs/<digest>` | Tải một layer hoặc config | `.../blobs/sha256:3f5a...` |
| `GET /v2/<name>/tags/list` | Liệt kê tag của repository | trả `{"name":"demo/alpine","tags":["3.20"]}` |

**Luồng push** (từng bước):

<!-- ev: C8.4 -->
1. Với mỗi blob: `HEAD /v2/<name>/blobs/<digest>` để xem đã có chưa; có rồi thì bỏ qua.
2. `POST /v2/<name>/blobs/uploads/` mở một upload session; registry trả `202 Accepted` kèm header `Location` (URL session).
3. `PUT <Location>?digest=<digest>` gửi dữ liệu (hoặc nhiều `PATCH` theo chunk rồi `PUT` kết thúc); registry kiểm tra digest và trả `201 Created`.
4. Cuối cùng `PUT /v2/<name>/manifests/<tag>` đẩy manifest. Manifest đi sau cùng, vì registry có thể từ chối manifest trỏ tới blob chưa có.

### 1.3 Xác thực (authentication)

Phần lớn registry dùng luồng **Bearer token** do Docker định nghĩa (Docker Registry token authentication). Ở mức khái niệm:

<!-- ev: C8.6 -->
1. Client gọi API, registry trả `401 Unauthorized` và header `WWW-Authenticate: Bearer realm="<URL auth server>",service="<tên registry>",scope="repository:demo/alpine:pull"`.
2. Client gọi URL `realm` kèm `service` và `scope`, gửi username/password (hoặc ẩn danh) và nhận về một token ngắn hạn.
3. Client gọi lại API với header `Authorization: Bearer <token>`.

**Credential được lưu ở đâu:**
- **Podman 5.x trên Linux**: mặc định ghi vào `${XDG_RUNTIME_DIR}/containers/auth.json` (ví dụ `/run/user/1000/containers/auth.json`, mất khi reboot). Đổi đường dẫn bằng `--authfile` hoặc biến môi trường `REGISTRY_AUTH_FILE`. Khi đọc, Podman còn tìm ở `$HOME/.config/containers/auth.json` và `$HOME/.docker/config.json`. <!-- ev: C8.7 -->
- **Docker**: `~/.docker/config.json`, mục `auths`. Nếu không cấu hình credential helper, mật khẩu chỉ được mã hóa base64, tức là gần như plaintext. <!-- ev: C8.8 -->
- **Credential helper**: chương trình ngoài (`credsStore` hoặc `credHelpers` trong `config.json`) giữ mật khẩu trong keychain của OS hoặc lấy token từ cloud, ví dụ `docker-credential-pass`, `docker-credential-ecr-login`. <!-- ev: C8.8 -->

### 1.4 Tên image đầy đủ

Tên `nginx` thực chất là `docker.io/library/nginx:latest`: registry mặc định của Docker là Docker Hub, image chính thức nằm dưới namespace `library/`, thiếu tag thì dùng `latest`. <!-- ev: C8.9 --> Podman không có registry mặc định cố định: tên ngắn (short name) được tra theo `unqualified-search-registries` trong `registries.conf` và có thể hỏi bạn chọn. <!-- ev: C8.10 --> Trong script và manifest, luôn viết tên đầy đủ có hostname.

### 1.5 Bản đồ registry (mỗi dòng một ý)

<!-- ev: C8.13 -->
- **Docker Hub** (`docker.io`): registry công khai mặc định của Docker, có Docker Official Images và giới hạn tốc độ pull.
- **GitLab Container Registry**: gắn với từng project GitLab; trên GitLab.com địa chỉ dạng `registry.gitlab.com/<namespace>/<project>`. Push từ CI: xem [6_6_5 Building and Pushing Container Images in CI](<../6_6 GitLab CI-CD and Release Strategies/6_6_5 Building and Pushing Container Images in CI.md>).
- **GHCR** (GitHub Container Registry): `ghcr.io/<owner>/<image>`, đăng nhập bằng personal access token hoặc `GITHUB_TOKEN` trong GitHub Actions.

- **Harbor**: registry mã nguồn mở tự host (dự án CNCF graduated), có project và RBAC, quét lỗ hổng, **replication** giữa các registry và **proxy cache** cho registry bên ngoài. <!-- ev: C8.14 -->
- **Cloud registry**: Amazon ECR (`<account>.dkr.ecr.<region>.amazonaws.com`, đăng nhập bằng `aws ecr get-login-password`, token hết hạn sau 12 giờ) và Azure Container Registry (`<name>.azurecr.io`, đăng nhập bằng `az acr login --name <name>`). <!-- ev: C8.15 -->

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

Bạn có nền Java, nên hãy nghĩ registry như **Maven Central hoặc một Nexus nội bộ**, nhưng cho image:

| Maven | Container registry |
| :--- | :--- |
| `groupId:artifactId:version` | `registry/repository:tag` |
| File `.jar` kèm checksum | Blob gọi bằng digest `sha256:` |
| `pom.xml` mô tả artifact | Manifest mô tả image |
| Credential trong `settings.xml` | `auth.json` / `~/.docker/config.json` |
| `<mirror>` trong `settings.xml` trỏ về Nexus nội bộ | Registry mirror / pull-through cache |
| Maven Central chặn khi build tải quá nhiều | Docker Hub rate limit |

Nếu cả công ty build mà ai cũng tải thẳng từ Maven Central, bạn sẽ chậm và có thể bị chặn. Giải pháp quen thuộc là đặt Nexus làm proxy. Với image cũng vậy: đặt một mirror hoặc Harbor proxy cache trước Docker Hub.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Luồng `podman pull registry.example.internal/team/app:1.4.2` khi registry yêu cầu đăng nhập: <!-- ev: C8.3 C8.6 -->

```mermaid
sequenceDiagram
    participant C as podman (client)
    participant R as Registry API
    participant A as Auth server (realm)
    C->>R: GET /v2/
    R-->>C: 401 + WWW-Authenticate Bearer realm, service
    C->>A: GET realm?service=...&scope=repository:team/app:pull (Basic user:token)
    A-->>C: 200 {"token": "..."}
    C->>R: GET /v2/team/app/manifests/1.4.2 (Accept: OCI index, OCI manifest, Docker v2)
    R-->>C: 200 manifest hoặc index
    Note over C: Nếu là index: chọn manifest theo OS/arch rồi GET manifest đó theo digest
    C->>R: GET /v2/team/app/blobs/sha256:config
    C->>R: GET /v2/team/app/blobs/sha256:layer (chỉ layer chưa có trong local storage)
    Note over C: Kiểm tra digest từng blob, giải nén layer, lưu vào local storage
```

Các bước trong sơ đồ dùng đúng endpoint ở bảng mục 1.2 và luồng token ở mục 1.3. <!-- ev: C8.3 C8.6 --> Phần chọn manifest theo kiến trúc trong image index được học kỹ ở bài 6_2_9.

---

## 4. Thực Hành (Hands-on)

Môi trường: Fedora 43, Podman 5.x, skopeo 1.x, `curl`; Docker Engine ghi chú khi lệnh khác. Thực hành sâu hơn (tag, digest, push lên registry): [lab-6_2_2 tags, digests and registry](<./labs/lab-6_2_2-tags-digests-and-registry/README.md>). <!-- ev: C8.11 -->

> ⚠️ Chưa chạy thử (not executed by the squad). Mọi output bên dưới chỉ mang tính minh họa (illustrative).

**Bước 1: chạy registry cục bộ, tag và push.** Image `registry:2` (dự án CNCF Distribution) lắng nghe cổng 5000 và mặc định không bật TLS hay đăng nhập. <!-- ev: C8.11 -->

<!-- ev: C8.11 C8.16 -->
```bash
podman run -d --name registry -p 5000:5000 docker.io/library/registry:2
podman pull docker.io/library/alpine:3.20
podman tag docker.io/library/alpine:3.20 localhost:5000/demo/alpine:3.20
# Registry này dùng HTTP thường, nên Podman cần tắt kiểm tra TLS cho lệnh này
podman push --tls-verify=false localhost:5000/demo/alpine:3.20
# Docker: docker run -d --name registry -p 5000:5000 registry:2
#         docker tag alpine:3.20 localhost:5000/demo/alpine:3.20
#         docker push localhost:5000/demo/alpine:3.20
```

**Bước 2: gọi API trực tiếp bằng `curl`.** Input là tên repository, output là JSON hoặc header. <!-- ev: C8.3 -->

<!-- ev: C8.3 -->
```bash
curl -s http://localhost:5000/v2/
# {}
curl -s http://localhost:5000/v2/demo/alpine/tags/list
# {"name":"demo/alpine","tags":["3.20"]}
curl -sI \
  -H 'Accept: application/vnd.oci.image.manifest.v1+json' \
  -H 'Accept: application/vnd.docker.distribution.manifest.v2+json' \
  http://localhost:5000/v2/demo/alpine/manifests/3.20
# HTTP/1.1 200 OK
# Content-Type: application/vnd.docker.distribution.manifest.v2+json
# Docker-Content-Digest: sha256:...   (minh họa)
```

**Bước 3 (tùy chọn): skopeo** đọc thông tin image ở xa mà không cần pull. <!-- ev: C8.12 -->

<!-- ev: C8.12 -->
```bash
skopeo list-tags --tls-verify=false docker://localhost:5000/demo/alpine
skopeo inspect --tls-verify=false docker://localhost:5000/demo/alpine:3.20
skopeo inspect --raw docker://docker.io/library/alpine:3.20   # xem index với danh sách platform
```

**Bước 4: pull lại và đăng nhập registry thật.** Không bao giờ gõ mật khẩu thật lên command line; đọc từ biến môi trường qua `--password-stdin`. <!-- ev: C8.11 -->

<!-- ev: C8.11 -->
```bash
podman rmi localhost:5000/demo/alpine:3.20
podman pull --tls-verify=false localhost:5000/demo/alpine:3.20

printf '%s' "$GHCR_TOKEN" | podman login ghcr.io -u <github-user> --password-stdin
podman logout ghcr.io
# Docker: printf '%s' "$GHCR_TOKEN" | docker login ghcr.io -u <github-user> --password-stdin
#         docker logout ghcr.io
```

**Bước 5: registry không TLS lâu dài (cấu hình hệ thống).**

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only): các file dưới đây tắt kiểm tra TLS.

Podman đọc `/etc/containers/registries.conf`, các file drop-in trong `/etc/containers/registries.conf.d/`, và file của user `$HOME/.config/containers/registries.conf`. <!-- ev: C8.16 -->

<!-- ev: C8.16 -->
```toml
# /etc/containers/registries.conf.d/50-lab-insecure.conf
[[registry]]
location = "registry.lab.internal:5000"
insecure = true
```

Docker dùng khóa `insecure-registries` trong `/etc/docker/daemon.json`, rồi restart daemon. <!-- ev: C8.17 -->

<!-- ev: C8.17 -->
```json
{ "insecure-registries": ["registry.lab.internal:5000"] }
```

Theo tài liệu `dockerd`, registry có địa chỉ IP trong dải loopback `127.0.0.0/8` được Docker tự coi là insecure, nên `localhost:5000` thường chạy được mà không cần khai báo. Tài liệu cũng khuyên không nên dựa vào hành vi này vì nó có thể thay đổi. <!-- ev: C8.18 -->

**Bước 6: Kubernetes kéo image từ registry riêng.**

> ⚠️ Chỉ chạy trên cluster thử nghiệm (lab cluster only). Dùng token giả, không dùng credential thật.

<!-- ev: C8.21 -->
```bash
kubectl create namespace demo
kubectl create secret docker-registry regcred -n demo \
  --docker-server=registry.example.internal \
  --docker-username=<robot-user> \
  --docker-password="$REGISTRY_TOKEN"
kubectl get secret regcred -n demo -o jsonpath='{.type}'
# kubernetes.io/dockerconfigjson
```

<!-- ev: C8.22 -->
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-app
  namespace: demo          # Secret phải cùng namespace với Pod
spec:
  containers:
    - name: app
      image: registry.example.internal/team/app:1.4.2
  imagePullSecrets:
    - name: regcred
```

<!-- ev: C8.23 -->
```bash
# Gắn secret vào ServiceAccount: mọi Pod mới dùng SA này tự nhận imagePullSecrets
kubectl patch serviceaccount default -n demo \
  -p '{"imagePullSecrets": [{"name": "regcred"}]}'
```

Secret chi tiết hơn (mã hóa, RBAC): [6_4_5 ConfigMaps and Secrets](<../6_4 Kubernetes Networking Configuration and Storage/6_4_5 ConfigMaps and Secrets.md>).

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

### 5.1 Docker Hub rate limit và mirror

Docker Hub giới hạn số lần pull trong một khoảng thời gian: pull ẩn danh tính theo địa chỉ IP, pull đã đăng nhập tính theo tài khoản; khi vượt, registry trả HTTP `429` với lỗi `toomanyrequests`. <!-- ev: C8.19 --> Con số cụ thể đã thay đổi nhiều lần (có đợt thay đổi năm 2025), nên đừng học thuộc: hãy xem trang usage hiện hành của Docker Hub. Một CI runner dùng chung IP NAT sẽ chạm giới hạn rất nhanh.

Cách giảm rủi ro:
- Luôn pull **có đăng nhập** (tài khoản hoặc token của tổ chức). <!-- ev: C8.19 -->
- Đặt **mirror / pull-through cache**. Podman dùng `[[registry.mirror]]`; Docker dùng `registry-mirrors` trong `daemon.json`, và khóa này chỉ áp dụng cho image từ Docker Hub. <!-- ev: C8.20 -->
- Dùng **Harbor proxy cache** hoặc tính năng pull-through cache của cloud registry. <!-- ev: C8.14 -->

<!-- ev: C8.20 -->
```toml
[[registry]]
location = "docker.io"
[[registry.mirror]]
location = "mirror.lab.internal:5000"
```

### 5.2 Credential và bảo mật

- Không commit `auth.json` hay `config.json`; mật khẩu trong đó chỉ là base64. <!-- ev: C8.8 -->
- Dùng **robot account / deploy token** chỉ có quyền pull cho cluster, không dùng tài khoản cá nhân.
- `--docker-password` trên command line nằm lại trong shell history: đọc từ biến môi trường như ví dụ. <!-- ev: C8.21 -->
- Token ECR hết hạn sau 12 giờ, nên một `imagePullSecret` tạo tay từ token ECR sẽ hỏng sau đó. <!-- ev: C8.15 -->
- Trong Pod, `localhost:5000/...` trỏ tới **chính node** chạy Pod, không phải laptop của bạn, vì kubelet và container runtime trên node mới là bên pull image. <!-- ev: C8.25 -->

### 5.3 Chẩn đoán `ErrImagePull` / `ImagePullBackOff`

`ErrImagePull` là lần pull vừa thất bại; sau đó kubelet chuyển sang `ImagePullBackOff` và thử lại với độ trễ tăng dần, tối đa 5 phút. <!-- ev: C8.24 --> Bước đầu tiên luôn là đọc **Events** bằng `kubectl describe pod <pod> -n <ns>`.

<!-- ev: C8.24 -->
| Thông báo trong Events (dạng thường gặp) | Nguyên nhân | Cách cô lập |
| :--- | :--- | :--- |
| `401 Unauthorized`, `authentication required` | Thiếu hoặc sai `imagePullSecrets`, Secret khác namespace, token hết hạn | `podman login` bằng đúng credential; kiểm tra Secret trong namespace của Pod |
| `not found`, `manifest unknown` | Sai tên repository hoặc tag | `skopeo list-tags docker://<registry>/<repo>` |
| `x509: certificate signed by unknown authority`, `server gave HTTP response to HTTPS client` | Lỗi TLS hoặc registry chỉ chạy HTTP | `curl -v https://<registry>/v2/` từ node |
| `429 Too Many Requests`, `toomanyrequests` | Rate limit (thường là Docker Hub) | Pull có đăng nhập, dùng mirror |
| `no match for platform in manifest` | Image không có bản cho kiến trúc của node (bài 6_2_9) | `skopeo inspect --raw` để xem danh sách platform |

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1.** Bạn push `localhost:5000/demo/alpine:3.20` bằng Podman và nhận lỗi `http: server gave HTTP response to HTTPS client`. Vì sao, và sửa thế nào cho lab?

<details><summary>Đáp án</summary>

Registry `registry:2` mặc định chạy HTTP thường, còn Podman mặc định đòi HTTPS. Trong lab, thêm `--tls-verify=false` cho lệnh `push`/`pull`, hoặc khai báo `[[registry]] location = "localhost:5000"` với `insecure = true` trong một file drop-in của `registries.conf`. Ở production, cấp chứng chỉ TLS thật cho registry thay vì tắt kiểm tra.
</details>

**Câu 2.** Pipeline CI của team bắt đầu fail ngẫu nhiên khi pull `node:22` với lỗi `toomanyrequests`. Bạn đề xuất gì?

<details><summary>Đáp án</summary>

Đây là Docker Hub rate limit: nhiều job dùng chung một IP NAT và pull ẩn danh. Đề xuất: (1) đăng nhập Docker Hub bằng token của tổ chức trong CI; (2) đặt mirror hoặc Harbor proxy cache và trỏ runner về đó (`[[registry.mirror]]` cho Podman, `registry-mirrors` cho Docker); (3) dùng tên đầy đủ và pin phiên bản để cache hiệu quả. Kiểm tra giới hạn hiện hành trên trang usage của Docker Hub thay vì đoán con số.
</details>

**Câu 3 (Interview, English).** *"After moving our images to a private registry, pods are stuck in `ImagePullBackOff`. How would you troubleshoot?"*

<details><summary>Đáp án</summary>

1. Run `kubectl describe pod` and read the Events: the error text tells you the category (401, not found, x509, 429, platform).
2. **Auth**: check the Pod (or its ServiceAccount) lists an `imagePullSecrets` entry, the Secret is type `kubernetes.io/dockerconfigjson`, lives in the same namespace, and its credentials and `--docker-server` match the registry host in the image name.
3. **Name/tag**: `skopeo list-tags` or `curl .../v2/<repo>/tags/list` to confirm the repository path and tag exist.
4. **TLS/network**: from a node, `curl -v https://<registry>/v2/`; expect `200` or `401`, not a certificate or connection error.
5. **Architecture**: `skopeo inspect --raw` to confirm the image has a manifest for the node's OS/arch.
Fix the one failing layer, then delete the Pod or wait for the next back-off retry.
</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [OCI Distribution Specification (spec.md)](https://github.com/opencontainers/distribution-spec/blob/main/spec.md) - Đặc tả chính thức của các endpoint `/v2/`, luồng push/pull và cross-repo mount.
- [Pull an Image from a Private Registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/) - Kubernetes: Secret `docker-registry` và `imagePullSecrets`.
- [Images (Kubernetes concepts)](https://kubernetes.io/docs/concepts/containers/images/) - Kubernetes: tên image, `ImagePullBackOff`, private registry.
- [dockerd reference](https://docs.docker.com/reference/cli/dockerd/) - Docker: `insecure-registries`, `registry-mirrors` và `daemon.json`.
- [containers-registries.conf(5)](https://github.com/containers/image/blob/main/docs/containers-registries.conf.5.md) - Podman/containers: `[[registry]]`, `insecure`, `[[registry.mirror]]`, short names.
- [containers-auth.json(5)](https://github.com/containers/image/blob/main/docs/containers-auth.json.5.md) - Vị trí và định dạng file credential của Podman/skopeo.
- [podman-login(1)](https://docs.podman.io/en/latest/markdown/podman-login.1.html) - Podman: `login`, `--authfile`, `--password-stdin`.
- [Working with the Container registry (GHCR)](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) - GitHub: đăng nhập và push lên `ghcr.io`.
- [Private registry authentication in Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html) - AWS: `get-login-password` và thời hạn token.
- [Authenticate with Azure Container Registry](https://learn.microsoft.com/azure/container-registry/container-registry-authentication) - Microsoft Learn: `az acr login` và các cách xác thực ACR.
