---
title: "ML-DSA: Chữ ký số hậu lượng tử hoạt động như thế nào?"
description: "Giải thích trực quan thuật toán chữ ký số ML-DSA (FIPS 204, CRYSTALS-Dilithium): từ bài toán lưới nhiều chiều, cơ chế Fiat-Shamir with Aborts, ba cấp độ bảo mật đến cách triển khai thực tế."
date: 2026-12-04
category: cryptography
tags: [cryptography, post-quantum, ml-dsa, dilithium, fips204, pki, security]
draft: false
lang: vi
---

Ngày 02/12/2026, Cơ quan An ninh Quốc gia Hoa Kỳ (NSA) ra khuyến cáo yêu cầu các hệ thống trọng yếu **tăng tốc chuyển đổi ngay lập tức** sang mật mã hậu lượng tử. Điều đáng chú ý: động lực lần này không chỉ là máy tính lượng tử trong tương lai, mà còn là các phát hiện toán học mới từ những phòng thí nghiệm AI tiên phong, khiến giới mật mã học đặt dấu hỏi lớn cho các đường cong elliptic 256-bit — nền tảng của gần như mọi chữ ký số đang chạy trên internet hôm nay.

RSA, ECDSA, Ed25519 đều dựa trên những bài toán mà máy tính lượng tử (thuật toán Shor) có thể phá vỡ. Vậy nếu bỏ chúng đi, chúng ta ký bằng gì?

Câu trả lời được chuẩn hoá trong **FIPS 204**: một thuật toán chữ ký số có tên **ML-DSA** (Module-Lattice-Based Digital Signature Algorithm), trước đây nổi tiếng với cái tên **CRYSTALS-Dilithium**. Bài viết này giải thích ML-DSA hoạt động ra sao — không cần công thức, chỉ cần trực giác.

## 1. Nhắc lại 30 giây: chữ ký số thực chất là gì?

Trước khi đi vào ML-DSA, cần chốt lại một ý cốt lõi mà ta hay quên. Một chữ ký số **không mã hoá nội dung**. Nó chỉ làm đúng một việc:

> Chứng minh rằng *"người ký sở hữu một bí mật"* — mà **không tiết lộ bí mật đó** cho bất kỳ ai, kể cả người kiểm tra.

Bất kỳ thuật toán chữ ký nào cũng phải cung cấp ba thao tác:

- **Tạo khoá (KeyGen):** sinh ra một cặp (khoá bí mật, khoá công khai). Khoá công khai được phát đi cho mọi người.
- **Ký (Sign):** dùng khoá bí mật tạo ra chữ ký cho thông điệp.
- **Xác minh (Verify):** dùng khoá công khai kiểm tra chữ ký là thật và thông điệp chưa bị sửa.

Thuật toán đủ mạnh khi kẻ tấn công, dù biết khoá công khai và thuật toán, vẫn **không thể giả mạo** chữ ký và **không thể khôi phục** khoá bí mật. ML-DSA, ML-KEM (dùng để trao đổi khoá) là hai anh em khác chức năng, đừng nhầm lẫn chúng.

> [!NOTE]
> **Chữ ký ≠ Trao đổi khoá.** ML-DSA (FIPS 204) để **ký/xác thực danh tính**. ML-KEM (FIPS 203) để **thoả thuận khoá phiên**. Một hệ thống thường cần cả hai.

## 2. Trực giác: bài toán "lưới" khó ở chỗ nào?

Điểm mấu chốt khiến ML-DSA "miễn nhiễm" với máy lượng tử nằm ở loại bài toán mà nó dựa vào. Không phải phân tích thừa số, không phải logarit rời rạc — mà là **bài toán trên lưới**.

### Lưới là gì?

