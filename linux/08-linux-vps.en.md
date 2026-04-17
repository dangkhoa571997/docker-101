# 🐧 Linux / VPS - Advanced Operations Guide

> Ubuntu / Debian | Updated: 2026-04-17

---

## 1. Memory (RAM)

### 1.1 Overview of RAM Usage

```bash
# View RAM overview (MB)
free -m
# -m  = Megabytes
# -g  = Gigabytes
# -h  = Human-readable (auto-selects unit)
# -s 2 = Refresh every 2 seconds (watch mode)

free -h
# Output:
#               total   used   free  shared  buff/cache  available
# Mem:           15Gi   4.2Gi  8.1Gi  512Mi    3.0Gi      10Gi
# Swap:         2.0Gi   100Mi  1.9Gi

# Explanation:
# total      = Total physical RAM
# used       = Currently used (includes buff/cache in some contexts, but usually isolated)
# free       = Truly free/unallocated
# buff/cache = Buffer + cache (used by kernel, can be freed if needed)
# available  = Practically available for new applications (= free + reclaimable buff/cache)

# Detailed memory components
cat /proc/meminfo

# Extract key metrics
grep -E "^(MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree)" /proc/meminfo
```

### 1.2 Top Processes by Memory

```bash
# ps: View top memory-consuming processes
ps aux --sort=-%mem | head -20
# aux   = a (all users) u (user format) x (no tty)
# --sort=-%mem = Sort descending by %MEM
# head -20     = First 20 lines

# Key columns:
# %CPU  = CPU usage percentage
# %MEM  = RAM usage percentage
# RSS   = Resident Set Size (Actual physical RAM used, KB)
# VSZ   = Virtual memory size (KB)
# COMMAND = Command name

# Sort by RSS (Actual RAM, KB)
ps aux --sort=-rss | head -20

# Formatted output, essential info only
ps aux --sort=-%mem | awk 'NR<=20{printf "%-10s %5s %5s %8s KB  %s\n", $1,$3,$4,$6,$11}'

# View RAM of a specific process (by name)
ps aux | grep nginx | grep -v grep

# View RAM by PID
cat /proc/<PID>/status | grep -E "VmRSS|VmSize|VmPeak"
```

### 1.3 top / htop — Real-time Monitoring

```bash
# top: built-in, real-time
top

# Shortcuts in top:
# M        = Sort by Memory
# P        = Sort by CPU
# k        = Kill process (prompts for PID)
# r        = Renice (change priority)
# 1        = Toggle separate CPU cores view
# q        = Quit
# u <user> = Filter by user
# /        = Search
# s        = Change refresh interval

# Batch mode (non-interactive, good for logging)
top -b -n 1 | head -30
# -b = batch mode
# -n 1 = run only 1 iteration

# htop: better UI, requires installation
sudo apt install htop -y
htop

# Shortcuts in htop:
# F2       = Setup (display configuration)
# F3 / /   = Search
# F4       = Filter
# F5       = Tree view (parent-child relationships)
# F6       = Sort by (select column)
# F9       = Kill process
# F10 / q  = Quit
# Space    = Tag process (select multiple)
# u        = Filter by user
```

### 1.4 smem — Accurate RAM Reporting

```bash
sudo apt install smem -y

# By process, sorted by RSS
smem -s rss -r | head -20

# By user
smem -u

# By process with totals
smem -t -k -s rss -r
# -t = show totals
# -k = show in KB
# -s rss = sort by rss
# -r = reverse (largest first)
```

---

## 2. CPU

```bash
# View CPU info
lscpu
nproc              # Number of CPU cores
cat /proc/cpuinfo | grep "model name" | head -1

# Top processes by CPU
ps aux --sort=-%cpu | head -20

# mpstat: CPU usage per core
sudo apt install sysstat -y
mpstat -P ALL 1    # Every second, all cores
# -P ALL = all processors
# 1      = 1 second interval

# vmstat: system overview
vmstat 1 5
# 1 = interval (seconds)
# 5 = number of samples
# Output: procs, memory, swap, io, system, cpu
```

---

## 3. Disk Space

### 3.1 df — Disk Free (Filesystem capacity)

