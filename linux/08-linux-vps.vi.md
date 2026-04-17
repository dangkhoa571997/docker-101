# 🐧 Linux / VPS - Thao Tác Thuần Thục

> Ubuntu / Debian | Cập nhật: 2026-04-17

---

## 1. Memory (RAM)

### 1.1 Xem tổng quan RAM

```bash
# Xem RAM tổng quan (MB)
free -m
# -m  = Megabytes
# -g  = Gigabytes
# -h  = Human-readable (tự chọn đơn vị)
# -s 2 = Refresh mỗi 2 giây (watch mode)

free -h
# Output:
#               total   used   free  shared  buff/cache  available
# Mem:           15Gi   4.2Gi  8.1Gi  512Mi    3.0Gi      10Gi
# Swap:         2.0Gi   100Mi  1.9Gi

# Giải thích:
# total      = Tổng RAM vật lý
# used       = Đang dùng (bao gồm buff/cache)
# free       = Thực sự trống
# buff/cache = Buffer + cache (kernel dùng, có thể giải phóng)
# available  = Thực tế có thể dùng được (= free + buff/cache có thể giải phóng)

# Xem chi tiết từng thành phần
cat /proc/meminfo

# Chỉ lấy một số thông số
grep -E "^(MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree)" /proc/meminfo
```

### 1.2 Top process theo Memory

```bash
# ps: Xem process dùng nhiều RAM nhất
ps aux --sort=-%mem | head -20
# aux   = a (all users) u (user format) x (no tty)
# --sort=-%mem = Sắp xếp giảm dần theo %MEM
# head -20     = Chỉ lấy 20 dòng đầu

# Các cột quan trọng:
# %CPU  = Phần trăm CPU sử dụng
# %MEM  = Phần trăm RAM sử dụng
# RSS   = Resident Set Size (RAM thực sự đang dùng, KB)
# VSZ   = Virtual memory size (KB)
# COMMAND = Tên lệnh

# Sắp xếp theo RSS (RAM thực tế, KB)
ps aux --sort=-rss | head -20

# Format gọn, chỉ lấy thông tin cần thiết
ps aux --sort=-%mem | awk 'NR<=20{printf "%-10s %5s %5s %8s KB  %s\n", $1,$3,$4,$6,$11}'

# Xem RAM của một process cụ thể (theo tên)
ps aux | grep nginx | grep -v grep

# Xem RAM theo PID
cat /proc/<PID>/status | grep -E "VmRSS|VmSize|VmPeak"
```

### 1.3 top / htop — Xem real-time

```bash
# top: built-in, real-time
top

# Phím tắt trong top:
# M        = Sắp xếp theo Memory
# P        = Sắp xếp theo CPU
# k        = Kill process (nhập PID)
# r        = Renice (thay đổi priority)
# 1        = Xem từng CPU core
# q        = Thoát
# u <user> = Lọc theo user
# /        = Tìm kiếm
# s        = Đổi refresh interval

# top chỉ xem memory, không interactive
top -b -n 1 | head -30
# -b = batch mode (không interactive)
# -n 1 = chỉ chạy 1 lần

# htop: đẹp hơn, phải cài
sudo apt install htop -y
htop

# Phím tắt htop:
# F2       = Setup (cấu hình display)
# F3 / /   = Search
# F4       = Filter
# F5       = Tree view (xem theo parent-child)
# F6       = Sort by (chọn cột sort)
# F9       = Kill process
# F10 / q  = Quit
# Space    = Tag process (đánh dấu nhiều)
# u        = Filter by user
```

### 1.4 smem — Xem RAM chính xác hơn

```bash
sudo apt install smem -y

# Xem theo process, sort theo RSS
smem -s rss -r | head -20

# Xem theo user
smem -u

# Xem theo process với tổng
smem -t -k -s rss -r
# -t = show totals
# -k = show in KB
# -s rss = sort by rss
# -r = reverse (lớn trước)
```

---

