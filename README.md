OSCP Prep Plan

Phase	Weeks	Goal	Topics / Commands	Practice / Machines
Phase 1	1-2	Become comfortable in Linux and networking	"Linux: ls, cd, cat, grep, find, chmod, chown, curl, wget, tar, ssh, scp

Practice:
- Install Kali Linux
- Use terminal only
- Navigate without GUI

Networking:
- TCP vs UDP
- Ports
- DNS
- HTTP/HTTPS
- SMB
- SSH
- FTP

Flow:
Client -> Service -> Vulnerability -> Shell -> PrivEsc

Basic Scripting:
- for loops
- requests
- subprocess
- file reading
- regex basics"	
Phase 2	3-4	Enumeration Mastery	"Nmap:
- nmap -sCV
- nmap -p-
- nmap -sU
- Service detection
- Version detection
- NSE scripts

Web Enumeration:
- gobuster
- feroxbuster
- ffuf
- nikto

Understand:
- Virtual hosts
- Directories
- File uploads
- Login portals

SMB:
- enum4linux
- smbclient
- crackmapexec"	"Lame
Blue
Legacy
Devel
Optimum"
Phase 3	5-6	Web Exploitation	"File Upload
LFI (?page=../../../etc/passwd)
Command Injection (ping 127.0.0.1 && whoami)
Authentication Flaws
- Default credentials
- Password reuse
- Hidden admin panels
SQL Injection
- sqlmap (understand it)"	"Nibbles
Beep
Sense
Cronos
Valentine"
Phase 4	7-8	Linux Privilege Escalation	"Run:
- sudo -l
- linpeas.sh

Learn:
- Sudo Misconfigurations
- SUID Binaries (find / -perm -4000)
- Cron Jobs
- Writable Scripts
- PATH Hijacking
- Capabilities (getcap -r /)"	"Tartarsauce
Irked
Friendzone
Sunday"
Phase 5	9-10	Windows Privilege Escalation	"Learn:
- WinPEAS
- Service Misconfigurations
- Scheduled Tasks
- Registry Issues
- Stored Credentials
- AlwaysInstallElevated

Commands:
- whoami /priv
- systeminfo"	"Active
Jeeves
Bastion
Bart"
Phase 6	11-12	AD & OSCP-Style Chains	"Understand:
- Kerberos
- LDAP
- SMB
- WinRM

Learn:
- bloodhound
- crackmapexec
- impacket"	"Active
Tally
Jail
Falafel
Devops"
Final 2 Weeks		Exam Preparation	"Do NOT learn new topics.

Build Methodology:
1. Nmap
2. Service Enumeration
3. Web Enumeration
4. Credential Search
5. Initial Access
6. PrivEsc
7. Documentation

Create:
- Linux Checklist
- Windows Checklist
- Web Checklist"	"What clue did I find?
Why did I try the next step?
What evidence justified my decision?"
<img width="1012" height="2250" alt="image" src="https://github.com/user-attachments/assets/10c626b2-ac62-45a0-a9fe-f3b3dcd6a4d0" />
