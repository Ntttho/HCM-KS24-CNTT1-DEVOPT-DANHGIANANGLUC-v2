# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository:

## Pha 1 (hong dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [X] 4.1.1 Git  - [X] 4.1.2 Nginx  - [X] 4.1.3 PostgreSQL
- [X] 4.2.1 Dockerfile  - [X] 4.2.2 docker-compose  - [] 4.2.3 CI

## Pha 2 (được dùng AI)

### lệnh chạy test
1. docker file
- docker build -t shoplite app
- docker images shoplite
- docker run -d --name shoplite-local -p 8080:8080 -e SPRING_PROFILES_ACTIVE=local shoplite
2. docker compose
- Copy-Item junior\.env.example junior\.env -Force
- docker compose --env-file junior\.env -f junior\docker-compose.yml config --quiet
- docker compose --env-file junior\.env -f junior\docker-compose.yml up -d --build
- docker compose --env-file junior\.env -f junior\docker-compose.yml ps

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | API build không thấy project (`junior/docker-compose.yml`) | Build context `./app` trỏ tới `junior/app`, thư mục không tồn tại | Đổi context thành `../app` | `docker compose -f junior\docker-compose.yml config --quiet`; `docker compose -f junior\docker-compose.yml up -d --build` |
| 2 | API không kết nối được PostgreSQL | Cổng DB đặt `5433` thay vì `5432`; API và PostgreSQL không cùng network | Dùng cổng `5432`; nối API với PostgreSQL qua network `data` | `docker compose -f junior\docker-compose.yml ps`; `docker compose -f junior\docker-compose.yml logs api postgres` |
| 3 | Gateway không truy cập được qua máy ở cổng `8090` | Nginx lắng nghe cổng container `80`, nhưng Compose chuyển tiếp tới `8080` | Dùng mapping `8090:80`; chỉ publish cổng gateway | `curl.exe -i http://localhost:8090/api/products` |
| 4 | Lần chạy đầu trên volume rỗng API có thể lỗi vì DB chưa sẵn sàng; thiếu trạng thái health | `depends_on` dạng ngắn chỉ đợi container khởi động, không đợi PostgreSQL nhận kết nối | Thêm healthcheck cho PostgreSQL/API; API đợi `service_healthy`; thêm restart policy | `docker compose -f junior\docker-compose.yml ps`; `curl.exe http://localhost:8090/actuator/health` (kiểm tra `status` và `components.db.status` đều `UP`) |
| 5 | API có thể dùng tài nguyên không giới hạn và service không tự khởi động lại | Chưa có restart policy hoặc giới hạn bộ nhớ API | Thêm `unless-stopped` cho các service, giới hạn API `512m` | `docker compose -f junior\docker-compose.yml config --quiet`; `docker stats --no-stream` |

### Pipeline phát hành (`.github/workflows/release.yml`): lỗi đã sửa

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Tag `deploy-*` không kích hoạt pipeline hoặc tag ngoài `main` vẫn có thể phát hành | Trigger không lọc tag phát hành và chưa kiểm tra commit của tag | Chỉ trigger `deploy-*`; fetch lịch sử đầy đủ và kiểm tra tag là ancestor của `origin/main` | Tạo tag trên commit thuộc `main`, push tag; xem Actions chạy và step `Verify tag points to main` |
| 2 | Push image lên GHCR có thể bị từ chối; thiếu tag `latest` | Chưa cấp `packages: write`, chỉ gắn tag phiên bản | Cấp quyền tối thiểu `contents: read`, `packages: write`; push cả tag release và `latest` sau khi test thành công | Kiểm tra job Actions xanh và hai tag trong GitHub Packages |
| 3 | `/api/version` trong image không trả về tên tag | `APP_VERSION` không được truyền vào lúc build image | Dockerfile nhận build arg `APP_VERSION`, workflow truyền tên tag vào build | `curl.exe http://localhost:8080/api/version` phải trả `{"version":"deploy-1"}` |

Sau lần publish đầu tiên, đặt package `shoplite-api` thành **Public** tại GitHub → Packages → Package settings → Change visibility. Để phát hành, commit/merge thay đổi lên `main`, sau đó tạo và push tag, ví dụ `git tag deploy-1` và `git push origin deploy-1`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | with this project can u check true or false of ci for build project in server
u can access to @Ntttho/HCM-KS24-CNTT1-DEVOPT-DANHGIANANGLUC-v2 | Verdict: Partly true. This workflow does CI on a GitHub-hosted runner: on pushes to main, it runs tests, builds the JAR, builds a Docker image, and pushes it to GHCR. It does not build or deploy directly on your own server. Workflow | nothing vì khi viết workflows vẫn hong sai, vấn đề là hong có key, hong có server để chạy action |
| 2 | AI check lỗi khi build thực ci | gợi ý sửa lại docker file, docker compose ci cùng với các lệnh build lại database | giữ lại cả nhưng database đã build rồi không ảnh hưởng |
| 3 | |||