```bash
# View all filesystems
df -h
# -h  = Human readable (powers of 1024)
# -H  = Human readable (powers of 1000)
# -T  = Print filesystem type
# -i  = Show inode usage instead of bytes
# --total = Produce a grand total

# View only important filesystems
df -h | grep -E "^/dev|Filesystem"

# View a specific directory's mount point
df -h /var/log

# Sort by usage percentage (descending)
df -h | sort -k5 -rh
# -k5 = sort by 5th column (Use%)
# -r  = reverse
# -h  = human-readable sort
```

### 3.2 du — Disk Usage (Directory/file sizes)

```bash
# View current directory size
du -sh .
# -s = summary (total only, omit subdirectories)
# -h = human readable

# View all immediate subdirectories
du -sh */ | sort -rh
# sort -rh = human-readable sort, descending (largest first)

# Top 10 largest directories/files in /var
du -ah /var | sort -rh | head -20
# -a = all (include files, not just directories)
# -h = human readable

# Top subdirectories directly inside (depth 1)
du -h --max-depth=1 /var | sort -rh

# Find largest directories system-wide (careful, slow)
du -ah / 2>/dev/null | sort -rh | head -30
# 2>/dev/null = hide permission denied errors

# Exclude specific directories
du -ah /home --exclude=/home/user/.cache | sort -rh | head -20

# View sizes of individual files in a directory
ls -lhS /var/log | head -20
# -l = long format
# -h = human readable
# -S = sort by size (largest first)
```

### 3.3 ncdu — Interactive disk usage (Recommended)

```bash
sudo apt install ncdu -y

# Scan current directory
ncdu

# Scan specific directory
ncdu /var

# Scan root (careful, slow)
ncdu /

# Shortcuts in ncdu:
# ↑↓ or j/k    = Move
# Enter / →     = Enter directory
# ←             = Go up one directory
# d             = Delete file/dir (prompts for confirmation)
# i             = View item info
# o             = Open with file manager
# r             = Refresh
# s             = Toggle sort order
# q             = Quit
```

---

## 4. Network

```bash
# View interfaces and IPs
ip addr show
ip addr show eth0   # Specific interface
hostname -I         # Get IPs only

# View routing table
ip route show

# View open connections/listening ports
ss -tuln
# -t = TCP
# -u = UDP
# -l = listening
# -n = numeric (don't resolve hostnames)

# View which process is using a port
ss -tulnp
# -p = show process

# Check connections to a specific port
ss -tuln | grep :80
ss -tuln | grep :443

# Check if a port is open locally
nc -zv localhost 3000
# -z = zero-I/O mode (scan only)
# -v = verbose

# netstat (legacy, requires net-tools)
sudo apt install net-tools -y
netstat -tulnp

# Real-time bandwidth monitoring
sudo apt install nload -y
nload eth0

# Traffic monitoring per connection
sudo apt install iftop -y
sudo iftop -i eth0

# Ping with limit
ping -c 4 google.com
# -c 4 = count of 4 packets

# Traceroute
sudo apt install traceroute -y
traceroute google.com
```

---

## 5. Process Management

