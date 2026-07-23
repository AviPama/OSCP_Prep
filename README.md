**OSCP Prep Plan**
| Phase | Weeks | Goal | Topics / Commands | Practice / Machines |
|-------|--------|------------------------------|------------------------------|------------------------------|
| Phase 1 | 1-2 | Become comfortable in Linux and networking | Linux: ls, cd, cat, grep, find, chmod, chown, curl, wget, tar, ssh, scp; Networking: TCP vs UDP, Ports, DNS, HTTP/HTTPS, SMB, SSH, FTP; Flow: Client -> Service -> Vulnerability -> Shell -> PrivEsc; Basic scripting: loops, requests, subprocess, file reading, regex | Install Kali Linux; Use terminal only; Navigate without GUI |
| Phase 2 | 3-4 | Enumeration Mastery | Nmap: nmap -sCV, nmap -p-, nmap -sU; Service detection; Version detection; NSE scripts; Web enumeration: gobuster, feroxbuster, ffuf, nikto; Virtual hosts; Directories; File uploads; Login portals; SMB: enum4linux, smbclient, crackmapexec | Lame, Blue, Legacy, Devel, Optimum |
| Phase 3 | 5-6 | Web Exploitation | File upload; LFI; Command injection; Authentication flaws; Default creds; Password reuse; Hidden admin panels; SQL Injection; sqlmap | Nibbles, Beep, Sense, Cronos, Valentine |
| Phase 4 | 7-8 | Linux PrivEsc | sudo -l; linpeas.sh; Sudo misconfigs; SUID binaries; Cron jobs; Writable scripts; PATH hijacking; Capabilities | Tartarsauce, Irked, Friendzone, Sunday |
| Phase 5 | 9-10 | Windows PrivEsc | WinPEAS; Service misconfigs; Scheduled tasks; Registry issues; Stored credentials; AlwaysInstallElevated; whoami /priv; systeminfo | Active, Jeeves, Bastion, Bart |
| Phase 6 | 11-12 | AD & OSCP-Style Chains | Kerberos; LDAP; SMB; WinRM; bloodhound; crackmapexec; impacket | Active, Tally, Jail, Falafel, Devops |
| Final 2 Weeks | — | Exam Preparation | Do NOT learn new topics; Build methodology: Nmap → Enumeration → Web → Creds → Initial Access → PrivEsc → Documentation; Create Linux/Windows/Web checklists | Reflect: What clue did I find? Why next step? What evidence justified decision? |
