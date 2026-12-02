# Bài làm DevOps – ShopLite

Họ tên:Lê Tiến Đức
Mã sinh viên:100831
Lớp:CNTT1

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` báo không tìm thấy thư mục build `./app` (từ terminal khi chạy compose) | Trong `junior/docker-compose.yml`, đường dẫn tương đối được tính từ thư mục `junior/`, nên `build: ./app` trỏ nhầm vào `junior/app` không tồn tại | Sửa `build: ./app` thành `build: ../app` | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | `api` không kết nối được tới `postgres` (`UnknownHostException: postgres` hoặc connection refused trong `docker compose logs api`) | Hai lỗi: (1) `postgres` ở network `data` còn `api` chỉ ở network `backend`; (2) `api` cấu hình `DB_PORT: "5433"` trong khi PostgreSQL trong container lắng nghe cổng `5432` | Cho `api` tham gia cả network `data` và `backend`; sửa `DB_PORT` thành `"5432"` | `docker compose -f junior/docker-compose.yml logs api` và `curl -i http://localhost:8090/actuator/health` |
| 3 | `api` khởi động trước khi `postgres` sẵn sàng khi chạy trên volume trống, bị lỗi kết nối CSDL và phải khởi động lại | `depends_on` chỉ dùng danh sách mặc định (chờ container start) mà chưa chờ PostgreSQL sẵn sàng nhận kết nối, thiếu `healthcheck` | Thêm `healthcheck` dùng `pg_isready` cho `postgres`, `healthcheck` dùng `wget` gọi `/actuator/health` cho `api`, và dùng `depends_on` với `condition: service_healthy`; thêm `restart: unless-stopped` và `mem_limit: 512m` | `docker compose -f junior/docker-compose.yml ps` (kiểm tra cả `postgres` và `api` ở trạng thái `healthy`, `RestartCount` của `api` bằng `0`) |
| 4 | Truy cập `http://localhost:8090` qua `gateway` bị lỗi `Connection reset` / không phản hồi | `junior/nginx/default.conf` cấu hình `listen 80;`, nhưng `gateway` trong `junior/docker-compose.yml` map cổng `"8090:8080"` | Sửa cổng của `gateway` thành `"8090:80"` và thêm `depends_on` chờ `api` healthy | `curl -i http://localhost:8090/api/products` (trả `200`) và `curl -i http://localhost:8090/actuator/health` (`status: UP`, `db: UP`) |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai tên runner (`ubuntu-lastest`)**: sửa `runs-on: ubuntu-lastest` thành `runs-on: ubuntu-latest`.
2. **Thiếu quyền đẩy package lên GHCR**: thêm `permissions: contents: read, packages: write`.
3. **Sai thư mục chạy test (`./gradlew test`)**: đặt `working-directory: app` cho job `test` để chạy `./gradlew test --no-daemon` đúng thư mục chứa Gradle wrapper, và tách job `image` dùng `needs: test` để chỉ đẩy image khi test xanh.
4. **Sai registry (`ghcr.com`)**: sửa `registry: ghcr.com` thành `registry: ghcr.io`.
5. **Sai đường dẫn `file: Dockerfile`**: sửa thành `file: ./app/Dockerfile` (đường dẫn tính từ gốc repo trong `docker/build-push-action@v6`).
6. **Tên tài khoản viết hoa không hợp lệ trên GHCR & thiếu tag `latest` / `APP_VERSION`**: chuyển `github.repository_owner` sang chữ thường, gắn thêm tag `latest`, và truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `/api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ đọc đề và kiểm tra các lỗi trong `junior/docker-compose.yml` và `junior/nginx/default.conf` | Liệt kê 4 lỗi (đường dẫn `build`, lệch network `data`/`backend`, sai `DB_PORT=5433`, sai port map `gateway` `8090:8080`), đề xuất thêm `healthcheck` với `pg_isready` và `wget`, `depends_on: condition: service_healthy`, `restart: unless-stopped`, `mem_limit: 512m` | Giữ nguyên cấu trúc sửa lỗi và điều chỉnh lệnh `healthcheck` của `api` dùng `wget` có sẵn trong `eclipse-temurin:17-jre-alpine` để không tăng dung lượng image |
| 2 | Nhờ rà soát các lỗi trong `.github/workflows/release.yml` theo yêu cầu 4.3.2 và 4.3.4 | Sửa `ubuntu-lastest` -> `ubuntu-latest`, `ghcr.com` -> `ghcr.io`, `file: ./app/Dockerfile`, `working-directory: app`, thêm `permissions: packages: write`, chuẩn hóa chữ thường `github.repository_owner`, tách job `test` với `needs: test`, thêm tag `latest` và `build-args: APP_VERSION` | Giữ toàn bộ phần sửa lỗi đúng chuẩn GitHub Actions và bổ sung `ARG APP_VERSION` trong `app/Dockerfile` để đáp ứng tiêu chí `/api/version` |
