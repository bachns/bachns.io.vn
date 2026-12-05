---
title: "Cấu hình địa chỉ IP trên máy chủ Linux: Ubuntu và RHEL"
description: "Hướng dẫn ngắn gọn cách gán IP tĩnh, DHCP, gateway, DNS, IP phụ và route tĩnh trên Ubuntu Server (netplan) và RHEL (NetworkManager), kèm giải thích từng cấu hình."
date: 2026-03-15
category: linux
tags: [linux, networking, netplan, networkmanager, nmcli, ubuntu, rhel, sysadmin]
draft: false
lang: vi
---

Khi dựng một máy chủ mới hoặc chuyển máy chủ sang dải mạng khác, việc đầu tiên cần làm là gán địa chỉ IP. Bài này hướng dẫn những cấu hình phổ biến nhất cho **IPv4**: IP tĩnh, DHCP, gateway, DNS, IP phụ và route tĩnh. Nội dung tập trung vào hai hệ thống chiếm phần lớn máy chủ thực tế: **Ubuntu Server** dùng netplan, và **RHEL** (Rocky Linux, Oracle Linux) dùng NetworkManager.

## 1. Ba điều cần nắm trước khi sửa

**Tên interface không còn là `eth0`.** Các bản Linux hiện đại đặt tên interface theo vị trí phần cứng, ví dụ `ens5`, `enp3s0`, `eno1`. Bạn phải biết tên thật của interface mình cần cấu hình, vì mọi lệnh và mọi file đều tham chiếu theo tên này. Lệnh `ip -br link` liệt kê đủ.

**Tạm thời khác với vĩnh viễn.** Lệnh `ip` áp dụng thay đổi ngay lập tức nhưng **mất sạch khi reboot**. Muốn cấu hình tồn tại lâu dài, bạn phải sửa file cấu hình của hệ thống. Đây là lỗi phổ biến nhất của người mới: gõ `ip addr add` thấy chạy tốt, reboot xong thì địa chỉ biến mất.

**Mỗi distro lưu cấu hình một nơi.** Tra nhanh theo bảng sau:

| Distro                | Công cụ chính  | Nơi lưu cấu hình                          |
| --------------------- | -------------- | ----------------------------------------- |
| Ubuntu Server 18.04+  | netplan        | `/etc/netplan/*.yaml`                     |
| Ubuntu Desktop        | NetworkManager | `nmcli`                                   |
| RHEL 8/9, Rocky, Alma | NetworkManager | `/etc/NetworkManager/system-connections/` |
| RHEL 7 và cũ hơn      | ifcfg (legacy) | `/etc/sysconfig/network-scripts/`         |

**Chỉ địa chỉ là bắt buộc.** Một interface cần địa chỉ để có danh tính. Gateway cần khi phải ra ngoài mạng nội bộ. DNS là **tùy chọn**, chỉ dùng khi cần kết nối internet bằng tên miền. Route tĩnh cũng là **tùy chọn**, chỉ cần khi hệ thống có nhiều lớp mạng nội bộ:

```text
   interface ens5
     |
     +-- Địa chỉ (address) : 192.168.1.10/24   danh tính của máy (bắt buộc)
     +-- Gateway           : 192.168.1.1       cửa ra ngoài
     +-- DNS               : 8.8.8.8           tra tên miền (tùy chọn, khi cần internet)
     +-- Route tĩnh        : 10.20.0.0/16      đường đi riêng (tùy chọn)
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

> [!IMPORTANT]
> **Máy ảo trên cloud dùng cloud-init.** Nếu máy chủ là VPS hoặc VM do cloud-init quản lý (AWS, Proxmox, VMware, OpenStack), file cấu hình thường tên là `/etc/netplan/50-cloud-init.yaml` và **được cloud-init sinh lại mỗi lần khởi động**. Sửa trực tiếp file này mà không tắt quản lý mạng của cloud-init thì cấu hình sẽ bị **ghi đè về mặc định sau khi reboot**.

Cách xử lý: tắt phần mạng của cloud-init trước khi sửa, bằng cách tạo file `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg` với nội dung:

```yaml
network: {config: disabled}
```

Kiểm tra `/etc/netplan/` bằng `ls` để biết chính xác tên file cần sửa.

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
```

Giải thích từng khóa:

- `version: 2`: phiên bản định dạng netplan, luôn là 2.
- `renderer: networkd`: dùng systemd-networkd. Trên Ubuntu Server nên giữ dòng này.
- `ens5`: tên interface cần cấu hình, đặt dưới `ethernets`. Thay bằng tên thật của bạn.
- `dhcp4: false`: tắt DHCP cho IPv4, vì ta gán địa chỉ thủ công.
- `addresses`: danh sách địa chỉ IP kèm prefix, ví dụ `192.168.1.10/24`.
- `routes`: khai báo đường đi. Mục `to: default` cùng `via: 192.168.1.1` chính là **gateway mặc định**.
- `nameservers`: danh sách máy chủ DNS để tra tên miền khi ra internet. Đây là phần **tùy chọn**, có thể bỏ nếu máy chủ không cần kết nối internet bằng tên miền.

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

> [!TIP]
> Nếu bạn chạy `netplan try` rồi bấm Enter để xác nhận, cấu hình **đã được áp dụng**; không cần chạy lại `netplan apply`. Lệnh `netplan apply` chỉ dành cho trường hợp sửa file rồi áp dụng trực tiếp, không qua bước thử.

> [!WARNING]
> **Cẩn thận mất kết nối SSH.** Nếu bạn đang SSH vào máy chủ và đổi sang một địa chỉ IP khác, phiên SSH hiện tại sẽ đứt ngay khi áp dụng. Hãy dùng `netplan try`, hoặc chuẩn bị sẵn một đường vào khác (KVM, IPMI, console của nhà cung cấp) trước khi thao tác.

## 4. RHEL: cấu hình qua NetworkManager (nmcli)

Trên RHEL 8/9 (và Rocky, Alma), NetworkManager quản lý toàn bộ mạng. Cách tương tác chuẩn là `nmcli`.

**Phân biệt tên interface và tên connection profile.** Mỗi interface gắn với một "connection profile". Trên bản cài mới, tên profile thường là `ens5-profile` hoặc `Wired connection 1`, **không phải lúc nào cũng trùng tên card mạng** (`ens5`). Dùng sai tên, nmcli báo lỗi `unknown connection`. Luôn xem trước:

```bash
nmcli -f NAME,DEVICE con show
```

```text
NAME           DEVICE
ens5-profile    ens5
```

Mọi lệnh `nmcli con mod` dưới đây dùng tên ở cột **NAME**, ví dụ `"ens5-profile"`. Hãy thay bằng tên thật trên máy bạn.

### 4.1. IP tĩnh

```bash
sudo nmcli con mod "ens5-profile" ipv4.addresses 192.168.1.10/24
sudo nmcli con mod "ens5-profile" ipv4.gateway 192.168.1.1
sudo nmcli con mod "ens5-profile" ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli con mod "ens5-profile" ipv4.method manual
sudo nmcli con up "ens5-profile"
```

Giải thích từng thuộc tính:

- `ipv4.addresses`: địa chỉ kèm prefix. Thêm địa chỉ nữa bằng dấu `+` ở đầu, ví dụ `+ipv4.addresses 192.168.1.11/24`.
- `ipv4.gateway`: gateway mặc định.
- `ipv4.dns`: danh sách DNS, phân tách bằng dấu cách. Đây là phần **tùy chọn**, chỉ cần khi máy chủ phải phân giải tên miền để ra internet.
- `ipv4.method manual`: chuyển sang chế độ gán tĩnh. Thiếu bước này thì mọi thiết lập trên bị DHCP ghi đè.
- `nmcli con up "ens5-profile"`: nạp lại profile để thay đổi có hiệu lực.

### 4.2. DHCP

```bash
sudo nmcli con mod "ens5-profile" ipv4.addresses "" ipv4.gateway "" ipv4.method auto
sudo nmcli con up "ens5-profile"
```

Phải xóa cả `ipv4.addresses` và `ipv4.gateway` cũ, không chỉ đổi `ipv4.method auto`. Nếu bỏ qua bước xóa, NetworkManager sẽ **giữ lại địa chỉ tĩnh cũ song song** với địa chỉ mới cấp từ DHCP, khiến interface mang hai địa chỉ cùng lúc.

### 4.3. File keyfile

