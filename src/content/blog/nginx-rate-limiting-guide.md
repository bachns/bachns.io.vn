---
title: "Hướng dẫn cấu hình Rate Limiting trong NGINX cho người mới"
description: "Giải thích dễ hiểu về thuật toán Leaky Bucket, limit_req, burst, nodelay/delay, limit_conn, mã lỗi 429 kèm công thức Định luật Little giúp ước lượng nhanh các tham số thực tế."
date: 2026-12-02
category: sysadmin
tags: [nginx, rate-limiting, sysadmin, security, performance]
draft: false
---

Khi đưa một API hoặc website lên internet, hệ thống luôn đứng trước nguy cơ bị spam request, brute-force đăng nhập hoặc một client lỗi gửi hàng nghìn yêu cầu mỗi giây làm sập backend. **Rate Limiting** trong NGINX là lớp bảo vệ tuyến đầu cực nhẹ, giúp kiểm soát lưu lượng ngay tại reverse proxy trước khi request kịp chạm tới máy chủ ứng dụng hay cơ sở dữ liệu.

Bài viết này giải thích từng khái niệm cốt lõi cho người mới, hướng dẫn cách ước lượng con số cấu hình bằng **Định luật Little**, và trình bày một tệp cấu hình đa tầng hoàn chỉnh dùng được ngay trong thực tế.

## 1. Rate Limiting trong NGINX hoạt động như thế nào?

NGINX sử dụng thuật toán **Leaky Bucket (Xô rò rỉ)**. Hãy hình dung một chiếc xô có lỗ thủng nhỏ ở đáy:

- **Nước đổ vào xô**: Các HTTP request từ người dùng gửi tới.
- **Tốc độ nước chảy ra ở đáy (`rate`)**: Tốc độ cố định mà NGINX cho phép request đi xuống backend (ví dụ `10r/s` nghĩa là cứ mỗi 100 ms cho đi 1 request).
- **Dung tích chiếc xô (`burst`)**: Hàng đợi chứa tạm các request đến dồn dập cùng lúc.
- **Nước tràn ra ngoài**: Khi xô đã đầy (vượt quá `burst`), các request đến thêm sẽ bị NGINX từ chối ngay lập tức (mặc định trả lỗi `503`, nhưng nên đổi thành `429 Too Many Requests`).

## 2. Hai chỉ thị cơ bản: `limit_req_zone` và `limit_req`

Cấu hình Rate Limiting luôn gồm 2 bước: **khai báo bộ đếm** ở khối `http {}` và **áp dụng bộ đếm** ở khối `server {}` hoặc `location {}`.

```nginx
http {
    # Bước 1: Khai báo vùng nhớ đếm lưu lượng theo từng địa chỉ IP
    limit_req_zone $binary_remote_addr zone=per_client:10m rate=10r/s;

    server {
        listen 80;
        server_name api.example.com;

        location /api/ {
            # Bước 2: Áp dụng giới hạn cho đường dẫn /api/
            limit_req zone=per_client burst=20 nodelay;
            proxy_pass http://127.0.0.1:8080;
        }
    }
}
```

Giải thích từng tham số:

- **`$binary_remote_addr`**: Khóa dùng để phân biệt các client (IP nguồn ở dạng nhị phân). Dùng `$binary_remote_addr` thay vì `$remote_addr` giúp tiết kiệm bộ nhớ hơn nhiều (4 byte cho IPv4, 16 byte cho IPv6).
- **`zone=per_client:10m`**: Đặt tên vùng nhớ chia sẻ là `per_client` với dung lượng `10 MB`. Mỗi `1 MB` lưu được khoảng **16.000 địa chỉ IP**, nên `10m` quản lý được khoảng **160.000 IP** cùng lúc.
- **`rate=10r/s`**: Tốc độ trung bình tối đa là 10 request/giây (có thể viết theo phút như `30r/m` cho trang đăng nhập).

## 3. Hiểu đúng `burst`, `nodelay` và `delay`

Đây là phần người mới dễ cấu hình sai nhất. Giả sử bạn đặt `rate=10r/s` (tức 1 request mỗi 100 ms) và một người dùng tải trang làm trình duyệt bắn **15 request cùng một lúc** tại giây thứ 0:

| Cách cấu hình | Điều gì xảy ra với 15 request đến cùng lúc? | Khi nào nên dùng? |
|---|---|---|
| `limit_req zone=per_client;` *(không có `burst`)* | 1 request đầu đi qua, **14 request còn lại bị lỗi ngay lập tức**. | Rất hiếm dùng (dễ chặn nhầm người dùng thật). |
| `limit_req zone=per_client burst=20;` | 1 request đi ngay, 14 request xếp hàng và được xả chậm rãi cứ 100 ms / 1 request (request cuối phải chờ 1.4 giây). | Các tác vụ nền chấp nhận độ trễ. |
| `limit_req zone=per_client burst=20 nodelay;` | **Cả 15 request đi ngay lập tức không bị trễ**, nhưng slot trong hàng đợi vẫn chỉ được giải phóng dần theo tốc độ `10r/s`. Nếu bắn thêm quá 20 request liên tiếp sẽ bị từ chối. | API tương tác, website người dùng (phổ biến nhất). |
| `limit_req zone=per_client burst=20 delay=8;` | **8 request đầu đi ngay** (`nodelay`), 7 request tiếp theo được làm chậm đều đặn theo `rate`, vượt quá 20 mới trả lỗi. | Bảo vệ backend khỏi sốc tải đột ngột (Two-Stage Rate Limiting). |

