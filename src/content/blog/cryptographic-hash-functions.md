---
title: "Hàm băm mật mã (Cryptographic Hash Functions): Nguyên lý và ứng dụng thực tế"
description: "Tổng quan về hàm băm mật mã: 3 tính chất bảo mật cốt lõi, so sánh MD5, SHA-1, SHA-2, SHA-3, BLAKE3, các ứng dụng thực tế trong PKI, HMAC, lưu mật khẩu và những lỗi phổ biến cần tránh."
date: 2026-12-01
category: cryptography
tags: [cryptography, hash, sha256, hmac, security]
draft: false
---

Thử chạy hai lệnh sau trên terminal Linux, chỉ khác nhau đúng một ký tự viết thường (`h`) và viết hoa (`H`):

```bash
printf "hello" | sha256sum
# 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  -

printf "Hello" | sha256sum
# 185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969  -
```

Chỉ thay đổi đúng **1 bit** ở dữ liệu đầu vào nhưng toàn bộ chuỗi 64 ký tự hex (256 bit) đầu ra đã biến đổi hoàn toàn, không còn chút tương quan nào với chuỗi cũ. Hiện tượng này gọi là **Avalanche Effect (hiệu ứng tuyết lở)**, và đó là một trong những nền tảng giúp **hàm băm mật mã** trở thành viên gạch cốt lõi của gần như mọi hệ thống an toàn thông tin hiện đại.

## 1. Hàm băm mật mã là gì?

**Hàm băm (Hash Function)** là một hàm toán học `H(x) -> y` nhận dữ liệu đầu vào có độ dài bất kỳ (từ 1 byte cho tới file ISO vài GB) và ánh xạ ra một chuỗi bit có **độ dài cố định** gọi là **giá trị băm (hash digest)**.

Một hàm băm luôn có hai đặc tính cơ bản:

- **Tính xác định (Deterministic)**: Cùng một dữ liệu đầu vào luôn cho ra đúng một giá trị băm duy nhất.
- **Tính một chiều (One-way)**: Có thể tính xuôi `H(x)` rất nhanh, nhưng không có hàm ngược để khôi phục `x` từ giá trị băm.

Trong kỹ thuật phần mềm, cần phân biệt rõ hai nhóm hàm băm:

- **Hàm băm phi mật mã (Non-cryptographic hash)** như `CRC32`, `MurmurHash`, `xxHash`: Thiết kế tối ưu tốc độ cực cao để đánh chỉ mục bảng băm (hash table), cân bằng tải hoặc phát hiện lỗi bit ngẫu nhiên trên đường truyền. Chúng **không** chống lại kẻ tấn công chủ động cố tình giả mạo dữ liệu.
- **Hàm băm mật mã (Cryptographic hash)** như `SHA-256`, `SHA-3`, `BLAKE3`: Được thiết kế để giữ vững an toàn ngay cả khi đối phương biết toàn bộ thuật toán và chủ động tìm cách phá vỡ.

## 2. Ba tính chất bảo mật cốt lõi

Để được công nhận là an toàn trong mật mã học, một hàm băm `H` phải đồng thời thỏa mãn 3 tính chất:

1. **Kháng tiền ảnh (Pre-image resistance)**: Cho trước một giá trị băm `h`, không thể tính toán khả thi để tìm ra bất kỳ dữ liệu `m` nào sao cho `H(m) = h`. Đây chính là tính chất "một chiều".
2. **Kháng tiền ảnh thứ hai (Second pre-image resistance)**: Cho trước một dữ liệu `m1`, không thể tìm ra một dữ liệu khác `m2 != m1` sao cho `H(m2) = H(m1)`. Tính chất này ngăn kẻ tấn công sửa đổi một tệp tin hợp lệ nhưng vẫn giữ nguyên chữ ký số của tệp gốc.
3. **Kháng va chạm (Collision resistance)**: Không thể tìm ra *bất kỳ* cặp dữ liệu khác nhau `(m1, m2)` nào có cùng giá trị băm `H(m1) = H(m2)`.

