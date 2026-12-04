---
title: "ML-DSA: Chữ ký số hậu lượng tử hoạt động như thế nào?"
description: "Giải thích trực quan thuật toán chữ ký số ML-DSA (FIPS 204, CRYSTALS-Dilithium): từ bài toán lưới nhiều chiều, cơ chế Fiat-Shamir with Aborts, ba cấp độ bảo mật đến cách triển khai thực tế."
date: 2026-12-04
category: cryptography
tags: [cryptography, post-quantum, ml-dsa, dilithium, fips204, pki, security]
draft: false
lang: vi
---

Ngày 02/12/2026, Cơ quan An ninh Quốc gia Hoa Kỳ (NSA) ra khuyến cáo yêu cầu các hệ thống trọng yếu **tăng tốc chuyển đổi ngay lập tức** sang mật mã hậu lượng tử. Động lực lần này không chỉ là máy tính lượng tử trong tương lai, mà còn là các phát hiện toán học mới từ những phòng thí nghiệm AI tiên phong, khiến giới mật mã học đặt dấu hỏi lớn cho các đường cong elliptic 256-bit. Đây là nền tảng của gần như mọi chữ ký số đang chạy trên internet hôm nay.

RSA, ECDSA, Ed25519 đều dựa trên những bài toán mà máy tính lượng tử (thuật toán Shor) có thể phá vỡ. Vậy nếu bỏ chúng đi, chúng ta ký bằng gì? Câu trả lời được chuẩn hoá trong **FIPS 204**: thuật toán chữ ký số **ML-DSA** (Module-Lattice-Based Digital Signature Algorithm), trước đây nổi tiếng với tên **CRYSTALS-Dilithium**. Bài viết này giải thích ML-DSA hoạt động ra sao, chủ yếu bằng trực giác.

## 1. Chữ ký số thực chất là gì?

Một chữ ký số **không mã hoá nội dung**. Nó chỉ làm đúng một việc: chứng minh *người ký sở hữu một bí mật* mà **không tiết lộ bí mật đó**. Mọi thuật toán chữ ký đều cung cấp ba thao tác:

- **Tạo khoá (KeyGen):** sinh cặp khoá bí mật và khoá công khai.
- **Ký (Sign):** dùng khoá bí mật tạo chữ ký cho thông điệp.
- **Xác minh (Verify):** dùng khoá công khai kiểm tra chữ ký và tính toàn vẹn của thông điệp.

Thuật toán đủ mạnh khi kẻ tấn công, dù biết khoá công khai, vẫn **không thể giả mạo** chữ ký và **không thể khôi phục** khoá bí mật.

> [!NOTE]
> **Chữ ký khác trao đổi khoá.** ML-DSA (FIPS 204) để **ký và xác thực danh tính**, còn ML-KEM (FIPS 203) để **thoả thuận khoá phiên**. Một hệ thống thường cần cả hai.

## 2. Vì sao "lưới" lại khó?

ML-DSA dựa trên **bài toán lưới**, không phải phân tích thừa số hay logarit rời rạc.

**Lưới là gì?** Hãy hình dung một mạng điểm đều đặn trải khắp không gian. Trong 2 chiều, đó là các giao điểm của giấy kẻ ô ly; trong 3 chiều, nó giống các nút của một tinh thể. ML-DSA làm việc với lưới trong không gian **hàng trăm đến hàng nghìn chiều**, nơi trực giác không còn chạm tới. Trên lưới tồn tại hai bài toán nổi tiếng khó:

- **SVP (Shortest Vector Problem):** tìm vector ngắn nhất khác 0.
- **CVP (Closest Vector Problem):** tìm nút lưới gần nhất với một điểm cho trước.

Trong 2 chiều, giải hai bài toán này chỉ mất vài giây. Khi số chiều tăng, độ khó **bùng nổ theo cấp số nhân**, tới mức không thuật toán nào (kể cả lượng tử) giải được trong thời gian khả thi.

**Module-LWE và Module-SIS.** ML-DSA dùng một dạng lưới có cấu trúc gọi là *module lattice*, gắn với hai bài toán **Module-LWE** (Learning With Errors) và **Module-SIS** (Short Integer Solution). Nói đơn giản, Module-LWE là bài toán: *cho một hệ phương trình có nghiệm nhưng đã bị thêm nhiễu, hãy khôi phục nghiệm gốc*. Trong không gian nhiều chiều, việc này tương đương giải bài toán lưới khó ở trên.

