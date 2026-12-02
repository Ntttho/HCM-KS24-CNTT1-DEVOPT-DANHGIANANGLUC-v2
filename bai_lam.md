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
| 1 | API hong build hoặc hong kết nối được postgreSQL (`junior/docker-compose.yml`) | do sai build context, sai cổng DB và API/PostgreSQL hong cùng network | dùng `../app`, cổng `5432` và cho cả hai service vào `backend` | `docker compose --env-file junior\.env -f junior\docker-compose.yml config --quiet` |
| 2 | hong truy cập được gateway qua cổng `8090` | nginx lắng nghe `80`, nhưng Compose chuyển tiếp vào `8080` | đổi mapping thành `8090:80` | `docker compose --env-file junior\.env -f junior\docker-compose.yml ps`; `curl.exe http://localhost:8090/actuator/health` |

### Pipeline phát hành (release.yml): lỗi đã sửa

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 |  |  |  |
