# Practical 3: Enumeration — User, Service & Resource Discovery

> **Objective:** Extract detailed information about valid users, running service versions/configurations, and exposed network resources (SMB shares, NFS exports, web directories, SNMP data) from open ports discovered during scanning.  
> **Lab Environment:** Kali Linux (`192.168.56.10`) -> Isolated Host-Only Target: Metasploitable 2 (`192.168.56.101`).  
> **Safety Rule:** Enumeration sends active, targeted requests to services. Perform these commands **only** in your isolated virtual lab or against explicitly authorized targets.

---

## 1. Meaning & Where Enumeration Fits in Ethical Hacking

**Enumeration** is the process of actively querying open ports and services to extract actionable system details—such as usernames, groups, software banners, configurations, network shares, exported file systems, and hidden web directories.

### How the Four Core Stages Connect

| Stage | Core Question Answered | Example Tools |
| :--- | :--- | :--- |
| **1. Reconnaissance** *(Practical 1)* | What information is publicly available? | `whois`, `dig`, `crt.sh`, `subfinder`, Google Dorks, Shodan |
| **2. Scanning** *(Practical 2)* | Which hosts, ports, and services are reachable? | `nmap`, `nc`, `nikto`, OpenVAS, `msfconsole` |
| **3. Enumeration** *(Practical 3)* | What **users, service details, and resources** can be extracted? | `enum4linux-ng`, `smbclient`, `showmount`, `snmpwalk`, `gobuster`, `curl`, NSE scripts |
| **4. Vulnerability Assessment** | Which weaknesses/misconfigurations put those resources at risk? | Nmap `--script vuln`, OpenVAS, `searchsploit`, manual verification |

---

## 2. Lab Setup & Tool Installation (Kali Linux)