Hãy tưởng tượng một mạng điểm đều đặn trải khắp không gian. Trong không gian **2 chiều**, đó là các giao điểm của giấy kẻ ô ly. Trong 3 chiều, nó giống các nút của một tinh thể. ML-DSA làm việc với "lưới" trong không gian **hàng trăm đến hàng nghìn chiều** — nơi trực giác của chúng ta không còn chạm tới được.

Trên lưới đó tồn tại hai bài toán nổi tiếng khó:

- **SVP (Shortest Vector Problem):** tìm vector ngắn nhất khác 0 trên lưới.
- **CVP (Closest Vector Problem):** cho một điểm bất kỳ, tìm nút lưới gần nó nhất.

Trong 2 chiều, giải hai bài toán này bằng mắt thường chỉ mất vài giây. Nhưng khi số chiều tăng lên, độ khó **bùng nổ theo cấp số nhân** — đến mức không thuật toán nào biết (kể cả thuật toán lượng tử tốt nhất ta biết) giải được trong thời gian khả thi.

### Module-LWE và Module-SIS

ML-DSA không dùng lưới tổng quát mà dùng một dạng có cấu trúc gọi là **module lattice**, gắn với hai bài toán **Module-LWE** (Learning With Errors) và **Module-SIS** (Short Integer Solution).

Diễn giải Module-LWE bằng lời thường: *"Cho một hệ phương trình có nghiệm, nhưng nghiệm đã bị thêm một chút nhiễu; hãy khôi phục lại nghiệm gốc."* Nghe có vẻ dễ, nhưng trong không gian nhiều chiều với nhiễu được thiết kế kỹ càng, việc khôi phục nghiệm tương đương với việc giải bài toán lưới khó ở trên.

> [!TIP]
> **Cấu trúc không làm suy yếu bảo mật.** Việc dùng "lưới có cấu trúc" (thay vì lưới ngẫu nhiên hoàn toàn) giúp khoá và chữ ký nhỏ hơn, tính toán nhanh hơn. Giới mật mã học đã nghiên cứu loại bài toán này hơn 25 năm và chưa tìm được cách tấn công hiệu quả.

### Vì sao máy tính lượng tử vẫn "bó tay"?

Đây là điểm nhiều người hiểu nhầm. Thuật toán Shor (mối đe doạ với RSA/ECC) hoạt động vì các bài toán đó có **cấu trúc nhóm tuần hoàn** mà máy lượng tử khai thác được bằng biến đổi Fourier lượng tử. Bài toán tìm vector ngắn trên lưới **không có cấu trúc đó**, nên Shor không áp dụng được. Đã có thuật toán lượng tử cho lưới (như của Grover hay các biến thể), nhưng chúng chỉ đạt được **tăng tốc nhỏ**, không phá vỡ được bài toán — miễn là tham số được chọn đủ lớn.

## 3. Giải phẫu ML-DSA: ba thao tác

ML-DSA là một chữ ký kiểu **Schnorr** với nhiều tối ưu hoá, dùng kỹ thuật **Fiat-Shamir with Aborts**. Hãy đi qua từng bước.

### 3.1. Tạo khoá (KeyGen)

Người ký bí mật tạo ra:

- Một **ma trận công khai `A`** — sinh từ một hạt giống (seed) công khai.
- Hai **vector bí mật `s₁` và `s₂`** — các đa thức có hệ số rất nhỏ.
- **Khoá công khai:** `t = A·s₁ + s₂`.

Toàn bộ bí mật nằm ở `s₁`, `s₂`. Khoá công khai `t` và ma trận `A` được phát đi. Tách `s₁`, `s₂` ra khỏi `t` chính là bài toán Module-LWE/SIS nói trên — và đó là điều kẻ tấn công phải làm nếu muốn giả mạo.

### 3.2. Ký (Sign) — ván bài "Fiat-Shamir with Aborts"

Đây là phần thú vị nhất và cũng là nơi ML-DSA khác biệt với chữ ký truyền thống. Quá trình ký giống một ván ba nước:

**Nước 1 — Cam kết:** người ký chọn ngẫu nhiên một vector `y` (gọi là "mặt nạ"), tính `w = A·y`, rồi gửi đi một phần rút gọn của `w` (gọi là `HighBits(w)`). Giống như úp một lá bài xuống bàn.

**Nước 2 — Thách thức:** con số thách thức `c` được sinh ra từ băm (hash) của thông điệp và cam kết `w`. Vì dựa trên băm, người ký **không thể đoán trước** `c` — đây gọi là "biến đổi Fiat-Shamir", biến giao thức tương tác thành chữ ký không cần tương tác.

**Nước 3 — Phản hồi:** người ký trả lời bằng `z = y + c·s₁`.

Nếu dừng ở đây, có một lỗ hổng chết người: **`z` sẽ rò rỉ thông tin về `s₁`**. Vì `y` là ngẫu nhiên nhưng `c·s₁` lại tương quan với khoá bí mật, kẻ tấn công thu thập đủ nhiều chữ ký chỉ cần lấy trung bình là dần lộ ra `s₁`.

Đó là lý do ML-DSA cần bước thứ tư — và cũng là "linh hồn" của thuật toán:

**Nước 4 — Kiểm tra và huỷ (Abort).** Người ký kiểm tra: liệu `z` có "trông giống như được sinh ngẫu nhiên" hay không?
- Nếu **`z` vượt ngưỡng** (quá lớn, cho thấy dấu vết của `c·s₁`), người ký **huỷ toàn bộ** và **làm lại từ đầu** với `y` mới.
- Nếu `z` đạt chuẩn, chữ ký `(z, c)` được xuất ra.

> [!IMPORTANT]
> **Vì sao phải huỷ?** Cơ chế gọi là *rejection sampling*. Nếu luôn xuất chữ ký, phân phối của `z` sẽ không đồng nhất mà lệch về phía `c·s₁`, khiến khoá bí mật rò rỉ theo thời gian. Bằng cách chỉ giữ lại những `z` "trông ngẫu nhiên", phân phối chữ ký trở nên **độc lập hoàn toàn với khoá bí mật**.

Điểm gây ngạc nhiên cho nhiều người: xác suất huỷ rất cao — khoảng **3 trong 4 lần thử bị huỷ**. Chỉ khoảng 1/4 đến 1/5 lần thử cho ra chữ ký hợp lệ. Nhưng vì mỗi lần thử cực rẻ, tổng thời gian ký vẫn rất nhanh.

Và đây là điều đẹp về mặt bảo mật: kẻ tấn công **không thể biết** đã có bao nhiêu lần huỷ xảy ra. Số lần huỷ không tiết lộ gì về khoá bí mật ngoài những gì chính chữ ký cuối cùng đã tiết lộ — mà theo lý thuyết, nó tiết lộ *con số không*.

### 3.3. Xác minh (Verify)

Người nhận dùng khoá công khai để tái tạo lại cam kết từ chữ ký và thách thức, rồi kiểm tra tính khớp. Quá trình này **công khai và nhanh**, không cần chạm tới bất kỳ bí mật nào. Đây là lý do chữ ký số đáng tin: xác minh không đòi hỏi bạn phải tin tưởng người ký.

## 4. Ba cấp độ bảo mật & cái giá về kích thước

FIPS 204 định nghĩa ba bộ tham số. Con số đầu trong tên (44/65/87) chỉ kích thước ma trận `A`: ML-DSA-65 dùng ma trận 6×5.

| | ML-DSA-44 | ML-DSA-65 | ML-DSA-87 |
|---|---|---|---|
| Mức bảo mật NIST | 2 | 3 | 5 |
| Tương đương cổ điển | ~AES-128 | ~AES-192 | ~AES-256 |
| Khoá công khai | 1.312 B | 1.952 B | 2.592 B |
| Khoá bí mật (mở rộng) | 2.560 B | 4.032 B | 4.896 B |
| **Chữ ký** | **2.420 B** | **3.309 B** | **4.627 B** |