```bash
# View all processes
ps aux
ps -ef

# Find process by name
ps aux | grep nginx
pgrep nginx          # Returns PID only
pgrep -la nginx      # PID + full command

# Kill process
kill <PID>           # SIGTERM (graceful)
kill -9 <PID>        # SIGKILL (force terminate)
kill -15 <PID>       # SIGTERM (explicit)
pkill nginx          # Kill by name
pkill -9 nginx       # Force kill by name
killall nginx        # Kill all instances by exact name

# Get PID of process
pidof nginx
pgrep nginx

# Priority (nice value: -20 = highest, 19 = lowest)
# Default: 0
nice -n 10 ./my-script.sh      # Start with lower priority
renice -n 5 -p <PID>           # Change priority of running process
renice -n 5 -u www-data        # Change priority for all user's processes

# Run process in background
./script.sh &              # Background, attached to terminal
nohup ./script.sh &        # Background, survives terminal closure
disown %1                  # Detach job from current terminal

# View background jobs
jobs

# Bring background to foreground
fg %1
fg %2

# Send process to background
Ctrl + Z        # Pause process
bg %1           # Resume in background

# screen / tmux: Terminal multiplexers (keeps sessions alive)
sudo apt install screen tmux -y

# screen
screen -S mysession        # Create session named "mysession"
screen -ls                 # List sessions
screen -r mysession        # Reconnect to session
# Inside screen: Ctrl+A, D = Detach

# tmux (more advanced)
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
# Load average: 1, 5, 15 minute averages
# Load = 1.0 on a single core = 100% busy

# OS Information
cat /etc/os-release
lsb_release -a
uname -a           # Kernel info
uname -r           # Kernel version

# Boot time
who -b
last reboot | head -5

# System logs
journalctl -xe              # System logs (recent, with explanations)
journalctl -u nginx         # Logs for specific service
journalctl -f               # Follow real-time
journalctl --since "1 hour ago"
journalctl --since "2024-01-01" --until "2024-01-02"

# syslog (legacy locations)
tail -f /var/log/syslog
tail -f /var/log/auth.log   # Authentication logs (SSH, sudo)

# Hardware info
lshw -short                 # Hardware summary
lsblk                       # Block devices (disks, partitions)
lsusb                       # USB devices
lspci                       # PCI devices

# Temperature
sudo apt install lm-sensors -y
sensors

# System time
date
timedatectl                 # Timezone and NTP status
```

---

## 7. File & Directory Operations

```bash
# ── FIND FILES ────────────────────────────────────────

# find: robust searching
find /var/log -name "*.log"              # By name
find /home -type f -name "*.conf"        # Files only
find /home -type d -name "node_modules"  # Directories only
find / -size +100M                       # Files > 100MB
find / -size +100M -size -1G             # Between 100MB and 1GB
find /tmp -mtime +7                      # Unmodified > 7 days
find /tmp -mtime +7 -delete              # Find and delete
find /var -user www-data                 # Owned by user
find /etc -perm 777                      # Exact permissions

# find + exec (run command on results)
find /var/log -name "*.log" -exec ls -lh {} \;
find /var/log -name "*.log" -exec rm {} \;
find /var/log -name "*.log" | xargs rm   # Faster for many files

# locate: faster than find (uses database)
sudo apt install mlocate -y
sudo updatedb                            # Update database
locate nginx.conf
locate -i nginx                          # Case-insensitive

# which / whereis: find executables
which nginx
whereis nginx

# ── VIEW FILE CONTENT ─────────────────────────────────

cat /etc/nginx/nginx.conf                # View all
head -20 /var/log/nginx/access.log       # First 20 lines
tail -20 /var/log/nginx/error.log        # Last 20 lines
tail -f /var/log/nginx/access.log        # Follow real-time
less /etc/nginx/nginx.conf               # Pager (press 'q' to quit)
more /etc/nginx/nginx.conf               # Older pager

# View with syntax highlighting
sudo apt install bat -y
bat /etc/nginx/nginx.conf

# ── GREP — SEARCH IN FILES ────────────────────────────

grep "ERROR" /var/log/nginx/error.log    # Find pattern
grep -i "error" /var/log/syslog          # Case-insensitive
grep -r "database" /etc/                 # Recursive in dir
grep -l "nginx" /etc/                    # Only print filenames
grep -n "listen" /etc/nginx/nginx.conf   # Print line numbers
grep -v "^#" /etc/nginx/nginx.conf       # Exclude comments (invert match)
grep -c "GET" /var/log/nginx/access.log  # Count matching lines
grep -A 3 "ERROR" error.log              # 3 lines AFTER match
grep -B 3 "ERROR" error.log              # 3 lines BEFORE match
grep -C 3 "ERROR" error.log              # 3 lines BEFORE and AFTER

# Regex
grep -E "error|warning|critical" app.log # Extended regex
grep -P "\d{4}-\d{2}-\d{2}" app.log     # Perl regex

# Combine
tail -f /var/log/syslog | grep --line-buffered "nginx"

# ── PERMISSIONS ───────────────────────────────────────

# View permissions
ls -la /var/www/html

# chmod: change permissions
chmod 755 /var/www/html           # rwxr-xr-x
chmod 644 /var/www/html/index.html # rw-r--r--
chmod +x /usr/local/bin/script.sh  # Add execute
chmod -R 755 /var/www/html         # Recursive
chmod u+x,g-w,o-r file.sh         # Symbolic notation

# chown: change owner
chown www-data:www-data /var/www/html
chown -R ubuntu:ubuntu /home/ubuntu/app

# umask: default permissions for new files
umask                              # View current
umask 022                          # Set umask

# ── TEXT PROCESSING ───────────────────────────────────

# Count lines, words, bytes
wc -l /var/log/nginx/access.log    # Count lines
wc -w file.txt                     # Count words
wc -c file.txt                     # Count bytes

# Sort
sort file.txt                      # Alphabetical
sort -r file.txt                   # Reverse
sort -n numbers.txt                # Numeric sort
sort -k2 -n data.txt               # Sort by column 2
sort -t',' -k3 -n data.csv         # CSV, sort by column 3

# uniq: remove duplicates
sort access.log | uniq             # Must sort first
sort access.log | uniq -c          # Count occurrences
sort access.log | uniq -c | sort -rn | head -20   # Top IPs

# cut: extract columns
cut -d' ' -f1 access.log           # Extract col 1 (space delimiter)
cut -d':' -f2 /etc/passwd          # Extract col 2 (colon delimiter)

# awk: powerful text processing
awk '{print $1}' access.log                    # Print col 1
awk -F':' '{print $1}' /etc/passwd             # Custom delimiter
awk '$9 == "404"' access.log                   # Filter by col 9
awk '{sum += $10} END {print sum}' access.log  # Sum col 10
```