## 2. CPU

```bash
# Xem CPU info
lscpu
nproc              # Số CPU cores
cat /proc/cpuinfo | grep "model name" | head -1

# top process theo CPU
ps aux --sort=-%cpu | head -20

# mpstat: CPU usage theo từng core
sudo apt install sysstat -y
mpstat -P ALL 1    # Mỗi giây, tất cả cores
# -P ALL = tất cả processors
# 1      = interval 1 giây

# vmstat: tổng quan hệ thống
vmstat 1 5
# 1 = interval (giây)
# 5 = số lần lấy mẫu
# Output: procs, memory, swap, io, system, cpu
```

---

## 3. Disk Space

### 3.1 df — Disk Free (xem dung lượng ổ đĩa)

```bash
# Xem tất cả filesystems
df -h
# -h  = Human readable
# -H  = Human readable (dùng 1000 thay 1024)
# -T  = Hiển thị loại filesystem
# -i  = Hiển thị inode thay vì bytes
# --total = Cộng tổng ở cuối

# Chỉ xem filesystem quan trọng
df -h | grep -E "^/dev|Filesystem"

# Xem một thư mục cụ thể
df -h /var/log

# Sắp xếp theo % dùng (giảm dần)
df -h | sort -k5 -rh
# -k5 = sort theo cột 5 (Use%)
# -r  = reverse
# -h  = human-readable sort
```

### 3.2 du — Disk Usage (xem dung lượng thư mục/file)

```bash
# Xem dung lượng thư mục hiện tại
du -sh .
# -s = summary (chỉ tổng, không liệt kê con)
# -h = human readable

# Xem tất cả thư mục con (1 cấp)
du -sh */ | sort -rh
# sort -rh = sắp xếp human-readable, giảm dần (lớn trước)

# Top 10 thư mục/file chiếm nhiều nhất trong /var
du -ah /var | sort -rh | head -20
# -a = all (bao gồm cả files, không chỉ thư mục)
# -h = human readable

# Top thư mục con ngay bên trong (chỉ depth 1)
du -h --max-depth=1 /var | sort -rh

# Xem thư mục lớn nhất trong hệ thống (cẩn thận, chậm)
du -ah / 2>/dev/null | sort -rh | head -30
# 2>/dev/null = bỏ qua permission denied errors

# Loại trừ một số thư mục
du -ah /home --exclude=/home/user/.cache | sort -rh | head -20

# Xem size của từng file trong thư mục
ls -lhS /var/log | head -20
# -l = long format
# -h = human readable
# -S = sort by size (lớn trước)
```

### 3.3 ncdu — Interactive disk usage (khuyên dùng)

```bash
sudo apt install ncdu -y

# Scan thư mục hiện tại
ncdu

# Scan thư mục cụ thể
ncdu /var

# Scan root (cẩn thận, lâu)
ncdu /

# Phím tắt trong ncdu:
# ↑↓ hoặc j/k  = Di chuyển
# Enter / →     = Vào thư mục
# ←             = Thoát thư mục
# d             = Xóa file/thư mục (có xác nhận)
# i             = Xem thông tin item
# o             = Mở bằng file manager
# r             = Refresh
# s             = Chuyển sort order
# q             = Quit
```

---

## 4. Network

```bash
# Xem interface và IP
ip addr show
ip addr show eth0   # Interface cụ thể
hostname -I         # Chỉ lấy IP

# Xem routing table
ip route show

# Xem connections đang mở
ss -tuln
# -t = TCP
# -u = UDP
# -l = listening
# -n = numeric (không resolve hostname)

# Xem process đang dùng port nào
ss -tulnp
# -p = show process

# Xem connection đến port cụ thể
ss -tuln | grep :80
ss -tuln | grep :443

# Kiểm tra port có đang mở không
nc -zv localhost 3000
# -z = zero-I/O mode (chỉ check)
# -v = verbose

# netstat (cũ hơn, cần cài)
sudo apt install net-tools -y
netstat -tulnp

# Xem bandwidth real-time
sudo apt install nload -y
nload eth0

# Theo dõi traffic
sudo apt install iftop -y
sudo iftop -i eth0

# Ping với giới hạn
ping -c 4 google.com
# -c 4 = chỉ 4 packets

# Traceroute
sudo apt install traceroute -y
traceroute google.com
```