`nmcli` lưu mọi thứ vào một file keyfile tại `/etc/NetworkManager/system-connections/`. Tên file thường khớp với tên profile (ví dụ `ens5-profile.nmconnection`), có thể khác tên interface. Bạn có thể sửa trực tiếp file này rồi chạy `sudo nmcli con reload`, nhưng cách qua `nmcli` an toàn hơn vì NetworkManager sẽ kiểm tra tính hợp lệ.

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
- **nmcli:** `sudo nmcli con mod "ens5-profile" +ipv4.addresses 192.168.1.11/24` rồi `nmcli con up "ens5-profile"`.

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
sudo nmcli con mod "ens5-profile" +ipv4.routes "10.20.0.0/16 192.168.1.254"
sudo nmcli con up "ens5-profile"
```

### 5.3. DNS

DNS là phần **tùy chọn**, chỉ cần khi máy chủ phải kết nối internet bằng tên miền. Trên Ubuntu Server, netplan ghi DNS vào systemd-resolved; kiểm tra bằng `resolvectl status`. File `/etc/resolv.conf` thường chỉ là một liên kết tới `systemd-resolved`, nên sửa trực tiếp file này sẽ bị ghi đè ở lần reboot sau.

Trên RHEL, DNS do NetworkManager quản lý; xem lại bằng `nmcli dev show ens5 | grep DNS`.

### 5.4. IPv6

IPv6 thường không cần gán tay. Cơ chế tự động phổ biến nhất là **SLAAC** (Stateless Address Autoconfiguration), hoạt động dựa trên gói **Router Advertisement (RA)** do router trong mạng phát quảng bá. Bật nhận tự động bằng `accept-ra: true` (netplan) hoặc `ipv6.method auto` (nmcli).

Muốn gán địa chỉ IPv6 tĩnh thì khai báo thêm cả gateway, vì IPv6 không có khái niệm `gateway` riêng mà dùng route mặc định:

- **netplan:** thêm `2001:db8::10/64` vào `addresses`, và khai báo gateway IPv6 bằng một mục trong `routes`:

```yaml
      routes:
        - to: default
          via: 2001:db8::1
```

- **nmcli:**

```bash
sudo nmcli con mod "ens5-profile" ipv6.addresses 2001:db8::10/64
sudo nmcli con mod "ens5-profile" ipv6.gateway 2001:db8::1
sudo nmcli con mod "ens5-profile" ipv6.method manual
sudo nmcli con up "ens5-profile"
```

## 6. Kiểm tra và gỡ lỗi

Sau khi áp dụng, xác nhận lại bằng các lệnh ở mục 2. Bảng tra nhanh các lỗi thường gặp:

| Triệu chứng | Nguyên nhân thường gặp | Cách sửa |
|---|---|---|
| Không ping được máy cùng LAN | Sai prefix, ví dụ `/32` thay vì `/24` | Sửa lại phần sau dấu `/` |
| Ra được LAN nhưng không vào internet | Thiếu gateway mặc định | Thêm `to: default` (netplan) hoặc `ipv4.gateway` (nmcli) |
| `netplan apply` báo lỗi | Sai thụt lề YAML | YAML nhạy khoảng trắng, dùng dấu cách, không dùng Tab |
| nmcli sửa xong vẫn như cũ | Quên nạp lại profile | Chạy `sudo nmcli con up <ten-profile>` |
| nmcli báo `unknown connection` | Dùng tên interface thay vì tên profile | Lấy tên đúng từ `nmcli -f NAME con show` |
| Cấu hình netplan tự về mặc định sau reboot | cloud-init ghi đè | Tắt mạng của cloud-init (xem mục 3) |

## 7. Checklist nhanh

| Muốn làm gì | Ubuntu Server (netplan) | RHEL (nmcli) |
|---|---|---|
| Gán IP tĩnh | Sửa `addresses` trong YAML | `nmcli con mod <profile> ipv4.addresses ...` |
| Dùng DHCP | `dhcp4: true` | Xóa addresses/gateway cũ rồi `ipv4.method auto` |
| Đặt gateway | `routes: - to: default via:` | `ipv4.gateway` |
| Đặt DNS (tùy chọn) | `nameservers.addresses` | `ipv4.dns` |
| Áp dụng | `netplan try` (Enter là đủ) | `nmcli con up <profile>` |
| Kiểm tra | `ip -br addr`, `ip route` | `ip -br addr`, `nmcli dev show` |

## Kết luận

Ubuntu Server cấu hình IP bằng netplan, viết trong `/etc/netplan/*.yaml` với các khóa `addresses`, `routes` và `nameservers`. RHEL cấu hình bằng `nmcli` với `ipv4.addresses`, `ipv4.gateway` và `ipv4.dns`, lưu ý dùng **tên profile** chứ không phải tên interface. Trên máy ảo cloud, nhớ xử lý cloud-init trước khi sửa netplan. Dù dùng hệ nào, sau khi áp dụng hãy luôn kiểm tra lại bằng `ip -br addr` và `ip route`, và nhớ rằng thay đổi bằng lệnh `ip` chỉ có tác dụng tạm thời.

Các chủ đề nâng cao hơn như bond, bridge và VLAN sẽ được trình bày ở bài riêng.
