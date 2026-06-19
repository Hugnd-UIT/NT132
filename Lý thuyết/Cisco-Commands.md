# TỔNG HỢP LỆNH CISCO

---

# I. LỆNH CẤU HÌNH CƠ BẢN

## 1. Lệnh Cấu Hình Host

### Đặt Hostname
```
Router(config)# hostname <router-name>
<router-name>(config)#
```

**Ví dụ:**
```
Router(config)# hostname R1
R1(config)#
```

### Đặt Password cho Privileged EXEC Mode
```
Router(config)# enable secret <privileged-password>
```

**Ví dụ:**
```
Router(config)# enable secret class
```

### Đặt Password cho User EXEC Mode
```
Router(config)# line console 0
Router(config-line)# password <console-password>
Router(config-line)# login
Router(config-line)# exit
```

**Ví dụ:**
```
Router(config)# line console 0
Router(config-line)# password cisco
Router(config-line)# login
Router(config-line)# exit
```

### Đặt Password cho Telnet
```
Router(config)# line vty 0 4
Router(config-line)# password <telnet-password>
Router(config-line)# login
Router(config-line)# exit
```

**Ví dụ:**
```
Router(config)# line vty 0 4
Router(config-line)# password cisco
Router(config-line)# login
Router(config-line)# exit
```

### Mã hóa mật khẩu
```
Router(config)# service password-encryption
```

### Đặt Banner MOTD
```
Router(config)# banner motd # <banner-message> #
```

**Ví dụ:**
```
Router(config)# banner motd # Warning: Authorized Access Only on Router R1 #
```

```
Router(config)# banner motd $ <banner-message> $
```

**Ví dụ:** 
```
Router(config)# banner motd $ Warning: Authorized Access Only on Router R1 $
```

---

## 2. Lệnh Cấu Hình Interface

### Cấu hình Interface Ethernet / FastEthernet / GigabitEthernet
```
Router(config)# interface <interface-type> <interface-number>
Router(config-if)# description <mô-tả-interface>
Router(config-if)# ip address <ip-address> <subnet-mask>
Router(config-if)# no shutdown
Router(config-if)# exit
```

