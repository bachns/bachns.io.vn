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

ML-DSA là một chữ ký kiểu **Schnorr** dùng kỹ thuật **Fiat-Shamir with Aborts**. Điểm khác biệt nằm ở vòng lặp ký: đôi khi chữ ký bị **huỷ bỏ** và người ký phải làm lại từ đầu.

### 3.1. Tạo khoá

Người ký tạo ra:

- **Ma trận công khai `A`**, sinh từ một hạt giống (seed) công khai.
- Hai **vector bí mật `s₁` và `s₂`** với các hệ số rất nhỏ.
- **Khoá công khai:** `t = A·s₁ + s₂`.

Toàn bộ bí mật nằm ở `s₁`, `s₂` (thực chất được mở rộng từ một seed bí mật 32 byte). Việc tách `s₁`, `s₂` ra khỏi `t` chính là bài toán Module-LWE/SIS, và đó là việc kẻ tấn công phải làm nếu muốn giả mạo.

### 3.2. Ký

Người ký lặp lại các bước sau cho tới khi thu được một chữ ký hợp lệ:

1. Chọn ngẫu nhiên vector `y`, rồi tính `w = A·y`.
2. Lấy phần bit cao của `w`: `w₁ = HighBits(w)`.
3. Tính thách thức `c = H(μ ‖ w₁)`, với `μ` là giá trị băm của thông điệp `M` gắn với khoá công khai.
4. Tính phản hồi `z = y + c·s₁`.
5. **Kiểm tra điều kiện huỷ:** nếu `z` vượt ngưỡng `‖z‖∞ ≥ γ₁ - β`, tức `z` đã để lộ dấu vết của `s₁`, thì **quay lại bước 1** với một `y` mới.
6. Nếu `z` đạt chuẩn, tính thêm vector "gợi ý" `h` để người xác minh khôi phục lại bit cao. Chữ ký là bộ ba `(c, z, h)`.

**Vì sao phải huỷ?** Nếu luôn xuất chữ ký, phân phối của `z` sẽ không đồng nhất mà lệch về phía `c·s₁`. Kẻ tấn công thu thập đủ nhiều chữ ký chỉ cần lấy trung bình là dần lộ ra `s₁`. Bằng cách chỉ giữ lại những `z` "trông ngẫu nhiên", phân phối chữ ký trở nên **độc lập hoàn toàn với khoá bí mật**. Kỹ thuật này gọi là *rejection sampling*.

Xác suất huỷ khá cao, khoảng **3 trong 4 lần thử bị huỷ**, nhưng mỗi lần thử rất rẻ nên tổng thời gian ký vẫn nhanh. Quan trọng hơn, kẻ tấn công **không thể biết** đã có bao nhiêu lần huỷ, nên số lần huỷ không tiết lộ gì về khoá bí mật.

### 3.3. Xác minh

Người xác minh không có khoá bí mật, nhưng vẫn tái tạo được phép tính của người ký nhờ một nhận xét then chốt. Xuất phát từ `z = y + c·s₁` và `t = A·s₁ + s₂`, ta có:

```text
A·z = A·(y + c·s₁) = A·y + c·(A·s₁) = w + c·(t - s₂)
```

Vì `s₂` rất nhỏ, `A·z` gần bằng `w + c·t`. Người xác minh loại bỏ phần đã biết bằng cách trừ đi `c·t₁·2^d` (với `t₁` là bit cao của `t` và `d = 13`), rồi dùng `h` để sửa vài bit lệch, thu lại đúng `w₁`:

```text
w₁' = UseHint(h, A·z - c·t₁·2^d)
```

Sau đó họ tính lại thách thức và so sánh:

```text
c' = H(μ ‖ w₁');  chấp nhận nếu c' = c  và  ‖z‖∞ < γ₁ - β
```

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