---

## 5. Process Management

```bash
# Xem tất cả processes
ps aux
ps -ef

# Tìm process theo tên
ps aux | grep nginx
pgrep nginx          # Chỉ trả về PID
pgrep -la nginx      # PID + tên đầy đủ

# Kill process
kill <PID>           # SIGTERM (graceful)
kill -9 <PID>        # SIGKILL (force)
kill -15 <PID>       # SIGTERM (explicit)
pkill nginx          # Kill theo tên
pkill -9 nginx       # Force kill theo tên
killall nginx        # Kill tất cả instances

# Xem PID của process
pidof nginx
pgrep nginx

# Priority (nice value: -20 = highest, 19 = lowest)
# Mặc định: 0
nice -n 10 ./my-script.sh      # Chạy với priority thấp hơn
renice -n 5 -p <PID>           # Thay đổi priority của process đang chạy
renice -n 5 -u www-data        # Thay đổi priority cho user

# Chạy process ở background
./script.sh &              # Background, gắn với terminal
nohup ./script.sh &        # Background, không bị kill khi đóng terminal
disown %1                  # Tách job khỏi terminal hiện tại

# Xem background jobs
jobs

# Bring background về foreground
fg %1
fg %2

# Gửi process ra background
Ctrl + Z        # Pause process
bg %1           # Resume ở background

# screen / tmux: Terminal multiplexer
sudo apt install screen tmux -y

# screen
screen -S mysession        # Tạo session tên "mysession"
screen -ls                 # Liệt kê sessions
screen -r mysession        # Reconnect session
# Trong screen: Ctrl+A, D = Detach

# tmux (xem thêm ở section riêng)
tmux new -s mysession
tmux ls
tmux attach -t mysession
```

---

## 6. System Info

```bash
# Uptime
uptime
# → 10:30:00 up 5 days, 2:15, 2 users, load average: 0.52, 0.48, 0.45
# Load average: 1, 5, 15 phút
# Load = 1.0 trên single core = 100% busy

# Thông tin hệ điều hành
cat /etc/os-release
lsb_release -a
uname -a           # Kernel info
uname -r           # Kernel version

# Thời gian boot
who -b
last reboot | head -5

# Xem log hệ thống
journalctl -xe              # System logs (gần đây)
journalctl -u nginx         # Logs của service cụ thể
journalctl -f               # Follow real-time
journalctl --since "1 hour ago"
journalctl --since "2024-01-01" --until "2024-01-02"

# syslog (cũ hơn)
tail -f /var/log/syslog
tail -f /var/log/auth.log   # Authentication logs

# Xem hardware
lshw -short                 # Hardware summary
lsblk                       # Block devices (disks)
lsusb                       # USB devices
lspci                       # PCI devices

# Xem nhiệt độ
sudo apt install lm-sensors -y
sensors

# Thời gian hệ thống
date
timedatectl                 # Timezone và NTP status
```

---

## 7. File & Directory Operations

