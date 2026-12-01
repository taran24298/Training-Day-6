# DAILY TRAINING REPORT
## Cyber Security Training – Linux & Networking Fundamentals

### Training Details

| Particulars | Details |
|---|---|
| Course | B.Tech – Computer Science & Engineering (Cyber Security) |
| Training Area | Linux Fundamentals & Networking Basics |
| Duration | 22 Days (of a 30-day training program) |
| Tools Used | UTM, Kali Linux, Metasploitable 2, Nmap, Netcat |

---

# Day-Wise Training Log

## Day 1 – Introduction to Virtualization & UTM Installation

- Studied the basics of virtualization and why virtual machines are used for cybersecurity training.
- Downloaded UTM, a virtualization tool for Mac based on QEMU.
- Installed UTM on macOS and explored its interface.
- Learned how to create a new virtual machine and allocate CPU cores, RAM and disk space.
- Understood the difference between emulation and virtualization.

## Day 2 – Installing Kali Linux on UTM

- Downloaded the Kali Linux ARM64/QEMU image suitable for UTM on Mac.
- Created a new virtual machine and mounted the Kali Linux ISO.
- Configured VM settings: RAM 4GB, storage 40GB and network mode.
- Completed the Kali Linux installation wizard.
- Verified the installation by booting into Kali Linux.

## Day 3 – Basic Linux Commands – I

- Learned basic navigation commands: `pwd`, `ls` and `cd`.
- Practiced creating and removing files and directories using `touch`, `mkdir`, `rm` and `rmdir`.
- Understood the Linux file system hierarchy, including `/bin`, `/etc`, `/home`, `/var` and `/usr`.

## Day 4 – Basic Linux Commands – II

- Practiced file viewing and editing commands: `cat`, `less`, `more`, `head`, `tail`, `nano` and `vim`.
- Learned file manipulation commands: `cp`, `mv` and `rm`.
- Explored the `man` command and `--help` flag.

## Day 5 – File Permissions & Ownership

- Studied Linux file permissions: read, write and execute.
- Practiced changing permissions using `chmod`.
- Learned to change file ownership using `chown` and `chgrp`.
- Understood the concept of superuser (root) and the use of `sudo`.

## Day 6 – Users, Groups & Process Management

- Learned commands to manage users and groups: `useradd`, `usermod`, `passwd` and `groupadd`.
- Practiced process management commands: `ps`, `top`, `htop`, `kill`, `jobs`, `bg` and `fg`.
- Understood foreground and background processes.

## Day 7 – Linux Terminal – Package Management

- Explored the APT package manager used in Debian-based systems like Kali Linux.
- Practiced `apt update`, `apt upgrade`, `apt install` and `apt remove`.
- Learned to search for and verify installed packages using `apt list` and `dpkg`.

## Day 8 – Linux Terminal – Shell Basics & Redirection

- Learned about standard input, output and error streams in the Linux shell.
- Practiced redirection operators (`>`, `>>`, `<`) and piping (`|`).
- Explored basic shell scripting by writing and executing a simple `.sh` script.

## Day 9 – Linux Terminal – Networking Commands

- Learned networking commands: `ifconfig`, `ip a`, `ping`, `netstat` and `ss`.
- Practiced checking network interfaces and IP configuration.
- Understood NAT, Bridged and Host-only networking modes in UTM.

## Day 10 – Linux Terminal – Review & Practice

- Revised Linux commands through hands-on practice.
- Solved exercises combining navigation, permissions and process commands.
- Completed the first phase of training: environment setup and Linux fundamentals.

## Day 11 – Introduction to Metasploitable

- Studied the purpose of Metasploitable, an intentionally vulnerable Linux VM used for penetration testing practice.
- Downloaded the Metasploitable 2 virtual disk image.
- Created a new VM in UTM and attached the virtual disk image.

## Day 12 – Installing & Booting Metasploitable

- Completed the setup of the Metasploitable VM in UTM.
- Booted the VM and logged in using the default lab credentials.
- Verified the machine's IP address using `ifconfig`.

## Day 13 – Configuring a Shared Network Between VMs

- Configured Kali Linux and Metasploitable to use the same network mode.
- Verified that both VMs were assigned IP addresses on the same subnet.
- Learned how virtual network adapters allow VMs to communicate.

## Day 14 – Verifying Network Configuration

- Cross-checked IP addresses using `ip a` and `ifconfig`.
- Noted the subnet mask, gateway and interface names for both machines.
- Ensured there were no IP conflicts between the host machine and the VMs.

## Day 15 – Testing Connectivity – Ping (Kali to Metasploitable)

- Used the `ping` command from Kali Linux to test connectivity to Metasploitable.
- Observed ping statistics, including packets sent, received, packet loss and round-trip time.
- Confirmed successful communication between the two virtual machines.

## Day 16 – Testing Connectivity – Ping (Metasploitable to Kali)

- Tested connectivity from Metasploitable to Kali Linux using `ping`.
- Verified bidirectional connectivity between both machines.
- Documented the results to confirm that the lab network was functioning correctly.

## Day 17 – Introduction to Nmap

- Studied the purpose of Nmap for host discovery and port scanning.
- Learned basic Nmap syntax and common flags: `-sS`, `-sV`, `-p`, `-A` and `-O`.
- Ran a basic host-discovery scan from Kali Linux to detect Metasploitable.

## Day 18 – Port Scanning Metasploitable with Nmap

- Performed a full TCP port scan using `nmap -p- <target-ip>`.
- Identified open ports and the services running on them.
- Recorded the scan output for later reference.

## Day 19 – Service & Version Detection

- Used Nmap's service/version detection scan (`-sV`).
- Identified software versions running on open ports.
- Cross-referenced services such as FTP, SSH, Telnet, HTTP and MySQL.
- Understood why outdated or misconfigured services are a security risk.

## Day 20 – Exploring Vulnerable Services

- Explored intentionally vulnerable services on Metasploitable, including FTP and Telnet banners.
- Learned banner grabbing using `telnet` and `netcat`.
- Discussed the importance of disabling unnecessary and insecure services.

## Day 21 – Basic Netcat Practice

- Learned the basics of Netcat (`nc`) as a networking utility.
- Practiced simple client-server connections between Kali Linux and Metasploitable.
- Understood how Netcat is used for connectivity testing and troubleshooting.

## Day 22 – Review, Documentation & Summary

- Reviewed virtualization setup, Linux fundamentals and networking with Metasploitable.
- Consolidated notes and screenshots taken throughout the training.
- Prepared the daily training report summarizing the tools used and skills gained.

---

# Training Summary

During the 22-day training, I learned Linux fundamentals, file permissions, user and group management, package management, shell commands and networking basics.

I also practiced setting up a virtual lab using Kali Linux and Metasploitable 2, testing connectivity, performing Nmap scans and using Netcat for basic network troubleshooting.

The training helped me understand virtualization, Linux administration and network reconnaissance in a controlled lab environment.