**Vì sao máy tính lượng tử vẫn bó tay?** Thuật toán Shor phá được RSA/ECC vì các bài toán đó có **cấu trúc nhóm tuần hoàn** mà lượng tử khai thác được. Bài toán tìm vector ngắn trên lưới **không có cấu trúc đó**. Các thuật toán lượng tử cho lưới chỉ đạt **tăng tốc nhỏ**, không phá vỡ được bài toán nếu tham số đủ lớn.

## 3. ML-DSA hoạt động như thế nào?

ML-DSA là chữ ký kiểu **Schnorr**. Ý tưởng gốc rất đơn giản: **chứng minh bạn biết một bí mật mà không nói ra bí mật đó**. Người ký "trộn" bí mật với một số ngẫu nhiên để che nó đi, rồi trả lời một câu thách. Khác với chữ ký thường, ML-DSA **đôi khi phải huỷ chữ ký rồi làm lại**; ta sẽ thấy vì sao ở mục 3.3.

### 3.1. Tạo khoá

Người ký chuẩn bị:

- **Ma trận công khai `A`**, sinh từ một hạt giống (seed) công khai.
- **Vector bí mật `s₁` và `s₂`** với các hệ số rất nhỏ (gần 0).
- **Khoá công khai:** `t = A·s₁ + s₂`.

Bí mật nằm ở `s₁`, `s₂`. Kẻ tấn công biết `A` và `t`, nhưng việc tách `s₁`, `s₂` ra khỏi `t` chính là bài toán lưới khó ở phần 2. Toàn bộ bảo mật dựa vào chỗ đó.

### 3.2. Ký: che bí mật rồi trả lời thách thức

Khoá bí mật không bao giờ được gửi đi. Người ký làm ba việc:

1. **Chọn số che `y`** (ngẫu nhiên) và công bố một phần kết quả `w = A·y`.
2. **Nhận thách thức `c`**, sinh từ băm của thông điệp và `w`. Vì là băm, người ký không thể đoán trước `c`.
3. **Trả lời `z = y + c·s₁`**.

Sau đó người nhận chỉ cần `z` để tự kiểm tra, dù không hề biết `s₁`.

**Ví dụ nhỏ cho dễ hình dung.** Dùng số nhỏ để minh hoạ ý tưởng (ML-DSA thật làm việc với đa thức 256 hệ số và modulus `q = 8380417`). Giả sử bí mật `s = 3`, và khoá công khai `t = A·s = 5·3 = 15`.

**Ký thông điệp `M`:**

1. Chọn số che `y = 4`.
2. Tính `w = A·y = 5·4 = 20`.
3. Giả sử hàm băm cho thách thức `c = H(M ‖ w) = 2`.
4. Trả lời `z = y + c·s = 4 + 2·3 = 10`.
5. Gửi đi `(c = 2, z = 10)`.

**Xác minh (người nhận chỉ có `A = 5`, `t = 15`, `c = 2`, `z = 10`):**

1. Dựng lại `w' = A·z - c·t = 5·10 - 2·15 = 50 - 30 = 20`.
2. Băm lại `c' = H(M ‖ w') = 2`.
3. Vì `c' = c` nên chữ ký hợp lệ.

Điểm mấu chốt nằm ở bước 1 của phần xác minh: người nhận **không biết `s = 3`**, vậy mà vẫn dựng lại đúng `w = 20`. Lý do là:

```text
A·z = A·(y + c·s) = A·y + c·(A·s) = w + c·t
```

Nên chỉ cần trừ đi `c·t` là thu lại được `w`. Bí mật `s` đã biến mất khỏi phép tính, để lại một kết quả mà ai cũng kiểm tra được.

### 3.3. Vì sao đôi khi phải huỷ bỏ

Thử một số che khác: `y = 38`, thì `z = 38 + 2·3 = 44`, khá lớn. Vấn đề là `z = y + c·s`, nên nếu `z` quá lớn thì phần `c·s` đã "đẩy" `z` lên một cách rõ rệt. Kẻ tấn công thu nhiều chữ ký và nhìn vào phân phối của `z` sẽ dần suy ra `c·s`, từ đó lộ `s`.

Cách chống: người ký đặt một **ngưỡng an toàn**. Nếu `z` vượt ngưỡng, chữ ký bị **huỷ** và người ký chọn `y` mới rồi làm lại. Nhờ vậy, mọi chữ ký phát ra đều "trông ngẫu nhiên" và không tiết lộ gì về `s`. Kỹ thuật này gọi là *rejection sampling*.

Trong ML-DSA thật, khoảng **3 trong 4 lần thử bị huỷ**, nhưng mỗi lần thử rất rẻ nên tổng thời gian ký vẫn nhanh. Quan trọng hơn, kẻ tấn công **không thể biết** đã có bao nhiêu lần huỷ.