---

## 8. User & Permission Management

```bash
# Current user info
whoami
id                    # UID, GID, groups

# List all users
cat /etc/passwd
cut -d: -f1 /etc/passwd | sort

# Add/Remove user
sudo adduser newuser               # Interactive
sudo useradd -m -s /bin/bash user  # Non-interactive
sudo userdel -r user               # Remove user and home dir

# Group management
sudo usermod -aG sudo newuser      # Add to sudo group
sudo usermod -aG docker newuser    # Add to docker group
groups newuser                     # View user's groups

# Password management
passwd                             # Change own password
sudo passwd username               # Change other user's password

# sudo: run as root
sudo command
sudo -u www-data command           # Run as specific user
sudo -i                            # Switch to root shell
sudo su - username                 # Switch to other user

# SSH key management
ssh-keygen -t ed25519 -C "email@example.com"    # Generate new key
cat ~/.ssh/id_ed25519.pub                        # View public key
ssh-copy-id user@remote-server                  # Copy key to server
cat >> ~/.ssh/authorized_keys                   # Add key manually

# SSH Configuration
sudo nano /etc/ssh/sshd_config
# PermitRootLogin no          ← Disable root login
# PasswordAuthentication no   ← Require keys
# Port 2222                   ← Change port
sudo systemctl restart sshd
```

---

## 9. Service Management (systemd)

```bash
# Service status
systemctl status nginx
systemctl status docker
systemctl is-active nginx          # Returns active/inactive
systemctl is-enabled nginx         # Returns enabled/disabled

# Start / Stop / Restart
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx        # Reload config without restart

# Enable/Disable (start on boot)
sudo systemctl enable nginx
sudo systemctl disable nginx
sudo systemctl enable --now nginx  # Enable + start immediately

# List services
systemctl list-units --type=service
systemctl list-units --type=service --state=running
systemctl list-units --type=service --state=failed

# Service logs
journalctl -u nginx -f             # Follow
journalctl -u nginx --since today
journalctl -u nginx -n 100         # Last 100 lines

# Create custom service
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
sudo systemctl daemon-reload           # Reload after editing files
sudo systemctl enable --now myapp
```

---

## 10. Cron Jobs

