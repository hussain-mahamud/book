# 📘 Volume 12 — Linux

> Command questions and file-permission (chmod numbers) are guaranteed. Memorize the common commands, permission math, and key concepts.

## Table of Contents
1. [Linux Basics](#1-linux-basics)
2. [File System Hierarchy](#2-file-system-hierarchy)
3. [Essential Commands](#3-essential-commands)
4. [File Permissions](#4-file-permissions)
5. [Processes](#5-processes)
6. [Users & Groups](#6-users--groups)
7. [Package Managers](#7-package-managers)
8. [systemctl, journalctl, cron, SSH](#8-systemctl-journalctl-cron-ssh)
9. [Networking Commands](#9-networking-commands)
10. [Bash Scripting](#10-bash-scripting)
11. [Chapter Question Bank](#-chapter-question-bank)
12. [Cheat Sheet](#-cheat-sheet)
13. [Revision Notes](#-revision-notes)

---

## 1. Linux Basics

**Linux** — an open-source, Unix-like OS kernel created by **Linus Torvalds (1991)**. A **distribution (distro)** = kernel + tools + package manager (Ubuntu, Debian, RHEL, CentOS, Fedora, Arch).
- **Multi-user, multitasking, secure, stable, free.** Powers most servers, Android, embedded, supercomputers.
- **Shell** — command interpreter (Bash is default). **Terminal** — where you type commands.
- **Everything is a file** (devices, directories too).

---

## 2. File System Hierarchy

```
/            root (top of tree)
/bin         essential user binaries (ls, cp)
/sbin        system binaries (admin)
/etc         configuration files
/home        user home directories
/root        root user's home
/var         variable data (logs, mail)
/tmp         temporary files
/usr         user programs & libraries
/dev         device files
/proc        process/kernel info (virtual)
/lib         shared libraries
/mnt, /media mount points
/opt         optional/3rd-party software
/boot        bootloader & kernel
```
- **Absolute path** (from `/`) vs **relative path** (from current dir). `.` = current, `..` = parent, `~` = home.

---

## 3. Essential Commands

| Command | Purpose |
|---------|---------|
| `pwd` | Print working directory |
| `ls -l -a -h` | List files (long, all, human sizes) |
| `cd` | Change directory |
| `mkdir` / `rmdir` | Make / remove directory |
| `touch` | Create empty file / update timestamp |
| `cp` / `mv` / `rm` | Copy / move-rename / remove (`rm -r` recursive) |
| `cat` / `less` / `more` | View file |
| `head` / `tail` | First / last lines (`tail -f` follow) |
| `grep` | Search text (pattern) |
| `find` | Search files |
| `wc` | Word/line/char count |
| `sort` / `uniq` | Sort / remove duplicates |
| `cut` / `awk` / `sed` | Text processing |
| `chmod` / `chown` | Change permissions / ownership |
| `tar` / `gzip` / `zip` | Archive / compress |
| `df -h` / `du -sh` | Disk free / usage |
| `man` | Manual page |
| `echo` | Print text |
| `history` | Command history |
| `ln -s` | Symbolic link |

- **Pipes `|`** — send output of one command to another: `cat file | grep error | wc -l`.
- **Redirection:** `>` (overwrite), `>>` (append), `<` (input), `2>` (stderr).
- **Wildcards:** `*` (any), `?` (one char), `[abc]`.

---

## 4. File Permissions

Every file has permissions for **owner (u), group (g), others (o)**: **read (r=4), write (w=2), execute (x=1)**.
```
-rwxr-xr--
│└┬┘└┬┘└┬┘
│ u  g  o
type(- file, d dir, l link)
```
**Octal (numeric) mode:** sum r+w+x per class.
| Symbol | Octal | Meaning |
|--------|-------|---------|
| rwx | 7 | read+write+execute |
| rw- | 6 | read+write |
| r-x | 5 | read+execute |
| r-- | 4 | read only |

**Examples:**
- `chmod 755 file` → `rwxr-xr-x` (owner all, group/others read+execute).
- `chmod 644 file` → `rw-r--r--` (owner read/write, others read).
- `chmod 777 file` → all permissions to everyone (insecure).

**Change ownership:** `chown user:group file`.
**Symbolic:** `chmod u+x file` (add execute for owner), `chmod go-w file`.

> **Exam gold:** r=4, w=2, x=1. **755 = rwxr-xr-x**, **644 = rw-r--r--**. Compute permission numbers on paper.

---

## 5. Processes

| Command | Purpose |
|---------|---------|
| `ps aux` | List all processes |
| `top` / `htop` | Live process monitor |
| `kill PID` | Terminate process (`kill -9` force) |
| `killall name` | Kill by name |
| `jobs` / `fg` / `bg` | Job control |
| `&` | Run in background |
| `nohup` | Run immune to hangup |
| `nice` / `renice` | Set process priority |

- **Foreground vs background:** `command &` runs in background; `Ctrl+Z` suspends, `bg` resumes in background, `fg` foreground.
- **Signals:** SIGTERM (15, graceful), SIGKILL (9, force), SIGHUP (1), SIGINT (2, Ctrl+C).
- **Zombie/orphan processes.**

---

## 6. Users & Groups

| Command | Purpose |
|---------|---------|
| `whoami` / `id` | Current user / IDs |
| `useradd` / `userdel` | Add / delete user |
| `passwd` | Change password |
| `su` / `sudo` | Switch user / run as root |
| `groupadd` / `usermod -aG` | Group management |
| `who` / `w` | Logged-in users |

- **root** = superuser (UID 0). `/etc/passwd` (users), `/etc/shadow` (hashed passwords), `/etc/group`.
- **sudo** — run a single command with elevated privileges.

---

## 7. Package Managers

| Distro family | Manager | Commands |
|---------------|---------|----------|
| Debian/Ubuntu | **apt** / dpkg | `apt update`, `apt install pkg`, `apt remove pkg` |
| RHEL/CentOS/Fedora | **yum** / **dnf** / rpm | `dnf install pkg` |
| Arch | **pacman** | `pacman -S pkg` |
| Universal | snap, flatpak | — |

- `apt update` (refresh lists) vs `apt upgrade` (install updates).

---

## 8. systemctl, journalctl, cron, SSH

- **systemd / systemctl** — manages services (daemons):
  ```bash
  systemctl start|stop|restart|status|enable|disable <service>
  ```
  `enable` = auto-start on boot.
- **journalctl** — view systemd logs: `journalctl -u nginx`, `journalctl -f` (follow).
- **cron** — schedule recurring tasks via **crontab** (`crontab -e`):
  ```
  * * * * * command
  │ │ │ │ │
  │ │ │ │ └─ day of week (0-6)
  │ │ │ └─── month (1-12)
  │ │ └───── day of month (1-31)
  │ └─────── hour (0-23)
  └───────── minute (0-59)
  ```
  Example: `0 2 * * * /backup.sh` → runs 2:00 AM daily.
- **SSH (Secure Shell)** — encrypted remote login: `ssh user@host`. Key-based auth (`ssh-keygen`, `~/.ssh/authorized_keys`). **scp** / **rsync** for file transfer.

---

## 9. Networking Commands

| Command | Purpose |
|---------|---------|
| `ip addr` / `ifconfig` | Show IP config |
| `ping host` | Test reachability |
| `netstat` / `ss` | Ports & connections |
| `curl` / `wget` | HTTP requests / download |
| `nslookup` / `dig` | DNS lookup |
| `traceroute` | Trace route |
| `iptables` / `ufw` | Firewall |

---

## 10. Bash Scripting

```bash
#!/bin/bash                 # shebang
name="World"                # variable (no spaces around =)
echo "Hello $name"

# conditionals
if [ "$x" -gt 10 ]; then
    echo "big"
elif [ "$x" -eq 10 ]; then
    echo "ten"
else
    echo "small"
fi

# loops
for i in 1 2 3; do echo $i; done
while [ $x -lt 5 ]; do x=$((x+1)); done

# function
greet() { echo "Hi $1"; }
greet "Karim"
```
- **Variables:** `$var`, `${var}`, command substitution `$(cmd)`.
- **Special vars:** `$0` (script), `$1..$9` (args), `$#` (arg count), `$?` (last exit status), `$@` (all args).
- **Test operators:** `-eq -ne -gt -lt` (numbers), `=`, `!=` (strings), `-f` (file), `-d` (dir), `-z` (empty).
- **Exit status:** 0 = success, non-zero = failure.
- Make executable: `chmod +x script.sh` then `./script.sh`.

---

# 📝 Chapter Question Bank

## ✅ 40 Multiple Choice Questions
1. Linux was created by? → **Linus Torvalds.**
2. Default Linux shell? → **Bash.**
3. Print working directory? → **pwd.**
4. List files (long format)? → **ls -l.**
5. Root of the filesystem? → **/.**
6. User home directories under? → **/home.**
7. Config files under? → **/etc.**
8. Logs under? → **/var.**
9. Search text in files? → **grep.**
10. Copy a file? → **cp.**
11. Move/rename? → **mv.**
12. Remove recursively? → **rm -r.**
13. r=?, w=?, x=? → **4, 2, 1.**
14. `chmod 755` = ? → **rwxr-xr-x.**
15. `chmod 644` = ? → **rw-r--r--.**
16. Change ownership? → **chown.**
17. Superuser UID? → **0.**
18. Run command as root? → **sudo.**
19. Hashed passwords file? → **/etc/shadow.**
20. List all processes? → **ps aux.**
21. Live process monitor? → **top/htop.**
22. Force kill signal? → **9 (SIGKILL).**
23. Graceful kill signal? → **15 (SIGTERM).**
24. Run in background? → **& .**
25. Ubuntu package manager? → **apt.**
26. RHEL package manager? → **yum/dnf.**
27. Refresh package lists? → **apt update.**
28. Manage services? → **systemctl.**
29. Auto-start on boot? → **systemctl enable.**
30. View systemd logs? → **journalctl.**
31. Schedule recurring tasks? → **cron/crontab.**
32. cron `0 2 * * *` runs? → **2:00 AM daily.**
33. Secure remote login? → **ssh.**
34. Generate SSH keys? → **ssh-keygen.**
35. Copy files over SSH? → **scp/rsync.**
36. Test network reachability? → **ping.**
37. Show ports/connections? → **netstat/ss.**
38. Bash shebang line? → **#!/bin/bash.**
39. Last command exit status? → **$?.**
40. `$1` in a script is? → **First argument.**

## ✍️ 12 Short Questions
1. What is Linux? Distro vs kernel.
2. Explain the Linux filesystem hierarchy.
3. Absolute vs relative path; `.`, `..`, `~`.
4. Explain file permissions and octal notation.
5. Compute `chmod` for rwxr-xr-- and rw-rw-r--.
6. Pipes vs redirection.
7. Foreground vs background processes; kill signals.
8. sudo vs su; root user.
9. Package managers by distro.
10. systemctl and journalctl usage.
11. Explain cron and a crontab entry.
12. Basic bash script structure (variables, loops, conditionals).

## 🧾 6 Long Questions
1. Explain the Linux filesystem hierarchy and navigation.
2. Explain file permissions in full with symbolic and octal examples.
3. Explain process management, job control, and signals.
4. Explain user/group management and package managers.
5. Explain systemctl, journalctl, cron, and SSH.
6. Write and explain a bash script (backup/loop/conditional).

## 🎤 12 Viva Questions (answers)
1. **Linux creator?** Linus Torvalds.
2. **Default shell?** Bash.
3. **r/w/x values?** 4/2/1.
4. **755 means?** rwxr-xr-x.
5. **grep does?** Search text.
6. **Pipe `|`?** Output of one command → input of next.
7. **sudo vs su?** Single elevated command vs switch user.
8. **Force kill?** kill -9.
9. **apt update vs upgrade?** Refresh lists vs install updates.
10. **systemctl enable?** Auto-start on boot.
11. **cron?** Scheduled recurring tasks.
12. **ssh?** Encrypted remote login.

## 💻 Practical Exercises
1. Set permissions so owner can rwx, group r-x, others none (750).
2. Find all `.log` files modified in the last day (`find`).
3. Count lines containing "error" in a log (`grep | wc -l`).
4. Write a cron entry to run a backup every Sunday at 3 AM.
5. Write a bash script that loops over files and prints their sizes.
6. Kill a process by name.

## 🧩 Interview Questions
- Explain what `chmod 777` does and why it's dangerous.
- How do you find which process is using a port?
- Difference between a hard link and a symbolic link.
- How would you schedule a nightly database backup?
- Explain the boot process and systemd's role.

---

# 📄 Cheat Sheet
```
LINUX: Torvalds 1991; distro=kernel+tools; shell=Bash; everything is a file
FS: / /bin /etc(config) /home /var(logs) /tmp /usr /dev /proc /boot
NAV: pwd ls cd; . (current) .. (parent) ~ (home); absolute vs relative
FILES: touch cp mv rm(-r) cat less head tail(-f) grep find wc sort uniq
PIPE | ; REDIRECT > >> < 2>; WILDCARD * ? []
PERMISSIONS: r=4 w=2 x=1; u/g/o; 755=rwxr-xr-x 644=rw-r--r-- 777=all
  chmod 755 file; chmod u+x; chown user:group
PROCESS: ps aux, top/htop, kill(-9 force,-15 term), & background, nohup, nice
USERS: whoami id useradd passwd su sudo; root=UID0; /etc/passwd /etc/shadow
PACKAGES: apt(Ubuntu) yum/dnf(RHEL) pacman(Arch); apt update vs upgrade
SERVICES: systemctl start/stop/status/enable(boot); journalctl -u -f
CRON: min hour dom mon dow cmd; "0 2 * * *"=2AM daily; crontab -e
SSH: ssh user@host; ssh-keygen; scp/rsync
NET: ip addr, ping, netstat/ss, curl/wget, dig
BASH: #!/bin/bash; $var $(cmd); $0 $1 $# $? $@; if [ -f ]; for/while; -eq -gt -f -d -z
```

# 🔁 Revision Notes
- Filesystem hierarchy: /etc(config), /var(logs), /home, /bin.
- Permissions: r=4 w=2 x=1; memorize 755, 644, 777; compute on paper.
- Core commands: ls, cd, cp, mv, rm, grep, find, chmod, chown.
- Pipes and redirection.
- Process mgmt: ps, top, kill -9/-15, & background.
- sudo/su; package managers by distro; apt update vs upgrade.
- systemctl (enable=boot), journalctl, cron syntax, ssh.
- Bash: shebang, variables, $? and $1, if/for/while, test operators.

---
*End of Volume 12. Next: Volume 13 — Mathematics.*