### 3.4. Xác minh: công thức đầy đủ

Trong thuật toán thật, `s₂` nhỏ nhưng khác 0, nên `A·z - c·t` chưa đúng bằng `w` mà lệch một chút. ML-DSA xử lý điều đó bằng cách tách `t` thành bit cao `t₁` và bit thấp, rồi dùng một vector "gợi ý" `h` để sửa vài bit lệch.

**Tạo khoá:**

```text
t = A·s₁ + s₂;   tách t = t₁·2^d + t₀   (với d = 13)
```

**Ký (lặp tới khi hợp lệ):**

```text
1. y ngẫu nhiên;  w = A·y;  w₁ = HighBits(w)
2. c = H(μ ‖ w₁),   với μ = H(H(pk) ‖ M)
3. z = y + c·s₁
4. nếu ‖z‖∞ ≥ γ₁ - β  thì huỷ, quay lại bước 1
5. h = MakeHint(-c·t₀, w - c·s₂ + c·t₀)
→ chữ ký  σ = (c, z, h)
```

**Xác minh:**

```text
1. nếu ‖z‖∞ ≥ γ₁ - β  thì từ chối
2. w₁' = UseHint(h, A·z - c·t₁·2^d)
3. c' = H(μ ‖ w₁')
→ hợp lệ nếu  c' = c
```

Vì sao bước 2 của phần xác minh hoạt động: thay `z = y + c·s₁` và dùng `t = A·s₁ + s₂`, ta khai triển được

```text
A·z            = w + c·(A·s₁)          (vì w = A·y)
A·s₁           = t - s₂
⟹ A·z - c·t₁·2^d = w + c·(t - s₂) - c·t₁·2^d
                 = w + c·(t₁·2^d + t₀) - c·s₂ - c·t₁·2^d
                 = w - c·s₂ + c·t₀
```

Kết quả này bằng `w` cộng thêm một lượng rất nhỏ `(c·t₀ - c·s₂)`, nên các bit cao vẫn trùng với `w₁`. Vector `h` chỉ cần sửa vài vị trí lệch, sau đó so sánh `c'` với `c` là đủ để kết luận.

Quá trình này **công khai và nhanh**, không cần chạm tới bất kỳ bí mật nào. Đó là lý do xác minh chữ ký số không đòi hỏi bạn phải tin tưởng người ký: chỉ cần tin vào toán học.

## 4. Ba cấp độ bảo mật và cái giá về kích thước

FIPS 204 định nghĩa ba bộ tham số. Con số trong tên (44/65/87) chỉ kích thước ma trận `A`: ML-DSA-65 dùng ma trận 6×5.

| | ML-DSA-44 | ML-DSA-65 | ML-DSA-87 |
|---|---|---|---|
| Mức bảo mật NIST | 2 | 3 | 5 |
| Tương đương cổ điển | ~AES-128 | ~AES-192 | ~AES-256 |
| Khoá công khai | 1.312 B | 1.952 B | 2.592 B |
| Khoá bí mật (mở rộng) | 2.560 B | 4.032 B | 4.896 B |
| **Chữ ký** | **2.420 B** | **3.309 B** | **4.627 B** |

Đặt cạnh thế giới hiện tại:

| Thuật toán | Khoá công khai | Chữ ký |
|---|---|---|
| Ed25519 | 32 B | 64 B |
| ECDSA P-256 | 64 B | ~64 B |
| **ML-DSA-65** | **1.952 B** | **3.309 B** |

Chữ ký phình từ 64 byte lên hơn **3 KB**, gấp khoảng 50 lần. Đây là **đánh đổi cốt lõi** của mật mã hậu lượng tử: an toàn trước máy lượng tử nhưng tốn băng thông và dung lượng lưu trữ hơn nhiều.

> [!TIP]
> **Chọn cấp độ nào?** **ML-DSA-65** là mặc định hợp lý cho phần lớn hệ thống. Dùng ML-DSA-44 khi băng thông bị hạn chế, và ML-DSA-87 cho dữ liệu cần bảo mật nhiều thập kỷ.

## 5. ML-DSA có thực sự an toàn không?

An toàn theo hiểu biết tốt nhất hiện có của nhân loại, với vài lưu ý:

- Bảo mật dựa trên độ khó của Module-LWE và Module-SIS, đã qua nhiều vòng phân tích độc lập của cộng đồng mật mã toàn cầu.
- Các kết quả tấn công lưới công bố giữa năm 2026 (từ nghiên cứu dùng AI) đều **mang tính lý thuyết**, không hạ được ML-DSA ở các tham số thực tế. Nhóm đánh giá sự cố mật mã (CIRG) gồm 21 chuyên gia hàng đầu đã xác nhận điều này.
- Rủi ro thực tế lớn nhất **không nằm ở thuật toán mà ở triển khai**: tấn công kênh kề (side-channel), sinh số ngẫu nhiên kém chất lượng, hoặc lỗi trong cơ chế nén "hint".

