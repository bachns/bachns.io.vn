---
title: "Cấu hình địa chỉ IP trên máy chủ Linux: Ubuntu và RHEL"
description: "Hướng dẫn ngắn gọn cách gán IP tĩnh, DHCP, gateway, DNS, IP phụ và route tĩnh trên Ubuntu Server (netplan) và RHEL (NetworkManager), kèm giải thích từng cấu hình."
date: 2026-03-15
category: linux
tags: [linux, networking, netplan, networkmanager, nmcli, ubuntu, rhel, sysadmin]
draft: false
lang: vi
---

Khi dựng một máy chủ mới hoặc chuyển máy chủ sang dải mạng khác, việc đầu tiên cần làm là gán địa chỉ IP. Bài này hướng dẫn những cấu hình phổ biến nhất cho **IPv4**: IP tĩnh, DHCP, gateway, DNS, IP phụ và route tĩnh. Nội dung tập trung vào hai hệ thống chiếm phần lớn máy chủ thực tế: **Ubuntu Server** dùng netplan, và **RHEL** (cùng Rocky, Alma) dùng NetworkManager.

## 1. Ba điều cần nắm trước khi sửa

**Tên interface không còn là `eth0`.** Các bản Linux hiện đại đặt tên interface theo vị trí phần cứng, ví dụ `ens5`, `enp3s0`, `eno1`. Bạn phải biết tên thật của interface mình cần cấu hình, vì mọi lệnh và mọi file đều tham chiếu theo tên này. Lệnh `ip -br link` liệt kê đủ.

**Tạm thời khác với vĩnh viễn.** Lệnh `ip` áp dụng thay đổi ngay lập tức nhưng **mất sạch khi reboot**. Muốn cấu hình tồn tại lâu dài, bạn phải sửa file cấu hình của hệ thống. Đây là lỗi phổ biến nhất của người mới: gõ `ip addr add` thấy chạy tốt, reboot xong thì địa chỉ biến mất.

**Mỗi distro lưu cấu hình một nơi.** Tra nhanh theo bảng sau:

| Distro | Công cụ chính | Nơi lưu cấu hình |
|---|---|---|
| Ubuntu Server 18.04+ | netplan (renderer systemd-networkd) | `/etc/netplan/*.yaml` |
| Ubuntu Desktop | NetworkManager | `nmcli` |
| RHEL 8/9, Rocky, Alma | NetworkManager | `/etc/NetworkManager/system-connections/` |
| RHEL 7 và cũ hơn | ifcfg (legacy) | `/etc/sysconfig/network-scripts/` |

**Cấu hình gồm bốn thành phần.** Một interface hoạt động đúng cần cả bốn, thiếu một cái là hỏng:

```text
   interface ens5
     |
     +-- Địa chỉ (address) : 192.168.1.10/24   danh tính của máy
     +-- Gateway           : 192.168.1.1       cửa ra internet
     +-- DNS               : 8.8.8.8           tra tên miền
     +-- Route tĩnh        : 10.20.0.0/16      đường đi riêng
```

## 2. Kiểm tra hiện trạng trước khi sửa

Luôn xem trạng thái hiện tại trước khi thay đổi bất cứ thứ gì:

```bash
ip -br link          # danh sách interface và trạng thái up/down
ip -br addr          # địa chỉ IP đang gán cho từng interface
ip route             # bảng định tuyến, dòng "default" là gateway
resolvectl status    # DNS đang dùng (Ubuntu Server)
```

Kết quả `ip -br addr` có dạng:

```text
lo      UNKNOWN   127.0.0.1/8 ::1/128
ens5    UP        192.168.1.10/24 fe80::5054:ff:fe12:3456/64
```

Cột thứ ba là địa chỉ kèm **prefix**. Phần `/24` nghĩa là 24 bit đầu dùng cho mạng, còn lại là phần của máy. Với `192.168.1.10/24`, mạng là `192.168.1.0` và máy là `.10`.

## 3. Ubuntu Server: cấu hình qua netplan

Ubuntu Server dùng **netplan**: bạn viết một file YAML, netplan dịch nó thành cấu hình cho systemd-networkd. Luồng chạy như sau:

```text
  /etc/netplan/01-netcfg.yaml        <- nơi bạn viết cấu hình
              |
              |  sudo netplan apply
              v
     systemd-networkd                <- trình kết xuất (renderer)
              |
              |  cấu hình kernel
              v
     ens5: 192.168.1.10/24           <- interface thật sự hoạt động
```

### 3.1. IP tĩnh

