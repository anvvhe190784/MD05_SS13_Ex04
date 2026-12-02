# MD05_SS13_Ex04 — Liên minh Docker Compose (`ecommerce-api` + `Prometheus`)

## 1. Kiến trúc cụm giám sát khép kín
- Hai service `ecommerce-api` và `prometheus` chạy chung trên **Docker Network mặc định** do Docker Compose tự khởi tạo.
- **`ecommerce-api`** chỉ khai báo `expose: ["8080"]` (không khai báo `ports:`), nên cổng `8080` **không lộ ra ngoài Internet**, chỉ các container cùng mạng Docker nội bộ mới gọi tới được qua tên service DNS `ecommerce-api:8080`.
- **`prometheus`** mở cổng `9090:9090` để Dev xem Dashboard tại `http://localhost:9090` và dùng **Bind Mount** nạp `./prometheus.yml` từ Host vào `/etc/prometheus/prometheus.yml`.

## 2. File cấu hình
- [`docker-compose.yml`](./docker-compose.yml)
- [`prometheus.yml`](./prometheus.yml)

### Lệnh nạp `prometheus.yml` từ Host khi chạy container
- Trong Docker Compose, cấu hình Bind Mount được khai báo ở mục `volumes`:
  ```yaml
  volumes:
    - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
  ```
- Khởi chạy toàn bộ cụm:
  ```bash
  docker compose up -d
  ```
- *(Hoặc nếu chạy rời bằng lệnh `docker run`):*
  ```bash
  docker run -d --name prometheus \
    -p 9090:9090 \
    -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro \
    prom/prometheus:latest \
    --config.file=/etc/prometheus/prometheus.yml \
    --web.enable-lifecycle
  ```

## 3. Trả lời câu hỏi bẫy: Sửa `prometheus.yml` trên Host có tự cập nhật không?
- **Không tự động nhận cấu hình mới.** Prometheus chỉ đọc file `/etc/prometheus/prometheus.yml` khi khởi động hoặc khi nhận tín hiệu reload tường minh.
- **Cách nạp lại cấu hình không cần Restart container (Zero-downtime Reload):**
  1. Bật cờ **`--web.enable-lifecycle`** trong phần `command` của service `prometheus` (đã bật sẵn trong [`docker-compose.yml`](./docker-compose.yml)).
  2. Mỗi khi sửa `./prometheus.yml` trên máy Host, gọi HTTP `POST` tới endpoint **`/-/reload`**:
     ```bash
     curl -X POST http://localhost:9090/-/reload
     ```
  3. *(Cách thay thế trên Docker nếu không dùng HTTP API:)* gửi tín hiệu `SIGHUP` tới container:
     ```bash
     docker kill -s HUP prometheus
     ```

## 4. Kiểm chứng cấu hình
- `docker compose config`: exit code `0`.
- `promtool check config` (`prom/prometheus:latest`): `SUCCESS`.