```bash
# ── TÌM KIẾM FILE ─────────────────────────────────────

# find: tìm file
find /var/log -name "*.log"              # Theo tên
find /home -type f -name "*.conf"        # Chỉ files
find /home -type d -name "node_modules"  # Chỉ thư mục
find / -size +100M                       # File > 100MB
find / -size +100M -size -1G             # 100MB đến 1GB
find /tmp -mtime +7                      # File chưa sửa > 7 ngày
find /tmp -mtime +7 -delete              # Tìm và xóa
find /var -user www-data                 # Thuộc về user
find /etc -perm 777                      # Permission 777

# find + exec (chạy lệnh trên kết quả)
find /var/log -name "*.log" -exec ls -lh {} \;
find /var/log -name "*.log" -exec rm {} \;
find /var/log -name "*.log" | xargs rm   # Nhanh hơn exec với nhiều files

# locate: nhanh hơn find (dùng database)
sudo apt install mlocate -y
sudo updatedb                            # Cập nhật database
locate nginx.conf
locate -i nginx                          # Case-insensitive

# which / whereis: tìm executable
which nginx
whereis nginx

# ── XEM NỘI DUNG FILE ─────────────────────────────────

cat /etc/nginx/nginx.conf                # Xem toàn bộ
head -20 /var/log/nginx/access.log       # 20 dòng đầu
tail -20 /var/log/nginx/error.log        # 20 dòng cuối
tail -f /var/log/nginx/access.log        # Follow real-time
less /etc/nginx/nginx.conf               # Phân trang (q để thoát)
more /etc/nginx/nginx.conf               # Phân trang cũ

# Xem file có màu syntax
sudo apt install bat -y
bat /etc/nginx/nginx.conf

# ── GREP — TÌM TRONG FILE ─────────────────────────────

grep "ERROR" /var/log/nginx/error.log    # Tìm pattern
grep -i "error" /var/log/syslog          # Case-insensitive
grep -r "database" /etc/                 # Recursive trong thư mục
grep -l "nginx" /etc/                    # Chỉ hiện tên file
grep -n "listen" /etc/nginx/nginx.conf   # Kèm số dòng
grep -v "^#" /etc/nginx/nginx.conf       # Loại trừ comments
grep -c "GET" /var/log/nginx/access.log  # Đếm số dòng match
grep -A 3 "ERROR" error.log              # 3 dòng SAU match
grep -B 3 "ERROR" error.log              # 3 dòng TRƯỚC match
grep -C 3 "ERROR" error.log              # 3 dòng TRƯỚC và SAU

# Regex
grep -E "error|warning|critical" app.log # Extended regex
grep -P "\d{4}-\d{2}-\d{2}" app.log     # Perl regex

# Kết hợp
tail -f /var/log/syslog | grep --line-buffered "nginx"

# ── PERMISSIONS ────────────────────────────────────────

# Xem permissions
ls -la /var/www/html

# chmod: thay đổi permissions
chmod 755 /var/www/html           # rwxr-xr-x
chmod 644 /var/www/html/index.html # rw-r--r--
chmod +x /usr/local/bin/script.sh  # Thêm execute
chmod -R 755 /var/www/html         # Recursive
chmod u+x,g-w,o-r file.sh         # Symbolic notation

# chown: thay đổi owner
chown www-data:www-data /var/www/html
chown -R ubuntu:ubuntu /home/ubuntu/app

# umask: default permissions
umask                              # Xem umask hiện tại
umask 022                          # Set umask

# ── ĐỌC NHANH ─────────────────────────────────────────

# Đếm dòng, từ, bytes
wc -l /var/log/nginx/access.log    # Đếm dòng
wc -w file.txt                     # Đếm từ
wc -c file.txt                     # Đếm bytes

# Sort
sort file.txt                      # Alphabetical
sort -r file.txt                   # Reverse
sort -n numbers.txt                # Numeric sort
sort -k2 -n data.txt               # Sort theo cột 2
sort -t',' -k3 -n data.csv         # CSV, sort theo cột 3

# uniq: loại bỏ duplicate
sort access.log | uniq             # Phải sort trước
sort access.log | uniq -c          # Đếm số lần xuất hiện
sort access.log | uniq -c | sort -rn | head -20   # Top IPs

# cut: lấy cột
cut -d' ' -f1 access.log           # Lấy cột 1 (phân cách bằng space)
cut -d':' -f2 /etc/passwd          # Lấy cột 2 (phân cách bằng :)

# awk: xử lý text mạnh mẽ hơn
awk '{print $1}' access.log                    # In cột 1
awk -F':' '{print $1}' /etc/passwd             # Custom delimiter
awk '$9 == "404"' access.log                   # Lọc theo cột 9
awk '{sum += $10} END {print sum}' access.log  # Tính tổng cột 10
```