Mặc định Ubuntu Server đặt tên file `/etc/netplan/01-netcfg.yaml` (hoặc file do installer sinh ra). Nội dung cho một IP tĩnh:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens5:
      dhcp4: false
      addresses:
        - 192.168.1.10/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
        search: [noi-bo.example.com]
```

Giải thích từng khóa:

- `version: 2`: phiên bản định dạng netplan, luôn là 2.
- `renderer: networkd`: dùng systemd-networkd. Trên Ubuntu Server nên giữ dòng này.
- `ens5`: tên interface cần cấu hình, đặt dưới `ethernets`. Thay bằng tên thật của bạn.
- `dhcp4: false`: tắt DHCP cho IPv4, vì ta gán địa chỉ thủ công.
- `addresses`: danh sách địa chỉ IP kèm prefix, ví dụ `192.168.1.10/24`.
- `routes`: khai báo đường đi. Mục `to: default` cùng `via: 192.168.1.1` chính là **gateway mặc định**.
- `nameservers`: `addresses` là các máy chủ DNS, `search` là tên miền nội bộ được tự động nối thêm khi tra cứu.

> [!NOTE]
> Trong netplan cũ có khóa `gateway4`. Khóa này đã bị đánh dấu **deprecated**; dùng `routes` với `to: default` như trên là cách thay thế chính thức.

### 3.2. DHCP

Máy chủ nhận IP tự động thì cấu hình gọn hơn nhiều:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens5:
      dhcp4: true
```

### 3.3. Áp dụng cấu hình

Ba việc, đúng thứ tự:

```bash
sudo chmod 600 /etc/netplan/*.yaml   # netplan cảnh báo nếu quyền quá mở
sudo netplan try                     # áp dụng thử, tự hoàn tác sau 120 giây
sudo netplan apply                   # áp dụng thật
```

`netplan try` là điểm mạnh của netplan khi làm việc từ xa: nếu cấu hình sai và bạn mất kết nối, nó tự động khôi phục trạng thái cũ sau 120 giây, trừ khi bạn gõ Enter để xác nhận giữ lại.

> [!WARNING]
> **Cẩn thận mất kết nối SSH.** Nếu bạn đang SSH vào máy chủ và đổi sang một địa chỉ IP khác, phiên SSH hiện tại sẽ đứt ngay khi áp dụng. Hãy dùng `netplan try`, hoặc chuẩn bị sẵn một đường vào khác (KVM, IPMI, console của nhà cung cấp) trước khi thao tác.

## 4. RHEL: cấu hình qua NetworkManager (nmcli)

Trên RHEL 8/9 (và Rocky, Alma), NetworkManager quản lý toàn bộ mạng. Cách tương tác chuẩn là `nmcli`. Mỗi interface gắn với một "connection profile"; bạn sửa profile rồi bật lại.

### 4.1. IP tĩnh

```bash
sudo nmcli con mod ens5 ipv4.addresses 192.168.1.10/24
sudo nmcli con mod ens5 ipv4.gateway 192.168.1.1
sudo nmcli con mod ens5 ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli con mod ens5 ipv4.dns-search noi-bo.example.com
sudo nmcli con mod ens5 ipv4.method manual
sudo nmcli con up ens5
```

Giải thích từng thuộc tính:

- `ipv4.addresses`: địa chỉ kèm prefix. Thêm địa chỉ nữa bằng dấu `+` ở đầu, ví dụ `+ipv4.addresses 192.168.1.11/24`.
- `ipv4.gateway`: gateway mặc định.
- `ipv4.dns`: danh sách DNS, phân tách bằng dấu cách.
- `ipv4.dns-search`: tên miền nội bộ.
- `ipv4.method manual`: chuyển sang chế độ gán tĩnh. Thiếu bước này thì mọi thiết lập trên bị DHCP ghi đè.
- `nmcli con up ens5`: nạp lại profile để thay đổi có hiệu lực.

### 4.2. DHCP

```bash
sudo nmcli con mod ens5 ipv4.method auto
sudo nmcli con up ens5
```

### 4.3. File keyfile

`nmcli` lưu mọi thứ vào một file keyfile tại `/etc/NetworkManager/system-connections/ens5.nmconnection`. Bạn có thể sửa trực tiếp file này rồi chạy `sudo nmcli con reload`, nhưng cách qua `nmcli` an toàn hơn vì NetworkManager sẽ kiểm tra tính hợp lệ.

### 4.4. Bản legacy ifcfg

Trên RHEL 7, cấu hình nằm ở `/etc/sysconfig/network-scripts/ifcfg-ens5`:

```text
BOOTPROTO=static
IPADDR=192.168.1.10
PREFIX=24
GATEWAY=192.168.1.1
DNS1=8.8.8.8
ONBOOT=yes
```