Và đây là cú sốc về kích thước cần chấp nhận. So sánh với thế giới hiện tại:

| Thuật toán | Khoá công khai | Chữ ký |
|---|---|---|
| Ed25519 | 32 B | 64 B |
| ECDSA P-256 | 64 B | ~64 B |
| **ML-DSA-65** | **1.952 B** | **3.309 B** |

Chữ ký phình từ 64 byte lên hơn **3 KB** — gấp khoảng 50 lần. Đây là **đánh đổi cốt lõi** của mật mã hậu lượng tử: an toàn trước máy lượng tử, nhưng "đắt" hơn nhiều về băng thông và dung lượng lưu trữ.

> [!TIP]
> **Chọn cấp độ nào?** **ML-DSA-65** là lựa chọn mặc định hợp lý cho phần lớn hệ thống. ML-DSA-44 khi băng thông bị hạn chế và không cần bảo mật dài hạn. ML-DSA-87 cho dữ liệu cần bảo mật nhiều thập kỷ hoặc thông tin tối mật.

## 5. ML-DSA có thực sự an toàn không?

Câu trả lời trung thực: **an toàn theo hiểu biết tốt nhất hiện có của nhân loại** — với vài lưu ý.

- Bảo mật dựa trên độ khó của Module-LWE và Module-SIS, đã qua nhiều vòng phân tích độc lập của cộng đồng mật mã toàn cầu.
- Các kết quả tấn công lưới công bố giữa năm 2026 (liên quan tới nghiên cứu dùng AI) đều **mang tính lý thuyết**, không hạ được ML-DSA ở các tham số thực tế. Nhóm đánh giá sự cố mật mã (CIRG) gồm 21 chuyên gia hàng đầu đã xác nhận điều này.
- Rủi ro thực tế lớn nhất **không nằm ở thuật toán**, mà ở **triển khai**: tấn công kênh phụ (side-channel), sinh số ngẫu nhiên kém chất lượng, hoặc lỗi trong cơ chế nén "hint". Đây cũng là nơi các hệ mật mã truyền thống sụp đổ nhiều nhất trong lịch sử.

> [!WARNING]
> **Không tự viết lại thuật toán.** Hãy dùng thư viện đã được kiểm định như OpenSSL 3.5+, BoringSSL, hoặc liboqs. Một lỗi nhỏ trong ML-DSA có thể âm thầm phá huỷ toàn bộ bảo mật mà không để lại dấu hiệu.

## 6. Bạn sẽ gặp ML-DSA ở đâu trong thực tế?

Chữ ký hậu lượng tử không chỉ dành cho tài liệu mật. Nó xuất hiện ở những nơi nó bảo vệ danh tính và tính toàn vẹn:

- **Chữ ký firmware và gốc tin cậy phần cứng (root of trust):** ưu tiên số một, vì những thành phần này gần như **không thể cập nhật** sau khi thiết bị đã xuất xưởng. Ký firmware bằng ML-DSA ngay từ đầu sẽ tránh phải thu hồi phần cứng.
- **Chứng chỉ PKI và chứng chỉ TLS:** thay thế dần chữ ký ECDSA/RSA trong chứng chỉ số.
- **Code signing:** đảm bảo phần mềm không bị giả mạo kể cả khi máy lượng tử ra đời.
- **SSH:** khoá lai `ssh-mldsa44-ed25519` (từ OpenSSH 10.6), kết hợp ML-DSA với Ed25519.
- **VPN, giao thức nội bộ, hợp đồng điện tử.**

### Chiến lược "hai ổ khoá" (Hybrid)

Trong nhiều năm tới, cách tiếp cận hợp lý là **kết hợp cổ điển + hậu lượng tử**: dùng đồng thời một thuật toán cũ (như Ed25519) và một thuật toán mới (ML-DSA). Nếu một trong hai bị phá, hệ thống vẫn còn an toàn. Đây là lý do NSA lần đầu tiên chấp nhận cơ chế lai ghép trong khuyến cáo mới — một thay đổi lập trường quan trọng.

