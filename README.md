# EL2026JAN-02
Task 2: Operating System Security Fundamentals (Linux &amp; Windows)
# Task 2: Operating System Security Fundamentals (Linux & Windows)

## Objective
To understand and implement OS-level security concepts such as user access control, file permissions, firewall configuration, service management, and system hardening on Linux and Windows.

## Environment
- **Linux:** Kali Linux (VirtualBox)
- **Windows:** Windows Defender & Windows Firewall

## Key Activities
- Explored user accounts and privilege levels
- Managed file permissions using `ls -l`, `chmod`, and `chown`
- Installed and configured firewall on Kali Linux
- Identified and disabled unnecessary services
- Applied basic OS hardening practices

## Firewall Configuration (Linux)
UFW is not installed by default on Kali Linux.

```bash
sudo apt update
sudo apt install ufw -y
sudo ufw enable
sudo ufw status