> [!NOTE]
> Từ RHEL 9, gói `network-scripts` **không còn được cài mặc định**. Dạng ifcfg chỉ còn dùng cho các bản cũ; máy chủ mới nên dùng `nmcli`.

## 5. Các cấu hình phổ biến khác

### 5.1. Thêm IP phụ

Một interface có thể mang nhiều địa chỉ. Cách tạm thời:

```bash
sudo ip addr add 192.168.1.11/24 dev ens5
```

Để vĩnh viễn, thêm vào cấu hình:

- **netplan:** thêm dòng nữa vào danh sách `addresses` dưới `ens5`.
- **nmcli:** `sudo nmcli con mod ens5 +ipv4.addresses 192.168.1.11/24` rồi `nmcli con up ens5`.

### 5.2. Gateway và route tĩnh

Cần đi tới một dải nội bộ qua một gateway riêng, không qua gateway mặc định. Cách tạm thời:

```bash
sudo ip route add 10.20.0.0/16 via 192.168.1.254
```

Vĩnh viễn bằng netplan, thêm một mục vào `routes`:

```yaml
      routes:
        - to: default
          via: 192.168.1.1
        - to: 10.20.0.0/16
          via: 192.168.1.254
```

Với nmcli:

```bash
sudo nmcli con mod ens5 +ipv4.routes "10.20.0.0/16 192.168.1.254"
sudo nmcli con up ens5
```

### 5.3. DNS và search domain

Trên Ubuntu Server, netplan ghi DNS vào systemd-resolved. Kiểm tra bằng `resolvectl status`. File `/etc/resolv.conf` thường chỉ là một liên kết tới `systemd-resolved`, nên sửa trực tiếp file này sẽ bị ghi đè ở lần reboot sau.

Trên RHEL, DNS do NetworkManager quản lý; xem lại bằng `nmcli dev show ens5 | grep DNS`.

### 5.4. IPv6

Thêm một địa chỉ IPv6 tĩnh bằng cách khai báo kèm prefix:

- **netplan:** thêm `2001:db8::10/64` vào danh sách `addresses`; bật nhận tự động bằng `dhcp6: true`.
- **nmcli:** `sudo nmcli con mod ens5 ipv6.addresses 2001:db8::10/64` rồi đặt `ipv6.method manual` và `nmcli con up ens5`.

## 6. Kiểm tra và gỡ lỗi

Sau khi áp dụng, xác nhận lại bằng các lệnh ở mục 2. Bảng tra nhanh bốn lỗi thường gặp:

| Triệu chứng | Nguyên nhân thường gặp | Cách sửa |
|---|---|---|
| Không ping được máy cùng LAN | Sai prefix, ví dụ `/32` thay vì `/24` | Sửa lại phần sau dấu `/` |
| Ra được LAN nhưng không vào internet | Thiếu gateway mặc định | Thêm `to: default` (netplan) hoặc `ipv4.gateway` (nmcli) |
| `netplan apply` báo lỗi | Sai thụt lề YAML | YAML nhạy khoảng trắng, dùng dấu cách, không dùng Tab |
| nmcli sửa xong vẫn như cũ | Quên nạp lại profile | Chạy `sudo nmcli con up ens5` |

## 7. Checklist nhanh

| Muốn làm gì | Ubuntu Server (netplan) | RHEL (nmcli) |
|---|---|---|
| Gán IP tĩnh | Sửa `addresses` trong YAML | `nmcli con mod <if> ipv4.addresses ...` |
| Dùng DHCP | `dhcp4: true` | `nmcli con mod <if> ipv4.method auto` |
| Đặt gateway | `routes: - to: default via:` | `ipv4.gateway` |
| Đặt DNS | `nameservers.addresses` | `ipv4.dns` |
| Áp dụng | `netplan try` rồi `netplan apply` | `nmcli con up <if>` |
| Kiểm tra | `ip -br addr`, `ip route` | `ip -br addr`, `nmcli dev show` |

## Kết luận

Ubuntu Server cấu hình IP bằng netplan, viết trong `/etc/netplan/*.yaml` với các khóa `addresses`, `routes` và `nameservers`. RHEL cấu hình bằng `nmcli` với `ipv4.addresses`, `ipv4.gateway` và `ipv4.dns`. Dù dùng hệ nào, sau khi áp dụng hãy luôn kiểm tra lại bằng `ip -br addr` và `ip route`, và nhớ rằng thay đổi bằng lệnh `ip` chỉ có tác dụng tạm thời.

Các chủ đề nâng cao hơn như bond, bridge và VLAN sẽ được trình bày ở bài riêng.
