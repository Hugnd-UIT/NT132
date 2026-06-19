# Tổng Hợp Các Lệnh Linux

## CÚ PHÁP LỆNH

```
Command [options] [arguments]
```

**Trong đó:**
  - Command: Tên lệnh
  - Options: Tùy chọn (-<ký tự>)
  - Arguments: Tham số lệnh

**Ví dụ:**
```bash
ls -a -l /etc     # Command: ls, Options: -a -l, Arguments: /etc
```

**Ghi chú:**
- Có thể chạy nhiều lệnh cùng lúc bằng `;` hoặc `&&`:
  - `ls; pwd` - Chạy tuần tự
  - `ls && pwd` - Chạy nếu lệnh trước thành công
- Có thể kết hợp nhiều tùy chọn: 
  - `-aln` thay vì `-a -l -n`

## 1. PHÍM ĐIỀU KHIỂN TERMINAL

| Phím | Chức Năng |
|------|-----------|
| `Ctrl+C` | Huỷ bỏ tác vụ đang thực thi |
| `Ctrl+D` | End-of-file (EOF) |
| `Ctrl+\` | Thoát khỏi lệnh đang thực thi (quit) |
| `Ctrl+S` | Ngừng xuất màn hình |
| `Ctrl+Q` | Cho phép xuất màn hình |
| `Ctrl+H` | Xóa lùi 1 ký tự |
| `Ctrl+W` | Xóa lùi 1 từ |
| `Ctrl+U` | Xóa lùi đến đầu dòng |
| `Ctrl+K` | Xóa lùi đến cuối dòng |
| `Arrow Keys` | Di chuyển trên dòng lệnh |

## 2. LỆNH CƠ BẢN

| Lệnh | Mô Tả |
|------|-------|
| `date` | Hiển thị ngày giờ hệ thống |
| `who` | Cho biết người dùng đang đăng ký |
| `tty` | Xác định tập tin tty mình đang login vào |
| `cal` | Hiển thị lịch |
| `finger [username]` | Hiển thị thông tin người dùng |
| `chfn` | Thay đổi thông tin người dùng |
| `head [file]` | Xem nội dung từ đầu tập tin |
| `tail [file]` | Xem nội dung từ cuối tập tin |
| `hostname` | Xem, đổi tên máy |

## 3. LỆNH TRỢ GIÚP

| Lệnh | Mô Tả |
|------|-------|
| `man command` | Hiển thị hướng dẫn dòng lệnh |
| `info command` | Hiển thị hướng dẫn dạng Info |
| `man -k keyword` | Tìm kiếm lệnh theo từ khóa |

### Phím duyệt man page:
- `q` - Thoát
- `b` - Trang trước
- `spacebar` - Trang kế tiếp
- `/keyword` - Tìm kiếm trong nội dung

## 4. QUẢN TRỊ HỆ THỐNG

### Đăng nhập:
```
login: [username]
password: [mật khẩu]
```

### Đăng xuất:
```bash
exit                 
logout               
```

### Đổi tài khoản:
```bash
su [-] [username]  
su -                
```

### Đổi mật khẩu:
```bash
passwd [username]    
```

### Shutdown:
```bash
init 0               # Tắt máy (runlevel 0)
shutdown -hy t       # Tắt máy sau t phút
halt                 # Dừng hệ thống
poweroff             # Tắt nguồn máy
```

### Restart:
```bash
init 6               # Reboot (runlevel 6)
reboot               # Khởi động lại máy
shutdown -ry t       # Reboot sau t phút
```

## 5. QUẢN TRỊ NGƯỜI DÙNG (USER)

### Tạo tài khoản người dùng:
```bash
useradd [options] username
```

**Các tùy chọn (options):**
- `-c "mô tả"` - Mô tả thông tin tài khoản người dùng
- `-m` - Tạo thư mục chủ nếu chưa tồn tại
- `-u uid` - Chỉ định User ID
- `-g group` - Chỉ định nhóm chính (primary group)
- `-G group1,group2,...` - Danh sách nhóm phụ (secondary groups)
- `-d home_dir` - Chỉ định thư mục home tùy chỉnh
- `-s /bin/bash` - Chỉ định shell login

**Ví dụ:**
```bash
useradd -g students -c "Student 01" -m stud01
useradd -u 1001 -d /home/myuser -s /bin/bash myuser
```

### Xóa tài khoản người dùng:
```bash
userdel [-r] user
```

**Các tùy chọn:**
- `user` - Tên tài khoản muốn xóa
- `-r` - Xóa toàn bộ thư mục chủ và dữ liệu liên quan

**Ví dụ:**
```bash
userdel -r HungNguyen     
```

### Đổi mật khẩu:
```bash
passwd [username]    
passwd -l username   
passwd -u username   
passwd -d username  
passwd -f username   
```

### Đổi thông tin:
```bash
usermod [options] login
```

**Các tùy chọn:**
- `-L` - Khóa tài khoản
- `-U` - Mở khóa tài khoản
- `-l login_name` - Thay đổi tên tài khoản
- `-g group` - Thay đổi nhóm chính
- `-G group1,group2,...` - Thay đổi danh sách nhóm phụ
- `-d home_dir` - Thay đổi thư mục chủ
- `-c "mô tả"` - Thay đổi mô tả

**Ví dụ:**
```bash
usermod -c "MMT" -g students HungNguyen
usermod -L HungNguyen     
```

### Xem thông tin:
```bash
id [options] [username]
```

**Các tùy chọn:**
- `-u` - Chỉ hiển thị UID
- `-g` - Chỉ hiển thị GID chính
- `-G` - Hiển thị tất cả GID

**Ví dụ:**
```bash
id HungNguyen
id -u HungNguyen          
id -G HungNguyen          
```

## 6. QUẢN TRỊ NHÓM NGƯỜI DÙNG (GROUP)

### Tạo nhóm:
```bash
groupadd [options] group_name
```

**Các tùy chọn:**
- `-g gid` - Chỉ định Group ID (mặc định > 500)
- `-r` - Tạo nhóm hệ thống (GID từ 0-499)

**Ví dụ:**
```bash
groupadd students
groupadd -g 10 -o sales
```

### Xóa nhóm:
```bash
groupdel group_name
```

**Lưu ý:** Không thể xóa nhóm còn chứa thành viên, phải loại bỏ thành viên trước

**Ví dụ:**
```bash
groupdel sinhvien
```

### Thay đổi thông tin nhóm:
```bash
groupmod [options] group_name
```

**Các tùy chọn:**
- `-g group_id` - Thay đổi Group ID
- `-n name` - Thay đổi tên nhóm

**Ví dụ:**
```bash
groupmod -n sales marketing    
groupmod -g 1001 students      
```

## 7. QUẢN TRỊ MẠNG (NETWORk)

### Cấu hình giao diện mạng:
```bash
ifconfig [interface] [IP_address] [netmask] [up|down]
```

**Ví dụ:**
```bash
ifconfig ens33 192.168.1.12 netmask 255.255.255.0 up
ifconfig -a                    
```

### Cấu hình gateway:
```bash
route add default gw [gateway_IP]
```

**Ví dụ:**
```bash
route add default gw 192.168.1.1
```

### Cấu hình DHCP:
```bash
dhclient [interface]
```

**Ví dụ:**
```bash
dhclient ens33                 
```

### Xem giao diện mạng:
```bash
ifconfig -s
ip link show
```

### Xem bảng định tuyến:
```bash
route [-n]
route -n                      
```

### Xem thống kê mạng:
```bash
netstat [options]
```

**Các tùy chọn:**
- `-a` - Hiển thị tất cả connections
- `-n` - Hiển thị số (IP) thay vì tên
- `-t` - Chỉ TCP
- `-u` - Chỉ UDP
- `-p` - Hiển thị process ID

**Ví dụ:**
```bash
netstat -an                    
netstat -tunp                  
```

### Xem kết nối mạng:
```bash
ping [host/IP]
```

**Ví dụ:**
```bash
ping 172.29.2.1
ping www.google.com
```

### Truy vết tuyến đường:
```bash
traceroute [host]
```

**Ví dụ:**
```bash
traceroute student
```

### Phân giải tên miền:
```bash
host [domain]
nslookup [domain]
dig [domain]
```

**Ví dụ:**
```bash
host www.yahoo.com
nslookup google.com
dig example.com
```

### Nạp trình điều khiển thiết bị:
```bash
modprobe [-v] driver_name
```

**Ví dụ:**
```bash
modprobe -v 3c509
```

## 9. QUẢN TRỊ TẬP TIN (FILE)

### Sử dụng VI Editor:
```bash
vi /đường/dẫn/file
```

**Các phím thường dùng trong VI:**
- `i` - Insert mode (chèn)
- `Esc` - Thoát insert mode
- `:w` - Lưu file
- `:q` - Thoát
- `:wq` hoặc `:x` - Lưu và thoát
- `:q!` - Thoát không lưu
- `ZZ` - Lưu và thoát (2 lần Z)

**Ví dụ:**
```bash
vi /etc/sysconfig/network-scripts/ifcfg-ens33
```

### Danh sách tập tin cấu hình:
```bash
| File | Mô Tả |
|------|-------|
| `/etc/passwd` | Lưu trữ thông tin người dùng |
| `/etc/shadow` | Lưu mật khẩu mã hóa của người dùng |
| `/etc/group` | Lưu thông tin nhóm người dùng |
| `/etc/login.defs` | Cấu hình mặc định cho tạo user |
| `/etc/default/useradd` | Cấu hình mặc định useradd |
| `/etc/hosts` | Phân giải tên tĩnh |
| `/etc/resolv.conf` | Cấu hình DNS |
| `/etc/host.conf` | Thứ tự phân giải tên |
| `/etc/sysconfig/network` | Cấu hình mạng chung |
| `/etc/sysconfig/network-scripts/ifcfg-[interface]` | Cấu hình interface mạng |
| `/etc/grub/grub.conf` | Cấu hình GRUB bootloader |
| `/etc/lilo.conf` | Cấu hình LILO bootloader |
| `/etc/skel/` | Template cho thư mục home của user mới |
```

### Cấu hình mạng `/etc/sysconfig/network-scripts/ifcfg-ens33`:
```bash
TYPE=Ethernet
BOOTPROTO=none
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=no
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_FAILURE_FATAL=no
NAME=ens33
UUID=26f0321c-5287-435d-96d0-0092a6cc75d1
ONBOOT=no
HWADDR=00:0C:29:4A:24:A0
IPADDR=192.168.1.12
PREFIX=24
GATEWAY=192.168.1.1
DNS1=192.168.1.1
```

### Cấu hình mạng `/etc/resolv.conf`:
```bash
domain hcmuns.edu.vn
nameserver 172.29.9.1
nameserver 172.29.2.1
```

### Cấu hình mạng `/etc/hosts`:
```bash
127.0.0.1 localhost.localdomain localhost
172.29.9.254 gw.hcmuns.edu.vn gateway
```

### Restart dịch vụ mạng:
```bash
service network restart
systemctl restart network 
```

---