> [!NOTE]
> **Nghịch lý ngày sinh (Birthday Paradox):** Do xác suất trùng lặp theo cặp tăng nhanh hơn nhiều so với tìm khớp một giá trị cố định, một hàm băm dài `n` bit có độ an toàn kháng tiền ảnh là 2<sup>n</sup>, nhưng độ an toàn **kháng va chạm** chỉ là 2<sup>n/2</sup>. Đó là lý do `SHA-256` (256 bit) cung cấp mức an toàn va chạm chuẩn 128 bit (2<sup>128</sup> phép thử).

## 3. Các họ hàm băm phổ biến: Nên dùng gì và tránh gì?

| Thuật toán | Độ dài đầu ra | Cấu trúc lõi | Trạng thái bảo mật | Khuyến nghị sử dụng |
|---|---|---|---|---|
| **MD5** | 128 bit | Merkle-Damgard | **Đã phá vỡ** (tạo va chạm trong vài giây) | Chỉ dùng cho checksum legacy không liên quan bảo mật |
| **SHA-1** | 160 bit | Merkle-Damgard | **Đã phá vỡ** (tấn công SHAttered 2017) | Cấm dùng cho TLS, PKI, chữ ký số |
| **SHA-256 / SHA-512** | 256 / 512 bit | Merkle-Damgard | **An toàn** | Lựa chọn mặc định cho PKI, TLS, kiểm toàn vẹn file, HMAC |
| **SHA-3 (Keccak)** | 224 - 512 bit | Sponge | **An toàn** | Miễn nhiễm *Length Extension Attack*, thay thế dự phòng cho SHA-2 |
| **BLAKE3** | 256 bit (mở rộng được) | Merkle Tree | **An toàn** | Tốc độ rất cao (hỗ trợ SIMD đa luồng), tối ưu cho file lớn |

## 4. Các ứng dụng thực tế quan trọng

### Kiểm tra toàn vẹn tệp tin (File Integrity)

Khi tải một file ISO hệ điều hành hoặc gói phần mềm từ internet, nhà phát hành luôn đính kèm tệp `SHA256SUMS` (thường đi kèm chữ ký GPG). Bạn kiểm chứng tệp tải về không bị lỗi hay cài mã độc chỉ bằng một lệnh:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

Nếu kết quả trả về `OK`, tệp tin của bạn khớp chính xác từng bit với bản gốc.

### Chữ ký số, PKI và Dấu thời gian (RFC 3161)

Các thuật toán ký số bất đối xứng như **RSA**, **ECDSA** hay **Ed25519** rất chậm và chỉ xử lý được khối dữ liệu nhỏ. Vì vậy trong thực tế, hệ thống **không bao giờ ký trực tiếp lên tệp tin gốc**:

1. Băm toàn bộ văn bản (hoặc tệp PDF hàng trăm MB) thành chuỗi `SHA-256` chỉ dài 32 byte.
2. Dùng khóa bí mật ký lên đúng 32 byte hash đó.

Tương tự, với dịch vụ cấp dấu thời gian **TSA (RFC 3161)**, máy trạm chỉ gửi **mã băm** của tài liệu lên máy chủ TSA mà không cần tải nội dung tài liệu gốc lên mạng. Bạn có thể xem chi tiết cách tạo và xác thực truy vấn TSA trong bài [Inspecting and Testing CRT, CRL, OCSP, and RFC 3161 TSA Services](/blog/pki-validation-ocsp-crl-tsa-openssl/).

### Xác thực thông điệp với HMAC

Hàm băm thuần chỉ kiểm tra được tính toàn vẹn, **không** chứng minh được ai là người gửi (vì ai cũng có thể sửa cả dữ liệu lẫn mã hash). Để vừa bảo vệ toàn vẹn vừa xác thực nguồn gửi bằng khóa bí mật chia sẻ trước, ta dùng **HMAC** (Hash-based Message Authentication Code):

```bash
printf "hello" | openssl dgst -sha256 -hmac "my-secret-key"
# SHA2-256(stdin)= 3ac7fc22f5cbd1aaaea11fac013d3e6f5d894fe2fc51ab98b6d3b1593a45255a
```