---

## 8. User & Permission Management

```bash
# Xem user hiện tại
whoami
id                    # UID, GID, groups

# Xem tất cả users
cat /etc/passwd
cut -d: -f1 /etc/passwd | sort

# Thêm/xóa user
sudo adduser newuser               # Interactive
sudo useradd -m -s /bin/bash user  # Non-interactive
sudo userdel -r user               # Xóa user và home dir

# Thêm user vào group
sudo usermod -aG sudo newuser      # Thêm vào group sudo
sudo usermod -aG docker newuser    # Thêm vào group docker
groups newuser                     # Xem groups của user

# Đổi password
passwd                             # Đổi password của mình
sudo passwd username               # Đổi password user khác

# sudo: chạy với quyền root
sudo command
sudo -u www-data command           # Chạy với user cụ thể
sudo -i                            # Switch sang root shell
sudo su - username                 # Switch sang user khác

# SSH key management
ssh-keygen -t ed25519 -C "email@example.com"    # Tạo key mới
cat ~/.ssh/id_ed25519.pub                        # Xem public key
ssh-copy-id user@remote-server                  # Copy key lên server
cat >> ~/.ssh/authorized_keys                   # Thêm key thủ công

# Cấu hình SSH
sudo nano /etc/ssh/sshd_config
# PermitRootLogin no          ← Tắt login root qua SSH
# PasswordAuthentication no   ← Chỉ dùng key
# Port 2222                   ← Đổi port
sudo systemctl restart sshd
```

---

## 9. Service Management (systemd)

```bash
# Xem trạng thái service
systemctl status nginx
systemctl status docker
systemctl is-active nginx          # Chỉ active/inactive
systemctl is-enabled nginx         # Chỉ enabled/disabled

# Start / Stop / Restart
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx        # Reload config không restart

# Enable/Disable (tự động start khi boot)
sudo systemctl enable nginx
sudo systemctl disable nginx
sudo systemctl enable --now nginx  # Enable + start ngay

# Xem tất cả services
systemctl list-units --type=service
systemctl list-units --type=service --state=running
systemctl list-units --type=service --state=failed

# Xem logs của service
journalctl -u nginx -f             # Follow
journalctl -u nginx --since today
journalctl -u nginx -n 100         # 100 dòng cuối

# Tạo service tùy chỉnh
sudo nano /etc/systemd/system/myapp.service
```

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/myapp
ExecStart=/usr/bin/node dist/main.js
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal
Environment=NODE_ENV=production
Environment=PORT=3000

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload           # Reload sau khi tạo/sửa file
sudo systemctl enable --now myapp
```

---

## 10. Cron Jobs

```bash
# Xem cron jobs của user hiện tại
crontab -l

# Sửa cron jobs
crontab -e

# Cú pháp cron:
# ┌─────────── Phút (0-59)
# │ ┌───────── Giờ (0-23)
# │ │ ┌─────── Ngày trong tháng (1-31)
# │ │ │ ┌───── Tháng (1-12)
# │ │ │ │ ┌─── Ngày trong tuần (0=CN, 1=T2, ..., 6=T7)
# │ │ │ │ │
# * * * * * /path/to/command

# Ví dụ:
0 2 * * *    /opt/backup.sh         # 2AM mỗi ngày
0 * * * *    /opt/cleanup.sh        # Đầu mỗi giờ
*/5 * * * *  /opt/check.sh          # Mỗi 5 phút
0 0 1 * *    /opt/monthly.sh        # Ngày đầu mỗi tháng
0 9 * * 1    /opt/weekly.sh         # 9AM thứ 2 hàng tuần
@reboot      /opt/startup.sh        # Khi reboot