> [!WARNING]
> **Không tự viết lại thuật toán.** Hãy dùng thư viện đã kiểm định như OpenSSL 3.5+, BoringSSL hoặc liboqs. Một lỗi nhỏ có thể âm thầm phá huỷ toàn bộ bảo mật mà không để lại dấu hiệu.

## 6. Gặp ML-DSA ở đâu trong thực tế?

- **Chữ ký firmware và gốc tin cậy phần cứng (root of trust):** ưu tiên số một, vì gần như **không thể cập nhật** sau khi thiết bị đã xuất xưởng.
- **Chứng thư số PKI và TLS:** thay dần chữ ký ECDSA/RSA trong chứng thư số.
- **Code signing:** đảm bảo phần mềm không bị giả mạo.
- **SSH:** khoá lai `ssh-mldsa44-ed25519` (từ OpenSSH 10.6).
- **VPN, giao thức nội bộ, hợp đồng điện tử.**

Trong nhiều năm tới, cách tiếp cận hợp lý là **lai ghép**: dùng đồng thời một thuật toán cổ điển (như Ed25519) và một thuật toán hậu lượng tử (ML-DSA). Nếu một trong hai bị phá, hệ thống vẫn còn an toàn. Đây là lý do NSA lần đầu tiên chấp nhận cơ chế lai ghép trong khuyến cáo mới.

> [!NOTE]
> **Định danh chính thức.** Trong RFC 9881, ba bộ tham số ML-DSA có OID lần lượt là `2.16.840.1.101.3.4.3.17` (44), `...3.18` (65) và `...3.19` (87).

## 7. Năm hiểu nhầm thường gặp

1. **"Lưới là toán mới, chưa kiểm chứng."** Sai. Bài toán lưới đã được nghiên cứu hơn 25 năm.
2. **"Chữ ký to nghĩa là chậm."** Không đúng. Ký và xác minh vẫn rất nhanh; cái "to" chỉ là kích thước.
3. **"PQC sẽ thay thế hoàn toàn cổ điển."** Thực tế là chuyển đổi lai ghép kéo dài nhiều năm.
4. **"ML-DSA và ML-KEM là một."** Không. Một cái để ký, một cái để trao đổi khoá.
5. **"Chờ máy lượng tử ra đời rồi tính."** Quá muộn, vì kẻ tấn công đã áp dụng chiến thuật "thu thập trước, giải mã sau".

## 8. Kết luận

ML-DSA tóm gọn trong ba ý:

1. **Nó là gì:** thuật toán chữ ký số hậu lượng tử được chuẩn hoá trong FIPS 204, kế thừa CRYSTALS-Dilithium.
2. **Vì sao an toàn:** dựa trên độ khó của bài toán lưới (Module-LWE/SIS), nơi máy tính lượng tử không có lợi thế lớn.
3. **Cái giá:** chữ ký lớn hơn hàng chục lần và đòi hỏi triển khai cực kỳ cẩn thận.

Điểm tinh tế nhất của ML-DSA là cơ chế *Fiat-Shamir with Aborts* với việc huỷ bỏ 3/4 số lần thử. Nó nhắc ta một điều đẹp về mật mã học: đôi khi, để giữ bí mật, cách tốt nhất là **thỉnh thoảng từ chối trả lời**. Kẻ tấn công có được chữ ký cuối cùng nhưng không thể biết nó đến từ lần thử thứ nhất hay thứ năm.

Nếu bạn đang vận hành hạ tầng, việc cần làm ngay không phải là thay toàn bộ hệ thống, mà là **kiểm kê chữ ký số** trong firmware, PKI và SSH, rồi chuẩn bị lộ trình chuyển đổi sang ML-DSA.

---

### Tài liệu tham khảo

- **NIST FIPS 204**, *Module-Lattice-Based Digital Signature Standard* (08/2024).
- **NIST IR 8547**, *Transition to Post-Quantum Cryptography Standards* (10/2026).
- **RFC 9881**, định danh OID cho ML-DSA.
- **IETF/CFRG**, *Security Considerations for ML-DSA* (bản thảo).
- **NSA**, *Immediate Actions to Push Toward Post-Quantum* (CSA PP-26-4956, 12/2026).
- **Filippo Valsorda**: [words.filippo.io/nsa-advisory](https://words.filippo.io/nsa-advisory/).