**Ví dụ:**
```
R1(config)# interface gigabitethernet 0/1
R1(config-if)# description Link to LAN 2
R1(config-if)# ip address 192.168.11.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

### Cấu hình Interface Serial (DCE - Data Circuit-terminating Equipment)
```
Router(config)# interface <serial-interface>
Router(config-if)# description <mô-tả-kết-nối>
Router(config-if)# ip address <ip-address> <subnet-mask>
Router(config-if)# clock rate <tốc-độ-bps>
Router(config-if)# no shutdown
Router(config-if)# exit
```

**Ví dụ:**
```
R1(config)# interface serial 0/0/0
R1(config-if)# description Link to R2
R1(config-if)# ip address 209.165.200.225 255.255.255.252
R1(config-if)# clock rate 128000
R1(config-if)# no shutdown
R1(config-if)# exit
```

### Cấu hình Interface Serial (DTE - Data Terminal Equipment)
```
Router(config)# interface <serial-interface>
Router(config-if)# description <mô-tả-kết-nối>
Router(config-if)# ip address <ip-address> <subnet-mask>
Router(config-if)# no shutdown
Router(config-if)# exit
```

**Ví dụ:**
```
R2(config)# interface serial 0/0/0
R2(config-if)# description Link to R1
R2(config-if)# ip address 209.165.200.226 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
```

---

# II. ĐỊNH TUYẾN TĨNH (STATIC ROUTING)

## 1. Lệnh Định Tuyến Tĩnh

### Static Default Route
```
Router(config)# ip route 0.0.0.0 0.0.0.0 {<exit-interface> | <next-hop-ip-address>}
```

**Ví dụ:**
```
R3(config)# ip route 0.0.0.0 0.0.0.0 172.31.1.129
```

### Static Route to a Specific Network
```
Router(config)# ip route <destination-network> <subnet-mask> <next-hop-ip>
```

**Ví dụ:**
```
R1(config)# ip route 172.31.1.128 255.255.255.128 172.31.1.194
R1(config)# ip route 172.31.1.192 255.255.255.192 209.165.200.230
```

### Static Route to a Exit Interface
```
Router(config)# ip route <destination-network> <subnet-mask> <exit-interface>
```

**Ví dụ:**
```
R1(config)# ip route 10.0.0.0 255.255.0.0 serial 0/0/0
```

### Floating Static Route
```
Router(config)# ip route <destination-network> <subnet-mask> <next-hop-ip> <administrative-distance>
```

**Ví dụ:**
```
R4(config)# ip route 10.10.10.0 255.255.255.0 10.0.46.2 5
R4(config)# ip route 10.10.10.0 255.255.255.0 10.0.45.1 10
```

---

## 2. Các Bước Cấu Hình Định Tuyến Tĩnh

### Bước 1: Cấu hình cơ bản
- Đặt hostname
- Đặt password 
- Mã hóa password
- Đặt Banner MOTD

### Bước 2: Cấu hình IP Interfaces
- Cấu hình IP cho Ethernet/FastEthernet/Gigabit interface
- Cấu hình IP và clock rate cho Serial interfaces

### Bước 3: Cấu hình Static Routes
- Xác định các mạng đích
- Nhập lệnh ip route cho mỗi mạng
- Đặt default route nếu cần

### Bước 4: Kiểm tra
- Ping giữa các thiết bị
- Show ip route để xem bảng định tuyến
- Tracert để theo dõi đường đi

### Bước 5: Lưu cấu hình
- Sao lưu từ RAM vào NVRAM

---

## 3. Kiểm Tra Định Tuyến Tĩnh

### Kiểm tra bảng định tuyến
```
Router# show ip route
Router# show ip route | include static
```

### Kiểm tra chi tiết định tuyến
```
Router# show ip route static
```

### Kiểm tra kết nối
```
PC> ping <destination-ip-address>
```

**Ví dụ:**
```
PC> ping 192.168.30.2
```

### Kiểm tra đường truyền
```
PC> tracert <destination-ip-address>
```

**Ví dụ:**
```
PC> tracert 192.168.30.2
```

---

# III. ĐỊNH TUYẾN ĐỘNG (DYNAMIC ROUTING)

## 1. Định Tuyến RIPv2

### Kích hoạt RIPv2 trên Router
```
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# network <major-network-address>
Router(config-router)# no auto-summary
```

### Tắt update định tuyến
```
Router(config)# router rip
Router(config-router)# passive-interface <interface-type> <interface-number>
```

**Ví dụ:**
```
Router(config)# router rip
Router(config-router)# passive-interface gigabitethernet 0/0
```

### Ví dụ cấu hình RIPv2 đầy đủ
```
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# network <major-network-address-1>
Router(config-router)# network <major-network-address-2>
Router(config-router)# no auto-summary
Router(config-router)# passive-interface <interface-name>
Router(config-router)# exit
```

**Ví dụ:**
```
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# network 192.168.1.0
Router(config-router)# network 192.168.2.0
Router(config-router)# no auto-summary
Router(config-router)# passive-interface gigabitethernet 0/0
Router(config-router)# exit
```

---

## 2. Định Tuyến OSPF

### Kích hoạt OSPF trên Router
```
Router(config)# router ospf <process-id>
Router(config-router)# network <IP-Address> <wildcard_mask> area <area-id>
```

### Wildcard Mask
```
Wildcard = 255.255.255.255 - Subnet Mask
```

### Cách 1: OSPF với Wildcard Mask
```
Router(config)# router ospf <process-id>
Router(config-router)# router-id <router-id> (optional)
Router(config-router)# network <network-address> <wildcard-mask> area <area-id>
Router(config-router)# network <network-address> <wildcard-mask> area <area-id>
Router(config-router)# exit
```

**Ví dụ:**
```
Router(config)# router ospf 1
Router(config-router)# router-id 1.1.1.1
Router(config-router)# network 172.16.1.0 0.0.0.255 area 0
Router(config-router)# network 172.16.3.0 0.0.0.255 area 0
Router(config-router)# network 192.168.10.0 0.0.0.255 area 0
Router(config-router)# exit
```

### Cách 2: OSPF với Wildcard 0.0.0.0
```
Router(config)# router ospf <process-id>
Router(config-router)# network <interface-ip-address> 0.0.0.0 area <area-id>
Router(config-router)# network <interface-ip-address> 0.0.0.0 area <area-id>
Router(config-router)# exit
```

**Ví dụ:**
```
Router(config)# router ospf 1
Router(config-router)# network 172.16.1.1 0.0.0.0 area 0
Router(config-router)# network 172.16.3.1 0.0.0.0 area 0
Router(config-router)# network 192.168.10.1 0.0.0.0 area 0
Router(config-router)# exit
```

### Tắt update định tuyến
```
Router(config)# router ospf <process-id>
Router(config-router)# passive-interface <interface-type> <interface-number>
```

**Ví dụ:**
```
Router(config)# router ospf 1
Router(config-router)# passive-interface gigabitethernet 0/0
```

---

## 3. Kiểm Tra Định Tuyến Động

### Xem thông tin protocols
```
Router# show ip protocols
```

### Xem bảng định tuyến
```
Router# show ip route
```

### Xem chi tiết định tuyến
```
Router# show ip route <destination-network>
```

### Xem thông tin OSPF
```
Router# show ip ospf
Router# show ip ospf neighbor
Router# show ip ospf database
```

### Xem thông tin RIP
```
Router# show ip rip database
Router# show ip protocols | section rip
```

---

# IV. ACCESS CONTROL LIST (ACL)

## 1. Standard ACL

### Tạo Standard ACL
```
Router(config)# access-list <acl-number> {deny | permit | remark} source [source-wildcard]
```

### Số hiệu Standard ACL
- Khoảng 1-99 hoặc 1300-1999

### Ví dụ Standard ACL
```
! Cấm một host cụ thể
Router(config)# access-list <acl-number> deny host <source-ip-address>
Router(config)# access-list <acl-number> permit any