# Xem system cron
cat /etc/crontab
ls /etc/cron.d/
ls /etc/cron.daily/
ls /etc/cron.hourly/

# Logs cron
grep CRON /var/log/syslog
journalctl -u cron -f
```

---

## 11. Firewall (UFW)

```bash
sudo apt install ufw -y

# Bật/tắt UFW
sudo ufw enable
sudo ufw disable
sudo ufw status
sudo ufw status verbose
sudo ufw status numbered    # Xem với số thứ tự

# Cho phép port
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 22/tcp
sudo ufw allow 3000         # TCP + UDP

# Cho phép service
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw allow 'Nginx Full'

# Cho phép từ IP cụ thể
sudo ufw allow from 192.168.1.100
sudo ufw allow from 192.168.1.0/24 to any port 3306

# Từ chối
sudo ufw deny 8080
sudo ufw deny from 10.0.0.1

# Xóa rule
sudo ufw delete allow 80/tcp
sudo ufw delete 3          # Xóa theo số thứ tự (từ status numbered)

# Reset toàn bộ
sudo ufw reset

# Giới hạn rate (chống brute force SSH)
sudo ufw limit ssh
```

---

## 12. Package Management (apt)

```bash
# Cập nhật package list
sudo apt update

# Nâng cấp tất cả packages
sudo apt upgrade -y
sudo apt full-upgrade -y         # Có thể xóa package cũ

# Cài package
sudo apt install nginx -y
sudo apt install nginx curl git vim -y   # Nhiều package

# Xóa package
sudo apt remove nginx
sudo apt purge nginx             # Xóa cả config files
sudo apt autoremove              # Xóa dependencies không dùng

# Tìm kiếm package
apt search nginx
apt show nginx                   # Chi tiết về package

# Xem packages đã cài
dpkg -l | grep nginx
apt list --installed
apt list --installed | grep nginx

# Xem file nào thuộc package
dpkg -L nginx

# Package nào chứa file này
dpkg -S /usr/sbin/nginx

# Dọn dẹp cache
sudo apt clean                   # Xóa downloaded .deb
sudo apt autoclean               # Chỉ xóa .deb cũ
```

---

## 13. Quick Monitoring — One-liners hữu ích

```bash
# Top 10 file lớn nhất trong hệ thống
find / -type f -exec du -h {} + 2>/dev/null | sort -rh | head -10

# Top 10 thư mục ngốn nhiều nhất tại /
du -h --max-depth=1 / 2>/dev/null | sort -rh | head -10

# Xem ai đang login
who
w                               # Chi tiết hơn (uptime, command)
last | head -20                 # Lịch sử login gần đây

# Lệnh đã chạy gần đây
history | tail -30
history | grep docker           # Tìm lệnh đã dùng

# Xem các port đang lắng nghe
ss -tulnp | grep LISTEN

# Theo dõi log lỗi nginx real-time
tail -f /var/log/nginx/error.log | grep -v "favicon"

# Check disk I/O
iostat -x 1 5
# -x = extended stats
# 1 = interval
# 5 = count

# Xem load average
uptime
cat /proc/loadavg

# Dung lượng thư mục /var/log
du -sh /var/log/*  | sort -rh | head -10

# Xóa log cũ hơn 7 ngày trong /tmp
find /tmp -type f -mtime +7 -delete

# Xem process con của PID
pstree -p <PID>

# Realtime network stats
watch -n 1 'ss -s'              # Socket statistics
watch -n 2 'cat /proc/net/dev'  # Network device stats

# Xem system calls của process
strace -p <PID>                 # Attach vào process đang chạy
strace -e trace=open,read ls   # Chỉ một số syscalls

# lsof: xem file/port đang được mở
lsof -i :80                    # Process dùng port 80
lsof -u ubuntu                 # Files của user
lsof -p <PID>                  # Files của process
lsof +D /var/log               # Files trong thư mục
```

---

*Tài liệu tiếp theo: [09-vim.vi.md](./09-vim.vi.md)*