HMAC được dùng rộng rãi để ký Webhook (GitHub, Stripe), xác thực API nội bộ và ký token `JWT` (`HS256`).

> [!WARNING]
> **Không tự ghép chuỗi `SHA-256(secret + message)` để thay cho HMAC.** Các hàm băm theo cấu trúc Merkle-Damgard (như `MD5`, `SHA-1`, `SHA-256`) tồn tại lỗ hổng **Length Extension Attack**, cho phép kẻ tấn công nối thêm dữ liệu vào cuối thông điệp và tính ra mã băm hợp lệ mới mà không cần biết `secret`. Luôn sử dụng chuẩn `HMAC-SHA256` (hoặc hàm băm cấu trúc Sponge như `SHA-3`).

### Lưu trữ mật khẩu an toàn (Password Hashing)

Một sai lầm kinh điển là lưu `SHA-256(password)` vào cơ sở dữ liệu. `SHA-256` được thiết kế để chạy **càng nhanh càng tốt** - một dàn GPU hiện đại có thể thử hàng chục tỷ phép băm `SHA-256` mỗi giây, khiến mật khẩu bị bẻ khóa rất nhanh nếu cơ sở dữ liệu bị rò rỉ.

Để lưu mật khẩu, bắt buộc phải dùng các hàm băm chuyên dụng (KDF) **cố tình chạy chậm, tốn nhiều bộ nhớ (memory-hard)** và luôn kèm **salt ngẫu nhiên** cho từng tài khoản:

- **Argon2id** (khuyến nghị hàng đầu theo OWASP)
- **scrypt** hoặc **bcrypt** (lựa chọn thay thế phổ biến trên các hệ thống cũ)

### Lưu trữ định địa chỉ theo nội dung và Merkle Tree

- **Git**: Mỗi commit, tree và blob đều được định danh bằng giá trị băm nội dung cùng hash của commit cha. Chỉ cần sửa một dòng lịch sử cũ, toàn bộ chuỗi hash phía sau sẽ thay đổi.
- **Docker / OCI Container**: Mỗi layer và image được gắn định danh bất biến `sha256:<digest>`, đảm bảo bản chạy trên production đúng tuyệt đối với bản đã build.
- **Merkle Tree**: Cấu trúc cây băm giúp xác minh một bản ghi nằm trong tập dữ liệu khổng lồ với chi phí chỉ `O(log N)`, là nền tảng của **Certificate Transparency (CT Logs)**, hệ thống tệp ZFS/Btrfs và các mạng phân tán.

## 5. Những nhầm lẫn phổ biến cần tránh

Rất nhiều lập trình viên hay gọi nhầm "mã hóa mật khẩu bằng SHA-256". Ba khái niệm dưới đây hoàn toàn khác nhau:

| Khái niệm | Mục đích chính | Cần khóa bí mật? | Có giải mã ngược lại được không? | Ví dụ |
|---|---|---|---|---|
| **Encoding** | Biểu diễn dữ liệu để truyền tải an toàn | Không | Có (công khai) | Base64, URL encoding, Hex |
| **Encryption** | Bảo mật nội dung (Confidentiality) | Có | Có (khi có khóa) | AES-256-GCM, ChaCha20 |
| **Hashing** | Toàn vẹn và định danh (Integrity) | Không *(trừ HMAC)* | **Không** (một chiều) | SHA-256, SHA-3, BLAKE3, Argon2id |

## 6. Tra cứu nhanh các lệnh băm trên Linux

```bash
# Băm tệp tin bằng SHA-256
sha256sum archive.tar.gz

# Tạo danh sách checksum và kiểm tra lại
sha256sum *.tar.gz > SHA256SUMS
sha256sum -c SHA256SUMS

# Băm bằng BLAKE2b (có sẵn trong GNU coreutils)
b2sum archive.tar.gz

# Tính digest và HMAC bằng OpenSSL
openssl dgst -sha256 archive.tar.gz
openssl dgst -sha3-256 archive.tar.gz
printf "payload" | openssl dgst -sha256 -hmac "shared-secret"
```