! Cấm một mạng con cụ thể
Router(config)# access-list <acl-number> deny <network-address> <wildcard-mask>
Router(config)# access-list <acl-number> permit any
```

**Ví dụ:**
```
! Cấm host 192.168.10.10
Router(config)# access-list 10 deny host 192.168.10.10
Router(config)# access-list 10 permit any

! Cấm mạng 192.168.10.0/24
Router(config)# access-list 10 deny 192.168.10.0 0.0.0.255
Router(config)# access-list 10 permit any
```

### Gán Standard ACL vào Interface
```
Router(config)# interface <interface-type> <interface-number>
Router(config-if)# ip access-group <acl-number> {in | out}
Router(config-if)# exit
```

**Ví dụ:**
```
Router(config)# interface gigabitethernet 0/0
Router(config-if)# ip access-group 10 in
Router(config-if)# exit
```

---

## 2. Extended ACL

### Tạo Extended ACL
```
Router(config)# access-list <acl-number> {deny | permit | remark} protocol 
  {source source-wildcard} [operator [port]] 
  {destination destination-wildcard} [operator [port]]
```

### Số hiệu Extended ACL
- Khoảng 100-199 hoặc 2000-2699

### Ví dụ Extended ACL
```
! Cho phép TCP port 80 (HTTP) từ mạng nguồn đến bất kỳ
Router(config)# access-list <acl-number> permit tcp <source-network> <source-wildcard> any eq 80
Router(config)# access-list <acl-number> permit tcp <source-network> <source-wildcard> any eq 443
Router(config)# access-list <acl-number> deny ip any any
```

**Ví dụ:**
```
Router(config)# access-list 103 permit tcp 192.168.10.0 0.0.0.255 any eq 80
Router(config)# access-list 103 permit tcp 192.168.10.0 0.0.0.255 any eq 443
Router(config)# access-list 103 deny ip any any
```

### Gán Extended ACL vào Interface
```
Router(config)# interface <interface-type> <interface-number>
Router(config-if)# ip access-group <acl-number> {in | out}
Router(config-if)# exit
```

**Ví dụ:**
```
Router(config)# interface serial 0/0/0
Router(config-if)# ip access-group 103 in
Router(config-if)# exit
```

### Các giao thức
```
- tcp: TCP Protocol
- udp: UDP Protocol
- icmp: ICMP Protocol
- ip: tất cả IP protocols
```

### Các toán tử so sánh
```
- eq: bằng
- ne: không bằng
- gt: lớn hơn
- lt: nhỏ hơn
- range: trong khoảng
```

### Các port thông dụng
```
- 20/21: FTP (data/control)
- 22: SSH (Secure Shell)
- 23: Telnet
- 25: SMTP (Simple Mail Transfer Protocol)
- 53: DNS (Domain Name Service)
- 67/68: DHCP (server/client)
- 80: HTTP (Hypertext Transfer Protocol)
- 110: POP3 (Post Office Protocol v3)
- 143: IMAP (Internet Message Access Protocol)
- 443: HTTPS (HTTP Secure)
```

---

## 3. Named ACL

### Tạo Named Standard ACL
```
Router(config)# ip access-list standard <n>
Router(config-std-nacl)# [sequence-number] {deny | permit} <source>
Router(config-std-nacl)# exit
```

### Tạo Named Extended ACL
```
Router(config)# ip access-list extended <n>
Router(config-ext-nacl)# [sequence-number] {deny | permit} protocol <source> <destination>
Router(config-ext-nacl)# exit
```

### Ví dụ Named Standard ACL
```
Router(config)# ip access-list standard <acl-name>
Router(config-std-nacl)# deny <network-address> <wildcard-mask>
Router(config-std-nacl)# permit any
Router(config-std-nacl)# exit