> [!NOTE]
> **Định danh chính thức.** Trong RFC 9881, ba bộ tham số ML-DSA có OID lần lượt là `2.16.840.1.101.3.4.3.17` (44), `...3.18` (65) và `...3.19` (87). Nếu bạn xử lý chứng chỉ, các con số này là thứ bạn cần tra cứu.

## 7. Năm hiểu nhầm thường gặp

1. **"Lưới là toán mới, chưa được kiểm chứng."** — Sai. Bài toán lưới đã được nghiên cứu hơn 25 năm; đây là một trong những hướng mật mã được soi kỹ nhất hiện nay.
2. **"Chữ ký to nghĩa là chậm."** — Không đúng. Ký và xác minh ML-DSA vẫn rất nhanh. Cái "to" chỉ là **kích thước** chữ ký, không phải thời gian xử lý.
3. **"PQC sẽ thay thế hoàn toàn cổ điển."** — Thực tế là chuyển đổi **lai ghép** kéo dài nhiều năm, không phải một lần đổi trắng sang đen.
4. **"ML-DSA và ML-KEM là một."** — Không. Một cái để **ký**, một cái để **trao đổi khoá**. Hai bài toán, hai chuẩn (FIPS 204 và FIPS 203).
5. **"Chờ máy lượng tử ra đời rồi tính."** — Quá muộn. Kẻ tấn công đã áp dụng chiến thuật *"thu thập trước, giải mã sau"*: thu dữ liệu mã hoá hôm nay, giải mã khi lượng tử đủ mạnh.

## 8. Kết luận

ML-DSA có thể tóm gọn trong ba ý:

1. **Nó là gì:** thuật toán chữ ký số hậu lượng tử được chuẩn hoá trong FIPS 204, kế thừa CRYSTALS-Dilithium.
2. **Vì sao an toàn:** bảo mật dựa trên độ khó của bài toán lưới (Module-LWE/SIS), loại bài toán mà máy tính lượng tử không có lợi thế lớn.
3. **Cái giá phải trả:** chữ ký lớn hơn hàng chục lần và yêu cầu triển khai cực kỳ cẩn thận, nhưng đổi lại là sự an toàn bền vững trước tương lai.

Điểm tinh tế nhất của ML-DSA — cơ chế *Fiat-Shamir with Aborts* với việc huỷ bỏ 3/4 số lần thử — nhắc chúng ta một điều đẹp về mật mã học: đôi khi, để giữ bí mật, cách tốt nhất là **thỉnh thoảng từ chối trả lời**. Kẻ tấn công có được chữ ký cuối cùng, nhưng không có cách nào phân biệt được nó đến từ lần thử đầu tiên hay lần thử thứ năm. Và chính sự "mơ hồ" đó là lớp bảo vệ.

Nếu bạn đang vận hành hạ tầng, việc cần làm ngay không phải là thay toàn bộ hệ thống, mà là **kiểm kê chữ ký số** trong firmware, PKI và SSH của mình — và bắt đầu chuẩn bị lộ trình chuyển đổi sang ML-DSA.

---

### Tài liệu tham khảo

- **NIST FIPS 204** — *Module-Lattice-Based Digital Signature Standard* (08/2024).
- **NIST IR 8547** — *Transition to Post-Quantum Cryptography Standards* (10/2026).
- **RFC 9881** — Định danh OID cho ML-DSA.
- **IETF/CFRG** — *Security Considerations for ML-DSA* (bản thảo).
- **NSA** — *Immediate Actions to Push Toward Post-Quantum* (CSA PP-26-4956, 12/2026).
- Bài phân tích của **Filippo Valsorda**: [words.filippo.io/nsa-advisory](https://words.filippo.io/nsa-advisory/).