Ensure your **Host-Only** lab is running (see [Practical_2_Scanning_Metasploit_Vulnerability.md](file:///c:/class%20project/Pracs/Practical_2_Scanning_Metasploit_Vulnerability.md) for VirtualBox setup) and verify connectivity:

```bash
ping -c 3 192.168.56.101
```

Install all required and recommended enumeration tools on Kali Linux:

```bash
sudo apt update
sudo apt install -y \
  nmap netcat-traditional curl \
  smbclient enum4linux enum4linux-ng smbmap \
  nfs-common snmp \
  gobuster dirb wordlists seclists
```

*(Note: If `enum4linux-ng` is unavailable in your apt cache, use `enum4linux` or install via `pipx install enum4linux-ng`.)*

---

## 3. Activity 1: User Enumeration

**What is User Enumeration?**  
Identifying valid local or domain usernames, UIDs/GIDs, groups, home directories, and login shells.

### Practical A: Enumerate Local Users (Authorized Console Access)
If you log into your Metasploitable 2 console (`msfadmin` / `msfadmin`), inspect `/etc/passwd`:

```bash
cat /etc/passwd
```

**Example Output:**
```text
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/bin/sh
msfadmin:x:1000:1000:msfadmin,,,:/home/msfadmin:/bin/bash
```

#### `/etc/passwd` Field Breakdown

| Field | Example | Meaning |
| :--- | :--- | :--- |
| 1 | `root` | Username |
| 2 | `x` | Password hash stored separately in `/etc/shadow` |
| 3 | `0` | User ID (`UID`) — `0` is root; `1000+` are usually regular human users |
| 4 | `0` | Primary Group ID (`GID`) |
| 5 | `root` | GECOS / user description |
| 6 | `/root` | Home directory |
| 7 | `/bin/bash` | Login shell (`/bin/false` or `/usr/sbin/nologin` means non-interactive) |

#### Essential Local User Commands
```bash
# List usernames only
cut -d: -f1 /etc/passwd

# Identify regular users (UID 1000 or higher)
awk -F: '$3 >= 1000 {print $1, $3}' /etc/passwd

# Extra: Filter users with an interactive login shell
grep -E '/bin/(bash|sh|zsh)$' /etc/passwd

# Check currently logged-in users
who
w              # Extra: shows what logged-in users are running

# Check current user and group memberships
whoami
id
groups         # Extra: list group names
```

---

### Practical B: Remote User & System Enumeration via SMB
**SMB (Server Message Block)** runs over TCP ports **139** (NetBIOS) and **445** (Direct SMB). Metasploitable 2 runs Samba, which often exposes user lists, workgroups, and shares over unauthenticated (null) sessions.

```bash
# 1. Confirm SMB ports are open
nmap -p 139,445 -sV 192.168.56.101

# 2. Comprehensive SMB enumeration (workgroup, users, groups, shares, OS info)
enum4linux-ng -A 192.168.56.101
# Fallback if enum4linux-ng is not installed:
enum4linux -a 192.168.56.101

# 3. List SMB shares without a password (-N = no password)
smbclient -L //192.168.56.101 -N
```

#### Extra Remote User Enumeration Commands
```bash
# 1. Nmap SMB user & share enumeration scripts
nmap -p 139,445 --script smb-enum-users,smb-enum-shares 192.168.56.101

# 2. rpcclient null session user/group query
rpcclient -U "" -N 192.168.56.101 -c "enumdomusers; enumdomgroups"

# 3. Extra: SMTP user enumeration (Port 25) using VRFY on lab target
nc -nv 192.168.56.101 25
# Type: VRFY msfadmin   (252/250 indicates valid user; 550 indicates unknown)
# Or via Nmap:
nmap -p 25 --script smtp-enum-users 192.168.56.101

# 4. Extra: Metasploit SMB user enumeration module
# Inside msfconsole:
# use auxiliary/scanner/smb/smb_enumusers
# set RHOSTS 192.168.56.101
# run
```

---

## 4. Activity 2: Service Enumeration

**What is Service Enumeration?**  
Collecting granular details—banners, exact software versions, supported protocols/ciphers, anonymous access, and configuration options—from open ports.

### Practical A: FTP Enumeration (Port 21)
```bash
# 1. Verify FTP service and version
nmap -p 21 -sV 192.168.56.101

# 2. Grab the FTP banner directly with Netcat
nc -nv 192.168.56.101 21
# Example output: 220 (vsFTPd 2.3.4) or 220 ProFTPD Server ready

# 3. Query FTP server system info (SYST/FEAT/STAT)
nmap -p 21 --script ftp-syst 192.168.56.101

# 4. Check if anonymous FTP login is allowed (does not brute-force)
nmap -p 21 --script ftp-anon 192.168.56.101

# Extra: If anonymous FTP is allowed in your lab, inspect permitted files safely
ftp 192.168.56.101
# Name: anonymous | Password: (press Enter) -> ls -> bye
```

### Practical B: SSH Enumeration (Port 22)
```bash
# 1. Identify SSH software and version
nmap -p 22 -sV 192.168.56.101

# 2. Enumerate supported encryption, MAC, and key exchange algorithms
nmap -p 22 --script ssh2-enum-algos 192.168.56.101

# Extra: Grab SSH banner and check host key / auth methods
nc -nv 192.168.56.101 22
nmap -p 22 --script ssh-auth-methods,ssh-hostkey 192.168.56.101
```
**What to record:** OpenSSH version, weak/legacy algorithms (e.g., `ssh-dss`, `cbc`, `diffie-hellman-group1-sha1`), and allowed authentication methods (`password` vs `publickey`).

### Practical C: HTTP / Web Service Enumeration (Port 80 / 443 / 8080)
```bash
# 1. Identify web server software and version
nmap -p 80 -sV 192.168.56.101

# 2. Fetch HTTP response headers (Server, X-Powered-By, cookies, security headers)
curl -I http://192.168.56.101

# 3. Fetch homepage HTML source
curl http://192.168.56.101

# 4. Check allowed HTTP methods (GET, POST, PUT, DELETE, OPTIONS, TRACE)
nmap -p 80 --script http-methods 192.168.56.101

# Extra: Fingerprint CMS, frameworks, and check robots.txt + title
whatweb http://192.168.56.101
curl -s http://192.168.56.101/robots.txt
nmap -p 80 --script http-title,http-headers,http-robots.txt 192.168.56.101
```

### Practical D: SNMP Enumeration (UDP Port 161)
**SNMP (Simple Network Management Protocol)** is used to monitor devices. If misconfigured with default read-only community strings (like `public` in a lab), it leaks extensive system data.

```bash
# 1. Check whether UDP port 161 (SNMP) is open
sudo nmap -sU -p 161 192.168.56.101

# 2. Install SNMP utilities
sudo apt install snmp -y

# 3. Query system MIB tree using the lab-configured 'public' community string
snmpwalk -v2c -c public 192.168.56.101 system

# Extra: Query useful SNMP OIDs (if enabled on target)
snmpwalk -v2c -c public 192.168.56.101 1.3.6.1.2.1.25.4.2.1.2  # Running processes
snmpwalk -v2c -c public 192.168.56.101 1.3.6.1.2.1.6.13.1.3    # Listening TCP ports
snmpwalk -v2c -c public 192.168.56.101 1.3.6.1.4.1.77.1.2.25   # Windows/Samba users (if exposed)
```
*(Only use the community string configured for your lab. Do not brute-force credentials.)*

### Extra Service Checks (Common on Metasploitable 2)
```bash
# RPCbind / Portmapper (Port 111) — reveals NFS and RPC program numbers
rpcinfo -p 192.168.56.101

# MySQL (Port 3306) — check version and banner info
nmap -p 3306 -sV --script mysql-info 192.168.56.101

# SMTP (Port 25) — check supported commands
nmap -p 25 -sV --script smtp-commands 192.168.56.101
```

---

## 5. Activity 3: Resource Discovery

**What is Resource Discovery?**  
Finding accessible files, shared folders, mounted drives, and web paths exposed over the network.

### Practical A: SMB Shared Folder Discovery
```bash
# 1. List available SMB shares using a null (passwordless) session
smbclient -L //192.168.56.101 -N

# Extra: List shares AND read/write permissions cleanly with smbmap
smbmap -H 192.168.56.101
```
**Example Output:**
```text
Sharename       Type      Comment
---------       ----      -------
tmp             Disk      oh noes!
opt             Disk
IPC$            IPC       IPC Service (metasploitable server (Samba 3.0.20-Debian))
```

Connect to an intentionally accessible lab share (e.g., `tmp`):
```bash
smbclient //192.168.56.101/tmp -N
```
Inside the `smb: \>` prompt:
```text
smb: \> ls
smb: \> get filename.txt     # Download a permitted lab file to Kali
smb: \> exit
```

### Practical B: NFS (Network File System) Resource Discovery (Port 2049)
```bash
# 1. Check whether NFS port 2049 (and rpcbind 111) is open
nmap -p 111,2049 -sV 192.168.56.101

# 2. List exported NFS directories
showmount -e 192.168.56.101
# Example output: Export list for 192.168.56.101: / *
```

Mount an authorized lab export to inspect it safely:
```bash
# 3. Create a local mount directory and mount the share
sudo mkdir -p /mnt/lab-nfs
sudo mount -t nfs 192.168.56.101:/home /mnt/lab-nfs

# Note: On modern Kali Linux against older Metasploitable 2, specify NFSv2/v3 + nolock if mount hangs/fails:
# sudo mount -t nfs -o vers=2,nolock 192.168.56.101:/ /mnt/lab-nfs

# 4. List exported contents
ls -la /mnt/lab-nfs

# 5. Always unmount cleanly when finished
sudo umount /mnt/lab-nfs
```

### Practical C: Web Directory Discovery (Gobuster & Alternatives)
```bash
# 1. Install Gobuster and inspect available wordlists
sudo apt install gobuster -y
ls /usr/share/wordlists/dirb/

# 2. Run directory brute-forcing against the lab web server
gobuster dir -u http://192.168.56.101 -w /usr/share/wordlists/dirb/common.txt

# Extra: Search for common file extensions (.php, .html, .txt, .bak) and save output
gobuster dir -u http://192.168.56.101 \
  -w /usr/share/wordlists/dirb/common.txt \
  -x php,html,txt \
  -o gobuster_results.txt

# Extra: Alternative fast web fuzzers on Kali
# feroxbuster -u http://192.168.56.101 -w /usr/share/wordlists/dirb/common.txt
# ffuf -u http://192.168.56.101/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc 200,301,302,403
```
**Interpreting HTTP Status Codes:**
- `200 OK` — Accessible page/directory.
- `301` / `302` — Redirect (often to a directory slash or login page).
- `403 Forbidden` — Resource exists, but access is restricted.
- `401 Unauthorized` — Protected resource requiring authentication.

### Resource Recording Checklist

| Resource Type | What to Observe & Record |
| :--- | :--- |
| **SMB Shares** | Share names (`tmp`, `opt`, `IPC$`), anonymous access allowed (`Yes`/`No`), Read vs. Write permissions |
| **NFS Exports** | Exported paths (`/` or `/home`), allowed client range (`*` = anyone), `root_squash` / `no_root_squash` |
| **Web Directories** | Discovered paths (`/dvwa`, `/mutillidae`, `/phpMyAdmin`, `/test`), HTTP status codes, server headers |
| **FTP** | Banner/version, anonymous login enabled (`230 Login successful`), readable/writable directories |
| **SNMP** | Exposed community string (`public`), system description, uptime, process/port disclosure |

---

## 6. Troubleshooting ("If Not Working — Why & How to Fix")

| Issue | Why It Happens | Fix |
| :--- | :--- | :--- |
| **`smbclient` / `enum4linux` fails with `protocol negotiation failed: NT_STATUS_CONNECTION_RESET` or `SMB1 disabled`** | Modern Kali Linux disables legacy **SMBv1 (`NT1`)** by default, while Metasploitable 2 (Samba 3.0.20) only speaks SMBv1. | Force SMBv1 client min protocol for the lab:<br>`smbclient -L //192.168.56.101 -N --option='client min protocol=NT1'`<br>`smbclient //192.168.56.101/tmp -N --option='client min protocol=NT1'` |
| **`enum4linux-ng` not found** | Not pre-installed on all Kali builds. | Use `enum4linux -a 192.168.56.101`, or install via `sudo apt install enum4linux-ng -y` / `pipx install enum4linux-ng`. |
| **`showmount: command not found`** | `nfs-common` package is missing. | `sudo apt update && sudo apt install nfs-common -y` |
| **`mount.nfs: Protocol not supported` or hangs** | Modern Kali defaults to NFSv4, whereas Metasploitable 2 uses NFSv2/v3. | Specify version and `nolock`:<br>`sudo mount -t nfs -o vers=2,nolock 192.168.56.101:/ /mnt/lab-nfs` (or `vers=3,nolock`). |
| **`umount: target is busy`** | Your terminal's current working directory is inside `/mnt/lab-nfs`. | `cd ~ && sudo umount /mnt/lab-nfs` |
| **`gobuster` fails: `wordlists/dirb/common.txt: no such file`** | Wordlist package not installed. | `sudo apt install dirb wordlists -y` or use `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt`. |
| **`gobuster` error: `wildcards / non-existent urls return 200`** | Target returns a custom 200 error page for every path. | Add `--exclude-length <bytes>` or inspect one fake URL with `curl -i http://192.168.56.101/nonexistent123`. |
| **`snmpwalk` shows `Timeout: No Response`** | SNMP is not running/installed on the target, UDP 161 is filtered, or community string is not `public`. | Verify with `sudo nmap -sU -p 161 192.168.56.101` (note: Metasploitable 2 does not enable `snmpd` by default unless configured). |

---

## 7. Security Recommendations (How to Remediate Enumeration Findings)

In a real assessment or practical journal, always pair **what you found** with **how to fix it**:

| Enumeration Finding | Security Risk | Recommended Remediation |
| :--- | :--- | :--- |
| **Anonymous SMB / Null Sessions & Writable `tmp` Share** | Unauthenticated attackers can list users, shares, and read/upload files. | Disable SMBv1, set `restrict anonymous = 2` in `smb.conf`, require authentication on all shares, and remove public write permissions. |
| **World-Exported NFS (`/` or `/home` to `*`)** | Any host on the network can mount sensitive file systems (e.g., `/etc/passwd`, SSH keys). | Restrict `/etc/exports` to specific trusted IPs (not `*`), export only necessary paths, and enforce `root_squash`. |
| **Anonymous FTP Enabled** | Allows unauthenticated users to browse or upload files. | Disable anonymous login (`anonymous_enable=NO` in `vsftpd.conf`) or replace FTP with SFTP/SCP. |
| **Outdated Software & Verbose Banners (`Apache 2.2.8`, `OpenSSH 4.7p1`, `vsftpd 2.3.4`)** | Attackers map exact versions directly to public CVEs/Metasploit modules. | Upgrade services to supported patched versions; minimize banner disclosure (`ServerTokens Prod`, `ServerSignature Off`). |
| **Exposed Web Admin Paths (`/phpMyAdmin`, `/test`, `/dvwa`)** | Increases web attack surface and brute-force/exploit exposure. | Remove test/demo apps from production, restrict admin panels by IP/VPN, and disable directory listing (`Options -Indexes`). |
| **SNMP v1/v2c with `public` Community String** | Cleartext community strings leak processes, network layout, and OS info. | Disable SNMP if unused, or migrate to **SNMPv3** with authentication + encryption (`authPriv`) and firewall UDP 161. |
| **Weak SSH Algorithms (`CBC`, `SHA1`)** | Susceptible to cryptographic downgrade or known cipher weaknesses. | Harden `/etc/ssh/sshd_config` to allow only modern ciphers/KEX (e.g., `chacha20-poly1305`, `aes256-gcm`, `curve25519-sha256`). |

### Practical Workflow Recommendations
1. **Follow the 4-Stage Pipeline:** Always run `nmap` (Practical 2) before enumeration so you only run `enum4linux-ng`, `showmount`, `gobuster`, or `snmpwalk` against ports that are actually open.
2. **Log Everything Automatically:** Run `script -a practical3_enum.log` or pipe outputs with `| tee output.txt` so screenshots and journal tables have exact evidence.
3. **Verify Before Mounting/Writing:** Read share listings first (`smbclient -L`, `showmount -e`), inspect permissions, and remember to `umount /mnt/lab-nfs` before shutting down the VM.
4. **Combine Tools:** Cross-verify Nmap NSE scripts (`ftp-anon`, `http-methods`, `smb-enum-shares`) with dedicated tools (`smbclient`, `curl`, `gobuster`) to avoid missing findings or reporting false positives.

---

## 8. Enumeration Practical Journal Report Template

```markdown
# Practical 3: Enumeration — User, Service & Resource Discovery

- **Student Name:** <Your Name>
- **Date:** <YYYY-MM-DD>
- **Attacker Machine:** Kali Linux (`192.168.56.10`)
- **Target Machine:** Metasploitable 2 (`192.168.56.101`)
- **Aim:** To perform user enumeration, service enumeration, and network resource discovery in an isolated lab using Kali Linux tools, and recommend remediation measures.

## 1. Tools Used
Kali Linux, Metasploitable 2, Nmap (with NSE scripts), Netcat (`nc`), `curl`, `enum4linux-ng` / `enum4linux`, `smbclient`, `showmount` (`nfs-common`), `gobuster`, and `snmpwalk`.

## 2. Observations Summary Table

| Activity | Command(s) Run | Information Obtained |
| :--- | :--- | :--- |
| **Local User Enumeration** | `cat /etc/passwd`, `awk -F: '$3 >= 1000 {print $1,$3}' /etc/passwd`, `who`, `id` | Local user accounts, UIDs/GIDs, home dirs, login shells |
| **SMB User & Share Enum** | `enum4linux-ng -A <TARGET>`, `smbclient -L //<TARGET> -N` | Workgroup, Samba version, disclosed users, shares (`tmp`, `opt`, `IPC$`) |
| **FTP Enumeration** | `nmap -p 21 -sV --script ftp-anon,ftp-syst <TARGET>`, `nc -nv <TARGET> 21` | FTP banner/version, anonymous login status |
| **SSH Enumeration** | `nmap -p 22 -sV --script ssh2-enum-algos <TARGET>` | OpenSSH version, supported ciphers/KEX algorithms |
| **HTTP Enumeration** | `curl -I http://<TARGET>`, `nmap -p 80 --script http-methods <TARGET>` | Web server/PHP headers, allowed HTTP methods |
| **SNMP Enumeration** | `sudo nmap -sU -p 161 <TARGET>`, `snmpwalk -v2c -c public <TARGET> system` | SNMP status / system description (if enabled) |
| **NFS Resource Discovery** | `nmap -p 2049 <TARGET>`, `showmount -e <TARGET>` | Exported NFS directories and allowed hosts |
| **Web Directory Discovery** | `gobuster dir -u http://<TARGET> -w /usr/share/wordlists/dirb/common.txt` | Accessible directories/paths and HTTP status codes |

## 3. Key Findings & Recommendations
1. **Exposed Shares / Exports:** `<e.g., SMB tmp share accessible anonymously; NFS / exported to *>` -> **Fix:** Restrict access controls and disable anonymous/wildcard sharing.
2. **Legacy / Anonymous Services:** `<e.g., Anonymous FTP / outdated Apache & Samba banners>` -> **Fix:** Patch services, disable unused protocols, and minimize banner disclosure.
3. **Accessible Web Paths:** `<e.g., /dvwa, /phpMyAdmin, /mutillidae returning HTTP 200>` -> **Fix:** Remove demo/test paths and enforce authentication/IP restrictions.

## 4. Conclusion
Enumeration successfully extracted detailed user accounts, service configurations, banners, network shares (`SMB`/`NFS`), and accessible web directories from the previously scanned open ports. Documenting both exposed resources and targeted hardening steps bridges technical discovery with practical risk reduction.
```

---

## 9. Viva / Exam Quick Review Questions

| Question | Concise Answer |
| :--- | :--- |
| **What is enumeration?** | Actively extracting detailed user, service, configuration, and resource information from discovered open ports. |
| **Difference between scanning and enumeration?** | Scanning identifies live hosts, open ports, and service versions; enumeration probes those services deeper to extract usernames, shares, directories, and configurations. |
| **What is user enumeration?** | Identifying valid usernames, UIDs/GIDs, and group memberships on a target system. |
| **What file stores local user accounts on Linux, and where are password hashes stored?** | Account details are in `/etc/passwd`; actual password hashes are stored in `/etc/shadow`. |
| **What is SMB and which ports does it use?** | Server Message Block — a network file/printer/IPC sharing protocol using TCP ports `139` and `445`. |
| **What does `smbclient -L //IP -N` do?** | Lists (`-L`) available SMB shares on the target using a null/passwordless (`-N`) session. |
| **What is NFS and how do you list its shares?** | Network File System (TCP/UDP `2049`); `showmount -e <IP>` lists exported directories. |
| **What is SNMP and why is `public` risky?** | Simple Network Management Protocol (UDP `161`); default community strings like `public` allow anyone on the network to read device/system data. |
| **What is Gobuster used for?** | Brute-forcing hidden web directories, files, subdomains, or virtual hosts using a wordlist. |
| **Why do modern Kali SMB tools sometimes fail against Metasploitable 2?** | Metasploitable 2 uses older Samba (SMBv1/`NT1`), which modern `smbclient` disables by default unless `--option='client min protocol=NT1'` is set. |