> [!TIP]
> **Chọn nhanh cho người mới:** Với giới hạn theo từng client (`per_client`), hãy ưu tiên **`burst=... nodelay`** để người dùng thật không bị cảm giác chậm khựng. Với giới hạn tổng bảo vệ cụm backend (`per_backend`), hãy dùng **`burst=... delay=...`** để vừa hấp thụ đỉnh tải ngắn, vừa dàn đều request xuống máy chủ ứng dụng.

## 4. Phân biệt `limit_req` và `limit_conn`

- **`limit_req`** giới hạn **tốc độ request theo thời gian** (`req/s` hoặc `req/m`).
- **`limit_conn`** giới hạn **số kết nối đang mở đồng thời** tại một thời điểm (rất hữu ích để chống tấn công giữ kết nối chậm kiểu Slowloris hoặc ngăn 1 client tải đồng thời hàng trăm file lớn).

```nginx
http {
    limit_conn_zone $binary_remote_addr zone=client_conn:10m;

    server {
        location /api/ {
            limit_conn client_conn 64;
        }
    }
}
```

## 5. Cách ước lượng nhanh các tham số bằng Định luật Little

Thay vì đoán mò con số `rate`, `burst` hay `limit_conn`, bạn có thể ước lượng rất nhanh bằng **Định luật Little (Little's Law)** trong lý thuyết hàng đợi:

```text
L = λ * W
```

Trong đó:

- **`L` (Concurrency)**: Số request đang được xử lý đồng thời trên hệ thống (tương ứng `max_conns` ở upstream hoặc `limit_conn`).
- **`λ` (Throughput / Arrival Rate)**: Tốc độ request đến trung bình, tính bằng `req/s` (tương ứng `rate`).
- **`W` (Latency / Response Time)**: Thời gian trung bình để backend xử lý xong 1 request, tính bằng **giây**.

### Ví dụ tính toán thực tế từng bước

Giả sử bạn có một cụm backend gồm **2 máy chủ ứng dụng**, mỗi máy chủ xử lý an toàn tối đa **`max_conns = 40`** kết nối đồng thời, và thời gian phản hồi trung bình đo được là **`W = 0.5s`** (500 ms):

1. **Tính tổng sức chứa đồng thời của cụm (`L_max`)**:
   - `L_max = 2 server * 40 = 80` request đồng thời.
2. **Tính tốc độ tối đa lý thuyết (`λ_max`) theo Định luật Little**:
   - `λ_max = L_max / W = 80 / 0.5 = 160 req/s`.
3. **Chừa biên độ an toàn (headroom 60% - 70%) để ra `rate` tổng cho cụm backend**:
   - Khi tải cao hoặc database hơi chậm (`W` tăng lên `0.8s`), hệ thống cần khoảng đệm để không bị nghẽn dây chuyền:
   - `rate_backend = 160 * 0.65 ≈ 100r/s`.
4. **Chọn `burst` và `delay` cho cụm backend**:
   - Cho phép hấp thụ 1 giây lưu lượng đỉnh: `burst=100`.
   - Cho phép 30% đầu đi ngay, 70% còn lại xả đều: `delay=30` (`burst=100 delay=30`).
5. **Chọn `rate` và `burst` cho từng client (`per_client`)**:
   - Đặt thấp hơn tổng cụm (ví dụ 60% sức chứa cụm) để 1 client không thể chiếm trọn tài nguyên của mọi người khác: `rate=60r/s`, `burst=60 nodelay`.
6. **Chọn `limit_conn` cho từng client**:
   - Giả sử lúc cao điểm latency xấu nhất của 1 client là `W_worst = 1s` với tốc độ `λ = 60 req/s`, theo Định luật Little: `L = 60 * 1 = 60` kết nối đồng thời -> làm tròn lên **`limit_conn 64`**.

> [!NOTE]
> Nếu bạn chưa biết giá trị `W` (thời gian phản hồi trung bình) của backend, hãy đo trực tiếp bằng `ab`, `hey`, hoặc xem biến `$upstream_response_time` trong access log của NGINX. Khi latency thực tế thay đổi, bạn chỉ cần thay lại `W` vào công thức `λ = L / W` để tinh chỉnh lại `rate`.

## 6. Cấu hình mẫu thực tế đa tầng (Production-Ready)

Dưới đây là một cấu hình hoàn chỉnh kết hợp cả 3 lớp bảo vệ (**per-client**, **per-backend group**, **connection limit**), trả về mã chuẩn **`429 Too Many Requests`** kèm header **`Retry-After`** để client tự động thử lại lịch sự thay vì báo lỗi 5xx giả:

```nginx
# /etc/nginx/conf.d/api-gateway.conf

# 1. Khai báo các vùng nhớ đếm lưu lượng (đặt trong ngữ cảnh http)
limit_req_zone  $binary_remote_addr  zone=per_client:10m   rate=60r/s;
limit_req_zone  $target_backend      zone=per_backend:1m   rate=100r/s;
limit_conn_zone $binary_remote_addr  zone=client_conn:10m;

# Đổi mã trả về mặc định (503) sang chuẩn 429 Too Many Requests
limit_req_status      429;
limit_conn_status     429;
limit_req_log_level   warn;
limit_conn_log_level  warn;

# Tự động gắn header Retry-After: 1 chỉ khi response trả về mã 429
map $status $retry_after {
    429     "1";
    default "";
}

# Định tuyến theo user sau khi xác thực sang từng nhóm backend riêng
map $remote_user $target_backend {
    default   "invalid";
    "client_a" "http://backend_group_a";
    "client_b" "http://backend_group_b";
}

upstream backend_group_a {
    zone backend_group_a 64k;
    server 10.0.1.10:8080 max_conns=40 max_fails=3 fail_timeout=10s;
    server 10.0.1.11:8080 max_conns=40 max_fails=3 fail_timeout=10s;
    keepalive 64;
    keepalive_timeout 60s;
    keepalive_requests 1000;
}

upstream backend_group_b {
    zone backend_group_b 64k;
    server 10.0.2.10:8080 max_conns=40 max_fails=3 fail_timeout=10s;
    server 10.0.2.11:8080 max_conns=40 max_fails=3 fail_timeout=10s;
    keepalive 64;
    keepalive_timeout 60s;
    keepalive_requests 1000;
}

server {
    listen 443 ssl http2;
    server_name api.example.com;
    server_tokens off;

    ssl_certificate     /etc/nginx/ssl/tls.crt;
    ssl_certificate_key /etc/nginx/ssl/tls.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000" always;

    auth_basic           "API Gateway";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        if ($target_backend = "invalid") {
            return 403;
        }

        # Áp dụng 3 lớp bảo vệ đồng thời
        limit_conn client_conn 64;
        limit_req  zone=per_client  burst=60  nodelay;
        limit_req  zone=per_backend burst=100 delay=30;

        # Gắn Retry-After khi trả 429 (nhắc lại HSTS vì add_header trong location ghi đè cấp server)
        add_header Retry-After $retry_after always;
        add_header Strict-Transport-Security "max-age=31536000" always;

        proxy_pass $target_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_next_upstream off;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Authorization     "";
        proxy_set_header X-Remote-User     $remote_user;

        proxy_connect_timeout 5s;
        proxy_send_timeout    60s;
        proxy_read_timeout    60s;
    }
}
```

> [!WARNING]
> **Lưu ý 2 bẫy kinh điển khi dùng NGINX Rate Limiting:**
> 1. **Kế thừa `add_header`**: Nếu bạn khai báo bất kỳ `add_header` nào bên trong `location {}` (như `Retry-After`), NGINX sẽ **hủy toàn bộ** các `add_header` đã đặt ở cấp `server {}` (như `Strict-Transport-Security`). Do đó cần khai báo lại header bảo mật trong `location`.
> 2. **Đứng sau Load Balancer / Cloudflare**: Nếu có proxy đứng trước NGINX, `$binary_remote_addr` sẽ là IP của Load Balancer khiến mọi người dùng bị gom chung vào 1 hạn mức. Hãy cấu hình thêm `set_real_ip_from` và `real_ip_header X-Forwarded-For;` để NGINX lấy đúng IP thật của client.

## 7. Kiểm tra và vận hành cấu hình

Luôn kiểm tra cú pháp trước khi reload NGINX để tránh gián đoạn dịch vụ:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Dùng `ab` (ApacheBench) bắn thử một đợt tải nhanh để kiểm chứng mã `429` và header `Retry-After`:

```bash
# Gửi 200 request với 20 luồng đồng thời
ab -n 200 -c 20 https://api.example.com/health
```

Theo dõi log chặn lưu lượng trong `/var/log/nginx/error.log`:

```bash
sudo tail -f /var/log/nginx/error.log | grep -E "limiting requests|limiting connections"
```

Nếu bạn thấy các dòng `limiting requests, excess: ... by zone "per_client"` xuất hiện đúng khi vượt ngưỡng và client nhận về HTTP `429` kèm `Retry-After: 1`, hệ thống Rate Limiting của bạn đã hoạt động chuẩn xác.
