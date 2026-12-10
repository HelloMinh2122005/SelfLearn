# 6_2_10 Compose for Local Development

> **Khóa học**: Cloud DevOps Basic — Containers & Kubernetes  
> **Phân nhóm**: 6 Domain 6 - Containers and Kubernetes › 6_2 Container Image Engineering  
> **Chủ đề**: Chạy app cùng các dependency (PostgreSQL, Kafka) cục bộ từ một `compose.yaml`: services, network, volume, healthcheck, thứ tự khởi động; `docker compose` vs `podman compose`; khi nào Compose đủ, khi nào cần Kubernetes  
> **Phiên bản áp dụng**: Docker Compose v2 (plugin `docker compose`, Compose Specification), Podman 5.x trên Fedora 43, PostgreSQL 17 (image `postgres`), Apache Kafka 4.0 KRaft (image `apache/kafka`)  
> **Trạng thái**: Đã viết (WRITE-CTR-6_2_10, 10-12-2026)  
> **Phạm vi**: [Topic README](./README.md#6_2_10-compose-cho-môi-trường-dev) · **Checkpoint của người học**: [CHECKLIST](../../CHECKLIST.md#6_2-container-image-engineering)

---

## 1. Khái Niệm Cốt Lõi & Bản Chất Kỹ Thuật (Core Concepts & Technical Deep Dive)

**Bức tranh lớn.** Một service Spring Boot thật hiếm khi chạy một mình: nó cần database, message broker, đôi khi thêm công cụ quản trị. Gõ tay ba lệnh `podman run` với hàng chục tham số mỗi sáng thì dễ sai và khó chia sẻ cho đồng đội. Compose giải bài toán này: bạn **mô tả** cả "môi trường dev" trong một file YAML, rồi một lệnh dựng tất cả lên, một lệnh dọn tất cả đi. Điều cần nhớ ngay từ đầu: Compose chạy trên **một máy (một host)**, nó không phải orchestrator cho production. <!-- ev: C10.1 -->

### 1.1 Compose là gì

- **Compose file** là file YAML khai báo (declarative) theo chuẩn **Compose Specification**; công cụ Compose đọc file và tạo ra containers, networks, volumes trên một host. <!-- ev: C10.1 -->
- **Docker Compose v2** là một CLI plugin, gọi bằng `docker compose` (có dấu cách); bản v1 viết bằng Python, gọi bằng `docker-compose`, không còn được hỗ trợ. <!-- ev: C10.2 -->
- **Tên file**: `compose.yaml` là tên mặc định được khuyến nghị; `docker-compose.yml` / `docker-compose.yaml` vẫn được đọc để tương thích ngược. <!-- ev: C10.3 -->
- **Thuộc tính `version:` ở đầu file** đã lỗi thời (obsolete): Compose v2 không dùng nó để chọn schema và in cảnh báo nếu gặp. File mới không cần dòng này. <!-- ev: C10.4 -->

### 1.2 Project và cách đặt tên tài nguyên

**Project** là tập hợp mọi tài nguyên sinh ra từ một compose file. Tên project mặc định là tên thư mục chứa file; đổi bằng `docker compose -p <tên>` hoặc thuộc tính `name:` ở đầu file. <!-- ev: C10.5 -->

Tên project được dùng làm tiền tố cho mọi tài nguyên (ví dụ project `orders-dev`): <!-- ev: C10.6 -->

| Tài nguyên | Mẫu tên | Ví dụ |
| :--- | :--- | :--- |
| Container | `<project>-<service>-<số thứ tự>` | `orders-dev-db-1` |
| Network mặc định | `<project>_default` | `orders-dev_default` |
| Named volume | `<project>_<volume>` | `orders-dev_pgdata` |

### 1.3 Các khóa chính trong `compose.yaml`

Mỗi phần tử dưới `services:` mô tả **một container cần chạy**. Các khóa hay dùng: <!-- ev: C10.8 -->

| Khóa | Dùng để làm gì | Ví dụ |
| :--- | :--- | :--- |
| `image` | Chạy từ image có sẵn trong registry | `image: postgres:17` |
| `build` | Build image từ Dockerfile trong thư mục chỉ định | `build: .` |
| `ports` | Publish port `HOST:CONTAINER` ra máy của bạn | `"8080:8080"` |
| `environment` | Biến môi trường đưa vào container | `POSTGRES_DB: orders` |
| `env_file` | Đọc biến môi trường từ file và đưa vào container | `env_file: app.env` |
| `volumes` | Gắn named volume hoặc bind mount | `pgdata:/var/lib/postgresql/data` |
| `depends_on` | Thứ tự khởi động giữa các service | xem 1.4 |
| `healthcheck` | Lệnh kiểm tra "container đã sẵn sàng chưa" | xem 1.4 |
| `profiles` | Chỉ chạy service khi bật profile tương ứng | `profiles: [tools]` |

- **`.env` khác `env_file`**: file `.env` cạnh `compose.yaml` dùng để **thay biến** `${VAR}` trong chính compose file; còn `env_file:` đưa biến **vào trong container**. <!-- ev: C10.10 -->
- **Named volume** (`pgdata:/var/lib/...`) do container engine quản lý và phải khai báo ở khóa `volumes:` cấp cao nhất; **bind mount** (`./src:/app/src`) gắn một thư mục của host vào container. Cơ chế lưu trữ bên dưới: xem [6_1_10 Container Data Storage](<../6_1 Container Fundamentals/6_1_10 Container Data Storage.md>). <!-- ev: C10.9 -->
- **Profiles**: service có `profiles:` chỉ khởi động khi bạn bật profile đó (`docker compose --profile tools up -d`); service không có `profiles:` thì luôn chạy. <!-- ev: C10.11 -->

**Network và DNS theo tên service.** Compose tạo một network mặc định cho project và gắn mọi service vào đó; các container tìm nhau bằng **tên service** (`db`, `kafka`). <!-- ev: C10.7 --> Vì vậy app phải kết nối `db:5432`, không phải `localhost:5432`: bên trong container, `localhost` là chính container đó, không phải host hay container khác. <!-- ev: C10.25 --> Chi tiết network namespace và DNS: [6_1_9 Container Networking Basics](<../6_1 Container Fundamentals/6_1_9 Container Networking Basics.md>).

### 1.4 Thứ tự khởi động: "started" không phải "ready"

- **`depends_on` dạng ngắn** (danh sách tên) chỉ quy định **thứ tự tạo/khởi động** container; Compose không chờ dependency sẵn sàng nhận kết nối. <!-- ev: C10.12 -->
- **`depends_on` dạng dài** cho phép đặt `condition` cho từng dependency, với ba giá trị: <!-- ev: C10.13 -->
  - `service_started`: chỉ cần container đã start (giống dạng ngắn). <!-- ev: C10.13 -->
  - `service_healthy`: chờ dependency có trạng thái `healthy` theo healthcheck của nó. <!-- ev: C10.13 -->
  - `service_completed_successfully`: chờ dependency chạy xong và thoát với mã 0 (hợp cho job migration hoặc tạo topic). <!-- ev: C10.13 -->

Vì sao cần? PostgreSQL mất vài giây để khởi tạo dữ liệu, Kafka cần thời gian khởi động broker. Container ở trạng thái "running" ngay khi process chính bắt đầu, nhưng port có thể chưa nhận kết nối. Spring Boot khởi động nhanh hơn thế sẽ gặp `Connection refused` và thoát. <!-- ev: C10.12 -->

**`healthcheck:` trong compose** là lệnh chạy định kỳ bên trong container; mã thoát 0 nghĩa là khỏe. Các trường: <!-- ev: C10.14 -->

| Trường | Ý nghĩa | Ví dụ |
| :--- | :--- | :--- |
| `test` | Lệnh kiểm tra; `["CMD", ...]` chạy trực tiếp, `["CMD-SHELL", "..."]` chạy qua shell | `["CMD-SHELL", "pg_isready -h localhost -U app"]` |
| `interval` | Khoảng cách giữa hai lần kiểm tra | `5s` |
| `timeout` | Thời gian tối đa cho một lần kiểm tra | `3s` |
| `retries` | Số lần thất bại liên tiếp trước khi đánh dấu `unhealthy` | `10` |
| `start_period` | Thời gian khởi động ban đầu, thất bại trong lúc này chưa bị tính | `10s` |

Healthcheck khai báo trong `compose.yaml` được gắn vào container lúc tạo và ghi đè `HEALTHCHECK` có sẵn trong image (nếu có). <!-- ev: C10.23 --> Lệnh `HEALTHCHECK` trong Dockerfile được dạy ở [6_2_1 Dockerfile Instructions](<./6_2_1 Dockerfile Instructions.md>).

---

## 2. Ví Dụ Đời Sống Thực Tế Dễ Hiểu (Intuitive Real-World Analogies)

**`compose.yaml` như một aggregator POM của Maven.** Trong dự án Maven multi-module, POM cha liệt kê mọi module, module nào phụ thuộc module nào, và `mvn install` build tất cả theo đúng thứ tự. `compose.yaml` làm điều tương tự cho môi trường dev: liệt kê mọi service, chúng nối với nhau ra sao, khởi động theo thứ tự nào. `mvn install` ↔ `docker compose up`. Đồng đội clone repo, chạy một lệnh, có ngay cùng một môi trường.

**`depends_on` + `service_healthy` như luật trong bếp nhà hàng.** Đầu bếp (app) không được bắt đầu nấu khi bếp gas mới chỉ **được bật** (container started). Phải chờ đến khi **chảo thật sự nóng** (healthcheck pass). Nếu đầu bếp đổ trứng vào chảo nguội, món hỏng: đó chính là lỗi `Connection refused` lúc app khởi động trước khi PostgreSQL sẵn sàng.

**Compose vs Kubernetes như bếp gia đình vs chuỗi nhà hàng.** Bếp gia đình (một host) đủ để nấu cho cả nhà và thử món mới. Một chuỗi nhà hàng nhiều chi nhánh (nhiều node) cần quản lý điều phối: chi nhánh nào đóng cửa thì chuyển khách sang chi nhánh khác. Đó là việc của Kubernetes.

---

## 3. Kiến Trúc, Luồng Hoạt Động & Hình Ảnh Trực Quan (Architecture, Diagrams & Visual Media)

Project `orders-dev` trên một host: ba service chung một network, PostgreSQL ghi dữ liệu vào named volume, chỉ app publish port ra host. <!-- ev: C10.7 -->

```mermaid
flowchart LR
    dev["Trình duyệt / curl trên host"] -->|"localhost:8080"| app
    subgraph host["Một host: Fedora 43 + Podman 5.x hoặc Docker"]
        subgraph net["network: orders-dev_default"]
            app["app (build: .)<br/>Spring Boot"]
            db["db<br/>postgres:17"]
            kafka["kafka<br/>apache/kafka (KRaft)"]
            app -->|"db:5432"| db
            app -->|"kafka:9092"| kafka
        end
        vol[("named volume<br/>orders-dev_pgdata")]
        db --- vol
    end
```

Luồng `docker compose up -d` khi app dùng `condition: service_healthy`: <!-- ev: C10.13 -->

```mermaid
sequenceDiagram
    participant U as Bạn
    participant C as Compose
    participant DB as db
    participant K as kafka
    participant A as app
    U->>C: docker compose up -d
    C->>C: tạo network + volume
    C->>DB: start container
    C->>K: start container
    loop mỗi interval
        C->>DB: healthcheck (pg_isready)
        C->>K: healthcheck (kafka-broker-api-versions.sh)
    end
    DB-->>C: healthy
    K-->>C: healthy
    C->>A: start container (dependency đã healthy)
    A->>DB: kết nối db:5432 thành công
```

---

## 4. Thực Hành (Hands-on)

Môi trường: Fedora 43, Podman 5.x (kèm một compose provider) hoặc Docker Engine với Docker Compose v2. Thư mục dự án có Dockerfile của app Spring Boot (xem [6_2_4 Multi-Stage Builds for Java](<./6_2_4 Multi-Stage Builds for Java.md>)). <!-- ev: C10.2 -->

### 4.1 File `compose.yaml`: app + PostgreSQL + Kafka

> ⚠️ Chưa chạy thử (not executed by the squad). Mật khẩu chỉ dùng cho máy dev, không bao giờ dùng cho môi trường thật.

Biến môi trường của image `postgres`: `POSTGRES_PASSWORD` (bắt buộc), `POSTGRES_USER`, `POSTGRES_DB`; image có sẵn công cụ `pg_isready` để kiểm tra server đã nhận kết nối chưa. <!-- ev: C10.15 -->
Image `apache/kafka` nhận cấu hình broker qua biến môi trường: tiền tố `KAFKA_`, chữ hoa, dấu chấm thành gạch dưới (`process.roles` → `KAFKA_PROCESS_ROLES`); các script nằm trong `/opt/kafka/bin`. <!-- ev: C10.16 -->
Spring Boot đọc biến môi trường như `SPRING_DATASOURCE_URL` thay cho thuộc tính `spring.datasource.url` (relaxed binding). <!-- ev: C10.17 -->

```yaml
# compose.yaml (Compose Specification, không cần dòng version:)
name: orders-dev

services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: devpass-not-secret
      POSTGRES_DB: orders
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h localhost -U app -d orders"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  kafka:
    image: apache/kafka:4.0.0
    environment:
      # Một node KRaft vừa là broker vừa là controller
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092   # tên service, để app tìm thấy
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1          # chỉ có 1 broker
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
    healthcheck:
      test: ["CMD-SHELL", "/opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092 > /dev/null 2>&1"]
      interval: 10s
      timeout: 10s
      retries: 10
      start_period: 20s

  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/orders   # db, không phải localhost
      SPRING_DATASOURCE_USERNAME: app
      SPRING_DATASOURCE_PASSWORD: devpass-not-secret
      SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092
    depends_on:
      db:
        condition: service_healthy
      kafka:
        condition: service_healthy

  adminer:                     # công cụ xem DB, chỉ chạy khi bật profile "tools"
    image: adminer
    profiles: [tools]
    ports:
      - "8081:8080"

volumes:
  pgdata:
```

Ghi chú: Kafka ở đây chỉ quảng bá (advertise) địa chỉ `kafka:9092`, nên chỉ container trong project kết nối được; công cụ chạy trên host cần thêm một listener riêng (Nâng cao, ngoài phạm vi bài). <!-- ev: C10.16 -->

### 4.2 Chu trình lệnh: up → ps → logs → exec → down

Các lệnh Docker Compose v2 dùng hằng ngày: <!-- ev: C10.18 -->

```bash
docker compose config                 # in file hiệu lực sau khi thay biến; báo lỗi nếu YAML sai
docker compose up -d --build          # build image app, tạo network/volume, chạy nền
docker compose up -d --wait           # như trên nhưng chờ đến khi các service running/healthy
docker compose ps                     # trạng thái từng service, kèm (healthy)/(unhealthy)
docker compose logs -f app            # theo dõi log của service app
docker compose exec db psql -U app -d orders   # mở psql bên trong container db
docker compose --profile tools up -d  # bật thêm adminer
```

Ví dụ output `docker compose ps` (minh họa, không phải output thật): <!-- ev: C10.6 -->

```text
NAME                 IMAGE                SERVICE   STATUS
orders-dev-app-1     orders-dev-app       app       Up 15 seconds
orders-dev-db-1      postgres:17          db        Up 40 seconds (healthy)
orders-dev-kafka-1   apache/kafka:4.0.0   kafka     Up 40 seconds (healthy)
```

Dọn dẹp: `docker compose down` xóa containers và network của project nhưng **giữ** named volumes; `docker compose down -v` xóa thêm named volumes khai báo trong file. <!-- ev: C10.19 -->

> ⚠️ `down -v` xóa vĩnh viễn dữ liệu trong `orders-dev_pgdata`. Chỉ dùng khi bạn muốn làm lại database từ đầu.

### 4.3 Với Podman 5.x trên Fedora 43

**Cách 1: `podman compose`.** Đây là một lớp bọc mỏng: Podman không tự hiểu compose file mà gọi một **compose provider** bên ngoài, là `docker-compose` hoặc `podman-compose`; provider được chọn qua biến `PODMAN_COMPOSE_PROVIDER` hoặc `compose_providers` trong `containers.conf`. <!-- ev: C10.20 --> Các lệnh con giữ nguyên: `podman compose up -d`, `podman compose ps`, `podman compose down -v`. Mức hỗ trợ từng khóa (ví dụ `condition: service_healthy`) phụ thuộc provider và phiên bản của nó, nên kiểm tra bằng `podman compose ps` sau khi chạy.

**Cách 2: `docker-compose` nói chuyện với Podman API socket.** Bật socket của Podman cho user hiện tại, rồi trỏ `DOCKER_HOST` vào nó: <!-- ev: C10.21 -->

> ⚠️ Chỉ chạy trên VM thử nghiệm (lab VM only): lệnh dưới bật một systemd unit cho user.

```bash
systemctl --user enable --now podman.socket
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock
docker-compose up -d
```

### 4.4 Xử lý sự cố thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| App lỗi `Connection refused` tới DB lúc khởi động, chạy lại thì được | `depends_on` dạng ngắn chỉ chờ "started" | Healthcheck cho `db` + `condition: service_healthy` <!-- ev: C10.12 C10.13 --> |
| App kết nối `localhost:5432` thất bại | `localhost` trong container là chính container app | Dùng tên service `db:5432` <!-- ev: C10.25 --> |
| `up` báo port đã bị dùng | Một process khác trên host đang giữ port bên trái `HOST:CONTAINER` | Đổi port host, ví dụ `"18080:8080"` <!-- ev: C10.8 --> |
| Đổi `POSTGRES_PASSWORD` nhưng mật khẩu cũ vẫn có hiệu lực | Biến chỉ dùng khi khởi tạo thư mục dữ liệu rỗng; named volume còn dữ liệu cũ | `docker compose down -v` rồi `up` lại (mất dữ liệu) <!-- ev: C10.15 C10.19 --> |
| Không rõ Compose thật sự dùng giá trị nào | Biến `.env` và nhiều file ghép lại | `docker compose config` <!-- ev: C10.18 --> |

---

## 5. Cạm Bẫy Thực Tế & Thực Tiễn Sản Xuất (Production Gotchas & Best Practices)

- **`HEALTHCHECK` trong image và Podman.** Theo tài liệu Podman (5.x), `HEALTHCHECK` chỉ được lưu trong định dạng image Docker; `podman build` mặc định tạo image định dạng OCI và bỏ qua lệnh này, trừ khi build với `--format docker`. <!-- ev: C10.22 --> Hệ quả cho Compose: đừng dựa vào `HEALTHCHECK` nằm trong image do Podman build; khai báo `healthcheck:` ngay trong `compose.yaml`, vì nó được gắn lúc tạo container. <!-- ev: C10.23 -->
- **Healthcheck không phải probe Kubernetes.** Compose chỉ dùng trạng thái `healthy` để sắp thứ tự khởi động và hiển thị; Kubernetes có liveness, readiness, startup probe với ý nghĩa riêng: xem [6_3_5 Liveness Readiness and Startup Probes](<../6_3 Kubernetes Architecture and Core Workloads/6_3_5 Liveness Readiness and Startup Probes.md>). <!-- ev: C10.13 -->
- **App vẫn nên tự retry.** Healthcheck chỉ giúp lúc khởi động. Nếu DB khởi động lại giữa chừng, app phải tự kết nối lại; đừng coi `service_healthy` là thay thế cho retry. <!-- ev: C10.12 -->
- **Pin tag image** (`postgres:17`, không dùng `latest`) để cả nhóm chạy cùng phiên bản. <!-- ev: C10.8 -->
- **Không commit bí mật thật.** Mật khẩu dev giả đặt trong `compose.yaml` hoặc `.env` là chấp nhận được; mật khẩu thật thì không. <!-- ev: C10.10 -->

**Khi nào Compose đủ, khi nào cần Kubernetes.** Compose chạy mọi thứ trên một host. <!-- ev: C10.1 -->

| Nhu cầu | Compose | Kubernetes |
| :--- | :--- | :--- |
| Dev cục bộ, demo, integration test trên một máy | Đủ | Thường thừa |
| Chia tải trên nhiều node, xếp lịch (scheduling) | Không | Có |
| Tự phục hồi khi một node chết | Không | Có |
| Rolling update không downtime | Không có sẵn | Có (Deployment) |
| Service discovery ổn định, Ingress từ bên ngoài | Chỉ DNS trong một host | Service, Ingress |

**Cầu nối sang Kubernetes với Podman.** `podman kube generate <container|pod>` xuất YAML Kubernetes từ container/pod đang chạy; `podman kube play <file.yaml>` chạy YAML Kubernetes ngay trên Podman, không cần cluster. <!-- ev: C10.24 --> YAML sinh ra là điểm khởi đầu, vẫn cần chỉnh tay trước khi đưa lên cluster thật (phần 6_3).

---

## 6. Câu Hỏi Củng Cố Kiến Thức (Active Recall Quiz)

**Câu 1 (Interview, English).** *Your Spring Boot service in Compose fails on startup with "connection refused" to Postgres, but restarting it a minute later works. Why, and how do you fix the compose file?*

<details><summary>Đáp án</summary>

Short-form `depends_on` (or none) only orders container start; it does not wait until Postgres accepts connections. The app starts while Postgres is still initialising. Fix: add a `healthcheck:` to `db` (for example `pg_isready -h localhost -U app -d orders`) and use the long form `depends_on: { db: { condition: service_healthy } }` on the app. Also make sure the JDBC URL uses `db:5432`, not `localhost`, and keep connection retry in the app for later restarts.
</details>

**Câu 2.** Bạn đổi `POSTGRES_DB: orders` thành `POSTGRES_DB: billing`, chạy `docker compose up -d`, nhưng database `billing` không xuất hiện. Vì sao, và làm gì?

<details><summary>Đáp án</summary>

Image `postgres` chỉ dùng các biến `POSTGRES_*` khi khởi tạo thư mục dữ liệu rỗng. Named volume `orders-dev_pgdata` vẫn còn dữ liệu cũ nên bước khởi tạo bị bỏ qua. Cách làm: `docker compose down -v` (xóa volume, mất dữ liệu dev) rồi `docker compose up -d`, hoặc tạo database bằng `docker compose exec db psql ...`.
</details>

**Câu 3.** Đồng đội nói: "Compose đã có healthcheck và `restart`, sao không chạy production bằng Compose trên ba VM?" Bạn trả lời thế nào?

<details><summary>Đáp án</summary>

Compose quản lý container trên **một** host. Nó không xếp lịch container sang VM khác khi một VM chết, không có rolling update có sẵn, không có Service/Ingress trải trên nhiều node. Ba VM chạy Compose riêng lẻ là ba hệ thống độc lập. Nhu cầu đó là việc của Kubernetes (phần 6_3); Compose phù hợp cho dev cục bộ, demo và test.
</details>

---

## 7. 📚 Nguồn Tài Liệu Chính Thống (Tier-1 Official References)

- [Control startup and shutdown order in Compose](https://docs.docker.com/compose/how-tos/startup-order/) - Docker Docs: `depends_on`, `condition: service_healthy`.
- [Compose file reference: Services](https://docs.docker.com/reference/compose-file/services/) - Docker Docs: `image`, `build`, `ports`, `healthcheck`, `profiles`.
- [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/) - Docker Docs: network mặc định và DNS theo tên service.
- [docker compose CLI reference](https://docs.docker.com/reference/cli/docker/compose/) - Docker Docs: `up`, `ps`, `logs`, `exec`, `down`, `config`.
- [Compose Specification (spec.md)](https://github.com/compose-spec/compose-spec/blob/main/spec.md) - Đặc tả Compose chính thức.
- [podman-compose(1)](https://docs.podman.io/en/latest/markdown/podman-compose.1.html) - Podman Docs: lệnh `podman compose` và compose provider.
- [podman-kube-play(1)](https://docs.podman.io/en/latest/markdown/podman-kube-play.1.html) - Podman Docs: chạy YAML Kubernetes trên Podman.
- [podman-build(1)](https://docs.podman.io/en/latest/markdown/podman-build.1.html) - Podman Docs: tùy chọn `--format` (oci / docker).