```bash
# View current user's cron jobs
crontab -l

# Edit cron jobs
crontab -e

# Cron syntax:
# ┌─────────── Minute (0-59)
# │ ┌───────── Hour (0-23)
# │ │ ┌─────── Day of month (1-31)
# │ │ │ ┌───── Month (1-12)
# │ │ │ │ ┌─── Day of week (0=Sun, 1=Mon, ..., 6=Sat)
# │ │ │ │ │
# * * * * * /path/to/command

# Examples:
0 2 * * *    /opt/backup.sh         # 2AM daily
0 * * * *    /opt/cleanup.sh        # Start of every hour
*/5 * * * *  /opt/check.sh          # Every 5 minutes
0 0 1 * *    /opt/monthly.sh        # First day of month
0 9 * * 1    /opt/weekly.sh         # 9AM every Monday
@reboot      /opt/startup.sh        # Run once at boot

# View system cron jobs
cat /etc/crontab
ls /etc/cron.d/
ls /etc/cron.daily/
ls /etc/cron.hourly/

# Cron logs
grep CRON /var/log/syslog
journalctl -u cron -f
```

---

## 11. Firewall (UFW)

```bash
sudo apt install ufw -y

# Enable/Disable UFW
sudo ufw enable
sudo ufw disable
sudo ufw status
sudo ufw status verbose
sudo ufw status numbered    # View with rule numbers

# Allow ports
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 22/tcp
sudo ufw allow 3000         # Both TCP + UDP

# Allow services by name
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw allow 'Nginx Full'

# Allow from specific IP
sudo ufw allow from 192.168.1.100
sudo ufw allow from 192.168.1.0/24 to any port 3306

# Deny
sudo ufw deny 8080
sudo ufw deny from 10.0.0.1

# Delete rule
sudo ufw delete allow 80/tcp
sudo ufw delete 3          # Delete by rule number (from status numbered)

# Reset firewall to default
sudo ufw reset

# Rate limiting (brute force protection, e.g., SSH)
sudo ufw limit ssh
```

---

## 12. Package Management (apt)

```bash
# Update package list
sudo apt update

# Upgrade all packages
sudo apt upgrade -y
sudo apt full-upgrade -y         # Can remove obsolete packages

# Install packages
sudo apt install nginx -y
sudo apt install nginx curl git vim -y   # Multiple packages

# Remove packages
sudo apt remove nginx
sudo apt purge nginx             # Remove config files too
sudo apt autoremove              # Remove unused dependencies

# Search packages
apt search nginx
apt show nginx                   # Package details

# View installed packages
dpkg -l | grep nginx
apt list --installed
apt list --installed | grep nginx

# List files in a package
dpkg -L nginx

# Find which package owns a file
dpkg -S /usr/sbin/nginx

# Cleanup
sudo apt clean                   # Remove downloaded .deb files
sudo apt autoclean               # Remove only obsolete .deb files
```

---

## 13. Quick Monitoring — Useful One-liners

```bash
# Top 10 largest files on the system
find / -type f -exec du -h {} + 2>/dev/null | sort -rh | head -10

# Top 10 largest directories in root
du -h --max-depth=1 / 2>/dev/null | sort -rh | head -10

# View logged-in users
who
w                               # More details (uptime, command)
last | head -20                 # Recent login history

# Recent command history
history | tail -30
history | grep docker           # Search history

# View listening ports
ss -tulnp | grep LISTEN

# Follow nginx error log, ignoring favicons
tail -f /var/log/nginx/error.log | grep -v "favicon"

# Check disk I/O
iostat -x 1 5
# -x = extended stats
# 1 = interval
# 5 = count

# View load average
uptime
cat /proc/loadavg

# Size of log directories
du -sh /var/log/*  | sort -rh | head -10

# Delete files older than 7 days in /tmp
find /tmp -type f -mtime +7 -delete

# View child processes of a PID
pstree -p <PID>

# Realtime network stats
watch -n 1 'ss -s'              # Socket statistics
watch -n 2 'cat /proc/net/dev'  # Network device stats

# Trace system calls of a process
strace -p <PID>                 # Attach to running process
strace -e trace=open,read ls   # Trace specific syscalls

# lsof: list open files/ports
lsof -i :80                    # Process using port 80
lsof -u ubuntu                 # Files opened by user
lsof -p <PID>                  # Files opened by process
lsof +D /var/log               # Files opened within directory
```

---

*Next: [09-vim.en.md](./09-vim.en.md)*
