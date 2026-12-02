# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Đăng Quang
Mã sinh viên:
Lớp: K24_CNTT1
Repository: https://github.com/quang0510/K24_CNTT1_Devops_DanhGiaNangLuc_De02

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` thoát ngay khi chạy `docker compose -f junior/docker-compose.yml up -d`, log `docker compose -f junior/docker-compose.yml logs db` báo `Error: Database is uninitialized and superuser password is not specified`. | `junior/docker-compose.yml` gán `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}`, nhưng `junior/.env.example` (và `.env`) chỉ khai báo biến `DB_PASSWORD`. | Đổi thành `POSTGRES_PASSWORD: ${DB_PASSWORD}` trong `junior/docker-compose.yml`. | `docker compose -f junior/docker-compose.yml ps` (trạng thái `db` là `Up (healthy)`). |
| 2 | Container `app` khởi động lỗi không kết nối được CSDL, log `docker compose -f junior/docker-compose.yml logs app` báo `UnknownHostException: postgres`. | `junior/docker-compose.yml` cấu hình `DB_HOST: postgres` nhưng tên service CSDL trong Compose là `db`. | Đổi `DB_HOST: postgres` thành `DB_HOST: db` trong `junior/docker-compose.yml`. | `curl http://localhost:8080/actuator/health` trả về `"status":"UP"` và `"db":{"status":"UP"}`. |
| 3 | Container `proxy` khởi động thất bại, log `docker compose -f junior/docker-compose.yml logs proxy` báo `"server" directive is not allowed here in /etc/nginx/nginx.conf:1`. | `junior/docker-compose.yml` mount `./nginx/default.conf` đè lên `/etc/nginx/nginx.conf` (tệp cấu hình gốc cần khối `events` và `http`), trong khi `default.conf` chỉ chứa khối `server`. | Đổi đường dẫn mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro`. | `docker compose -f junior/docker-compose.yml logs proxy` không còn lỗi cú pháp, container `proxy` ở trạng thái `Up`. |
| 4 | Nginx báo `host not found in upstream "shop-app"` trong `docker compose -f junior/docker-compose.yml logs proxy`. | `junior/nginx/default.conf` trỏ `proxy_pass http://shop-app:8080;`, nhưng tên service ứng dụng trong Compose là `app`. | Đổi `proxy_pass http://shop-app:8080;` thành `proxy_pass http://app:8080;`. | `curl -i http://localhost:8080/api/products` trả về HTTP `200 OK`. |
| 5 | Khi chạy lần đầu trên volume trống (`down -v` rồi `up -d`), `app` chạy trước khi PostgreSQL sẵn sàng nên gặp lỗi kết nối và phải khởi động lại; cả `db` và `app` chưa có trạng thái `healthy`. | `junior/docker-compose.yml` chưa khai báo `healthcheck` cho `db` và `app`, và `depends_on` chỉ dùng dạng danh sách mặc định (`service_started`). | Thêm `healthcheck` cho `db` (`pg_isready -U shoplite -d shoplite`) và `app` (`wget -qO- http://localhost:8080/actuator/health \| grep -q '"status":"UP"'`); cấu hình `app` phụ thuộc `db` với `condition: service_healthy` và `proxy` phụ thuộc `app` với `condition: service_healthy`. Bổ sung `restart: unless-stopped` cho cả 3 service và giới hạn bộ nhớ `512M` cho `app`. | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build`, kiểm tra `docker compose -f junior/docker-compose.yml ps` thấy `db` và `app` đều `(healthy)`, `docker inspect --format '{{.RestartCount}}' shoplite-km-app-1` bằng `0`. |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai sự kiện kích hoạt (`branches` thay vì `tags`):** `on.push.branches: ['release-*']` không chạy khi push tag `release-1`. Đã sửa thành `on.push.tags: ['release-*']`.
2. **Thiếu quyền đẩy package lên GHCR:** Chưa khai báo `permissions` cho `GITHUB_TOKEN`, dẫn đến lỗi `permission_denied: write_package` khi push lên `ghcr.io`. Đã thêm `permissions: contents: read, packages: write`.
3. **Sai phiên bản Java:** `setup-java@v4` dùng `java-version: '11'` trong khi dự án Spring Boot 3.3.5 yêu cầu JDK 17. Đã sửa thành `java-version: '17'` kèm `cache: gradle`.
4. **Sai thư mục chạy Gradle:** Bước `./gradlew test` chạy ở thư mục gốc nơi không có `gradlew`. Đã tách thành job `test` với `defaults.run.working-directory: app`.
5. **Sai Docker build context:** `context: .` không tìm thấy `Dockerfile` nằm trong thư mục `app/`. Đã sửa thành `context: ./app` và thêm `docker/setup-buildx-action@v3`.
6. **Chuẩn hoá tên chủ sở hữu chữ thường & tính năng nâng cao:** Chuyển `github.repository_owner` sang chữ thường để hợp lệ với GHCR; dùng `needs: test` trên job `release` để chỉ đẩy image khi test xanh; gắn thêm tag `latest`; truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag phát hành.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích nguyên nhân `junior/docker-compose.yml` và `junior/nginx/default.conf` không chạy được khi `docker compose up`. | AI chỉ ra 4 lỗi cấu hình (`POSTGRES_PASSWORD` vs `DB_PASSWORD`, `DB_HOST: postgres` vs `db`, mount sai `/etc/nginx/nginx.conf`, `proxy_pass` sai tên `shop-app`) và gợi ý thêm `healthcheck` + `depends_on: condition: service_healthy`. | **Giữ** toàn bộ phần sửa lỗi và `healthcheck` vì khớp trực tiếp với cấu hình trong `application.properties` và log thực tế của Docker/Nginx. |
| 2 | Cách viết `healthcheck` cho container Spring Boot chạy trên `eclipse-temurin:17-jre-alpine` mà không cần cài thêm `curl`. | AI gợi ý dùng `curl -f http://localhost:8080/actuator/health` hoặc `wget -qO- http://localhost:8080/actuator/health \| grep -q '"status":"UP"'`. | **Sửa / chọn phương án `wget`**, **bỏ phương án `curl`** vì image `eclipse-temurin:17-jre-alpine` không cài sẵn `curl` nhưng có sẵn BusyBox `wget`, giúp giữ dung lượng image nhỏ (< 300 MB). |
| 3 | Review `.github/workflows/release.yml` đang lỗi và cách tách job test, đẩy thêm tag `latest`, truyền `APP_VERSION` theo tên tag. | AI liệt kê các lỗi (`branches` -> `tags`, thiếu `permissions: packages: write`, Java 11 -> 17, sai `working-directory` và `context`) và gợi ý tách 2 job `test` và `release` (`needs: test`) kèm `build-args: APP_VERSION=${{ github.ref_name }}`. | **Giữ** cấu trúc 2 job và `build-args`, kiểm tra lại `app/Dockerfile` có khai báo `ARG APP_VERSION=dev` và `ENV APP_VERSION=${APP_VERSION}` để đảm bảo `/api/version` trả đúng tên tag khi chạy container từ GHCR. |