Router(config)# interface <interface-type> <interface-number>
Router(config-if)# ip access-group <acl-name> {in | out}
Router(config-if)# exit
```

**Ví dụ:**
```
Router(config)# ip access-list standard BLOCK_LAN2
Router(config-std-nacl)# deny 192.168.20.0 0.0.0.255
Router(config-std-nacl)# permit any
Router(config-std-nacl)# exit

Router(config)# interface gigabitethernet 0/0
Router(config-if)# ip access-group BLOCK_LAN2 out
Router(config-if)# exit
```

### Ví dụ Named Extended ACL
```
Router(config)# ip access-list extended <acl-name>
Router(config-ext-nacl)# [sequence-number] {permit | deny} <protocol> <source> <source-wildcard> <destination> <destination-wildcard> [operator port]
Router(config-ext-nacl)# exit

Router(config)# interface <interface-type> <interface-number>
Router(config-if)# ip access-group <acl-name> {in | out}
Router(config-if)# exit
```

**Ví dụ:**
```
Router(config)# ip access-list extended ALLOW_HTTP_HTTPS
Router(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255 eq 80
Router(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255 eq 443
Router(config-ext-nacl)# deny ip any any
Router(config-ext-nacl)# exit

Router(config)# interface serial 0/0/0
Router(config-if)# ip access-group ALLOW_HTTP_HTTPS in
Router(config-if)# exit
```

### Xóa ACE
```
Router(config-std-nacl)# no 10
```

---

## 4. Kiểm Tra Access Control List

### Xem tất cả ACL
```
Router# show access-lists
```

### Xem ACL cụ thể
```
Router# show access-lists <acl-number>
```

### Xem ACL trên Interface
```
Router# show ip interface <interface-type> <interface-number>
```

---

# V. LỆNH TIỆN ÍCH KHÁC

## 1. Chuyển Đổi Mode

### Từ User EXEC sang Privileged EXEC
```
Router> enable
Password: (nhập password)
Router#
```

### Từ Privileged EXEC sang Global Configuration Mode
```
Router# configure terminal
Router(config)#
```

### Từ Global Configuration Mode sang Interface Configuration Mode
```
Router(config)# interface gigabitethernet 0/1
Router(config-if)#
```

### Thoát khỏi chế độ hiện tại
```
Router(config-if)# exit
Router(config)# exit
Router# disable
Router>
```

---

## 2. Lưu Cấu Hình

```
Router# copy running-config startup-config
Destination filename [startup-config]?
[OK]
```

```
Router# write memory
Router# wr
```

---

## 3. Kiểm Tra Cấu Hình

### Kiểm tra phiên bản
```
Router# show version
```

### Kiểm tra Stack Memory
```
Router# show memory stacks
```

### Kiểm tra Flash Memory
```
Router# show flash
```

### Kiểm tra trạng thái Interface
```
Router# show ip interfaces brief
Router# show interface <interface-type> <interface-number>
```

**Ví dụ:**
```
Router# show interface gigabitethernet 0/1
Router# show interface serial 0/0/0
```

### Kiểm tra cấu hình Interface
```
Router# show running-config interface <interface-type> <interface-number>
```

**Ví dụ:**
```
Router# show running-config interface gigabitethernet 0/0
```

### Kiểm tra CPU
```
Router# show processes CPU
```

### Kiểm tra protocols
```
Router# show protocols
```

### Xem cấu hình đang chạy
```
Router# show running-config
```

### Xem cấu hình khởi động
```
Router# show startup-config
```

---

## 4. Xử Lý Sự Cố

### Xóa bảng định tuyến
```
Router# clear ip route *
```

### Xem các kết nối telnet
```
Router# show sessions
```

### Xem các cổng TCP/UDP
```
Router# show tcp brief all
```

### Thoát khỏi phiên telnet
```
Router# disconnect session-number
```

### Reset interface
```
Router(config-if)# shutdown                    
Router(config-if)# no shutdown                 

Hoặc:

Router# configure terminal
Router(config)# interface <interface-type> <interface-number>
Router(config-if)# shutdown
Router(config-if)# exit
```

---