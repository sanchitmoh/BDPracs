# Practical 4: Network Testing — Packet Analysis, Network Monitoring & Sniffing

> **Objective:** Observe and understand how network traffic travels between devices by capturing packets (`Wireshark`, `tcpdump`, `tshark`), analyzing protocols (`ICMP`, `DNS`, `TCP`, `UDP`, `HTTP`, `TLS`), monitoring interfaces and sockets (`ip`, `ss`, `iftop`), and evaluating packet sniffing security risks.  
> **Lab Environment:** Kali Linux (`192.168.56.10` / local interface) + optional isolated Metasploitable 2 target (`192.168.56.101`).  
> **Ethics & Scope:** Only capture and inspect traffic on your own machine or an isolated lab network you control. Never run active sniffing (such as ARP spoofing) on shared, college, or public networks.

---

## 1. Meaning & Core Concepts

### How Practical 4 Connects to Practicals 1–3
- **Practicals 1–3** discovered *external info, open ports, users, and resources*.
- **Practical 4** inspects the **actual packets on the wire**—showing *how* protocols communicate, troubleshoot connectivity, and expose or protect sensitive data.

### What is Packet Sniffing?
**Packet sniffing** is the process of capturing and decoding data packets transmitted across a network interface. Captured metadata and payloads typically include:
- Source & destination **MAC addresses** (Ethernet II header)
- Source & destination **IP addresses** (IPv4/IPv6 header)
- Source & destination **ports**, sequence numbers, and **TCP flags** (`SYN`, `ACK`, `FIN`, `RST`)
- **Protocol** (`ICMP`, `DNS`, `TCP`, `UDP`, `HTTP`, `TLS`) and packet length
- **Payload** (cleartext application data if unencrypted; encrypted ciphertext if TLS/HTTPS/SSH)

### Standard Packet Encapsulation Layers

| Layer / Component | Purpose | Example Fields Observed |
| :--- | :--- | :--- |
| **Ethernet II Header** | Local link-layer delivery | Source MAC, Destination MAC, EtherType (`0x0800` IPv4) |
| **IP Header** | End-to-end logical routing | Source IP, Destination IP, TTL, Protocol |
| **TCP / UDP Header** | Transport & port multiplexing | Source Port, Dest Port, Flags (`SYN/ACK`), Window Size |
| **Payload** | Application data | HTTP `GET /`, DNS query `example.com`, or TLS encrypted bytes |
| **Trailer (FCS)** | Link-layer integrity check | Frame Check Sequence (often stripped by NIC hardware before capture) |

> **Encryption Note:** **HTTPS (TLS)** and **SSH** encrypt the application payload. A passive sniffer still sees metadata (IPs, ports, SNI/DNS lookups, packet timing/size), but cannot read the HTTP body or credentials without decryption keys.

---

## 2. Tools Required & Installation (Kali Linux)

| Tool | Purpose |
| :--- | :--- |
| **Wireshark** | Graphical protocol analyzer for deep packet inspection |
| **tcpdump** | Lightweight CLI packet capture and `.pcap` writer |
| **Tshark** | Command-line version of Wireshark (supports display filters `-Y`) |
| **ip** (`iproute2`) | Inspect network interfaces, IP addresses, and RX/TX packet stats |
| **ss** | Monitor listening sockets and active TCP/UDP connections |
| **ping** | Generate ICMP Echo Request/Reply traffic for testing |
| **iftop** | Real-time per-host bandwidth monitor |
| **nethogs** *(extra)* | Real-time per-process bandwidth monitor |

```bash
# Install all tools on Kali Linux / Ubuntu / WSL
sudo apt update
sudo apt install -y wireshark tshark tcpdump iproute2 iftop nethogs dnsutils
```
*(During Wireshark installation, if asked "Should non-superusers be able to capture packets?", select **Yes** so members of the `wireshark` group can capture without running the GUI as root.)*

---

## 3. Activity 1: Packet Analysis Using Wireshark & Tshark

### Step 1: Identify Your Active Network Interface
```bash
ip -br addr
```
**Example Output:**
```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.56.10/24
wlan0            UP             192.168.1.10/24
```
Note the interface carrying the traffic you want to inspect (e.g., `eth0`, `wlan0`, `vboxnet0`, or `lo` for localhost).

### Step 2: Launch Wireshark & Capture Traffic
```bash
# Launch from terminal (or open from Kali Applications menu)
sudo wireshark
# Or, if your user is in the 'wireshark' group:
# wireshark &
```
1. Double-click your active interface (or `any` on Linux to watch all interfaces).
2. Generate test traffic in a terminal (e.g., `ping -c 4 127.0.0.1` or `dig @8.8.8.8 example.com`).
3. Click the red **Stop** button after capturing a few seconds of packets.
4. Click any packet in the top pane and expand the middle **Packet Details** pane:
   - `Frame` -> `Ethernet II` -> `Internet Protocol Version 4` -> `TCP / UDP / ICMP` -> `Application Protocol` (`DNS` / `HTTP`).

### Step 3: Essential Wireshark Display Filters

| Display Filter | Purpose |
| :--- | :--- |
| `icmp` | Show ICMP Echo Request/Reply and diagnostic packets |
| `tcp` | Show all TCP packets |
| `udp` | Show all UDP packets |
| `dns` | Show DNS queries and responses |
| `http` | Show cleartext HTTP requests and responses |
| `tls` | Show encrypted TLS handshakes and application data |
| `ip.addr == 192.168.1.10` | Show traffic to or from a specific IP |
| `tcp.port == 443` | Show TCP traffic on port 443 (HTTPS) |
| `tcp.flags.syn == 1` *(extra)* | Show TCP connection initiation (`SYN` and `SYN-ACK`) |
| `http.request` *(extra)* | Show only HTTP requests (`GET`, `POST`, etc.) |
| `dns.qry.name contains "example"` *(extra)* | Filter DNS lookups for a specific domain |
| `arp` *(extra)* | Inspect ARP address resolution broadcasts/replies |
| `tcp.analysis.retransmission` *(extra)* | Spot packet loss / network congestion |

> **Pro Tip in Wireshark:** Right-click any TCP/HTTP packet and select **Follow -> TCP Stream** (or **HTTP Stream**) to reassemble the entire conversation cleanly in one window.

### Extra: Command-Line Analysis with `tshark`
```bash
# List interfaces
tshark -D

# Live capture of ICMP packets
sudo tshark -i any -f "icmp"

# Capture 20 DNS packets and print query names
sudo tshark -i any -c 20 -Y "dns" -T fields -e ip.src -e ip.dst -e dns.qry.name

# Read an existing PCAP file with a Wireshark display filter
tshark -r capture.pcap -Y "http.request"
```

---

## 4. Activity 2: Packet Capture Using `tcpdump`

**What is PCAP?**  
**PCAP** (`.pcap` / `.pcapng`) is the standard packet capture file format used to save raw network traffic for offline analysis in `tcpdump`, `tshark`, or `Wireshark`.

### Step 1: List Available Interfaces
```bash
sudo tcpdump -D
```
Example: `1. eth0`, `2. lo`, `3. any`, `4. vboxnet0`

### Step 2: Capture ICMP Packets
Open **two terminals**:
```bash
# Terminal 1: Start ICMP capture (-nn disables DNS/port name resolution for speed)
sudo tcpdump -i any -nn icmp
```
```bash
# Terminal 2: Generate ICMP traffic
ping -c 4 127.0.0.1
```
You will observe alternating **ICMP echo request** and **ICMP echo reply** packets.

### Step 3: Capture DNS Traffic (Port 53)
```bash
# Terminal 1: Listen on UDP/TCP port 53
sudo tcpdump -i any -nn port 53
```
```bash
# Terminal 2: Trigger an uncached DNS query directly to 8.8.8.8
dig @8.8.8.8 example.com
```
Observe the outbound query (`A? example.com`) and inbound response containing the IP address.

### Step 4: Save & Replay a `.pcap` File
```bash
# Capture packets and write raw data to capture.pcap (press Ctrl+C to stop)
sudo tcpdump -i any -w capture.pcap

# Read the saved capture back in the terminal
tcpdump -nn -r capture.pcap

# Open the capture graphically in Wireshark
wireshark capture.pcap
```

### Extra High-Value `tcpdump` Commands
```bash
# 1. Capture only the TCP 3-way handshake (SYN / SYN-ACK) to understand connections
sudo tcpdump -i any -nn 'tcp[tcpflags] & (tcp-syn) != 0'

# 2. Capture cleartext HTTP traffic in ASCII (-A) on your lab network
sudo tcpdump -i vboxnet0 -nn -A host 192.168.56.101 and port 80

# 3. Capture exactly 50 packets with verbose timestamps and no truncation (-s 0)
sudo tcpdump -i any -nn -s 0 -c 50 -w lab_sample.pcap
```

---

## 5. Activity 3: Network Monitoring (`ss`, `ip`, `iftop` & Extras)

### A. Monitor Sockets & Connections (`ss`)
```bash
# Show all listening TCP (-t) and UDP (-u) ports numerically (-n)
ss -tuln

# Extra: Also show the owning process/PID (-p) — requires sudo
sudo ss -tulnp

# Show all active/established/listening TCP connections
ss -ant

# Extra: Quick socket summary counts
ss -s
```

### B. Monitor Interface Statistics (`ip -s link`)
```bash
ip -s link
```
**What to inspect:**
- **`RX` (Received) & `TX` (Transmitted):** Total bytes and packets.
- **`errors` / `dropped` / `overrun`:** Non-zero rising values indicate faulty cables, driver issues, duplex mismatches, or congestion.

### C. Monitor Real-Time Bandwidth (`iftop` & `nethogs`)
```bash
# Monitor live bandwidth per host connection (replace eth0 with your interface)
sudo iftop -i eth0

# Extra: Useful iftop flags (-n = no DNS lookup, -P = show ports)
sudo iftop -i eth0 -nP

# Extra: Monitor bandwidth per running Linux process/program
sudo nethogs eth0
```

---

## 6. Activity 4: Packet Sniffing Concepts & Security Implications

### 1. Passive vs. Active Sniffing
| Type | How It Works | Typical Use / Risk |
| :--- | :--- | :--- |
| **Passive Sniffing** | Captures frames visible to the NIC without altering traffic. | Network troubleshooting, traffic baselining, observing traffic on shared hubs, SPAN/mirror ports, or local machine interfaces. |
| **Active Sniffing** | Injects/manipulates packets (e.g., ARP spoofing/poisoning, MAC flooding) to redirect switched traffic through the sniffer. | Disruptive MITM behavior; strictly prohibited outside isolated lab exercises. |

### 2. Promiscuous Mode
Normally, a NIC only passes frames addressed to its own MAC address (plus broadcast/multicast) up to the OS. **Promiscuous mode** instructs the NIC to pass *all* frames it physically receives on the wire to the capture driver.

```bash
# Check current interface flags (look for PROMISC)
ip link show eth0

# Enable promiscuous mode on your own lab interface
sudo ip link set eth0 promisc on

# Verify PROMISC flag appears, then disable cleanly afterward
ip link show eth0
sudo ip link set eth0 promisc off
```
> **Important Switch Limitation:** Enabling promiscuous mode on a modern **switched** network does **not** let you see another computer's unicast traffic, because switches forward unicast frames only to the destination port's MAC address (unless port mirroring/SPAN or active redirection is present).

### 3. Security Demonstration: Cleartext vs. Encrypted Traffic (Lab Idea)
In your isolated **Kali + Metasploitable 2** lab:
1. Run `sudo tcpdump -i vboxnet0 -nn -A port 80` or `port 21` while visiting `http://192.168.56.101` or logging into FTP—headers, paths, and credentials appear in **readable cleartext**.
2. Compare by connecting via SSH (`ssh msfadmin@192.168.56.101`) or visiting an HTTPS site while filtering `tcp.port == 22` or `tls` in Wireshark—only handshake metadata and unreadable encrypted payloads appear.

---

## 7. Complete Practical Workflow Checklist

1. **Identify Interface:** `ip -br addr`
2. **Start Packet Capture:** `sudo tcpdump -i any -nn -w capture.pcap` (or launch Wireshark)
3. **Generate Test Traffic:** `ping -c 4 127.0.0.1` and `dig @8.8.8.8 example.com`
4. **Stop & Inspect:** Open `capture.pcap` in Wireshark and test `icmp`, `dns`, `tcp`, `http`, `tls` filters
5. **Inspect TCP 3-Way Handshake:** Filter `tcp.flags.syn == 1` or `tcp` and verify `SYN` -> `SYN, ACK` -> `ACK`
6. **Monitor Connections & Stats:** Run `ss -tuln`, `ss -ant`, `ip -s link`, and `sudo iftop -i <iface>`
7. **Study Promiscuous Mode:** Toggle `promisc on` / `promisc off` with `ip link show`
8. **Document Findings:** Complete the Practical Journal Report below.

---

## 8. Troubleshooting ("If Not Working — Why & How to Fix")

| Issue | Why It Happens | Fix |
| :--- | :--- | :--- |
| **Wireshark shows no interfaces or `Couldn't run /usr/bin/dumpcap`** | Non-root user lacks packet capture permissions. | Run `sudo wireshark`, or grant permanent non-root capture:<br>`sudo dpkg-reconfigure wireshark-common` *(select Yes)* -> `sudo usermod -aG wireshark $USER` -> log out & back in. |
| **`tcpdump` captures 0 packets on `eth0`** | Traffic is moving over a different interface (`wlan0`, `lo`, or `vboxnet0`). | Check `ip -br addr` and capture on `-i any` or the exact interface name. |
| **`tcpdump port 53` shows nothing during `dig example.com`** | Local systemd-resolved stub (`127.0.0.53`), browser DNS-over-HTTPS (DoH on 443), or cached lookup bypassed port 53. | Query an explicit resolver over port 53: `dig @8.8.8.8 example.com` while capturing on `-i any`. |
| **`iftop: interface eth0 not found`** | Your active NIC is named `wlan0`, `enp0s3`, `ens33`, etc. | Check `ip -br addr` and pass that exact name: `sudo iftop -i wlan0`. |
| **Promiscuous mode doesn't show neighbors' traffic** | Ethernet switches isolate unicast frames per port; Wi-Fi requires monitor mode (`airmon-ng`), not just promiscuous mode. | Expected behavior on switched/encrypted networks—test on your own host traffic or isolated VirtualBox Host-Only network (`vboxnet0`). |
| **`wireshark capture.pcap` warns about running as root** | Running GUI Wireshark with `sudo` triggers a Lua/root warning. | Inspect saved `.pcap` files as your normal user: `wireshark capture.pcap` (no `sudo` needed to *read* a saved file). |

---

## 9. Security & Lab Recommendations

### Security Hardening Recommendations (Defending Against Sniffing)
1. **Eliminate Cleartext Protocols:** Replace HTTP, FTP, Telnet, and POP3/IMAP with **HTTPS (TLS 1.2/1.3)**, **SFTP/SCP**, and **SSH** so captured packets reveal no credentials or payload data.
2. **Enforce HSTS & Secure Cookies:** Prevent SSL-stripping downgrade attacks by enabling `Strict-Transport-Security` and `Secure`/`HttpOnly` cookie flags.
3. **Protect Switched LANs Against Active Sniffing:** Enable **DHCP Snooping**, **Dynamic ARP Inspection (DAI)**, and **Port Security** on managed switches to block ARP spoofing and MAC flooding.
4. **Use VPNs on Untrusted Networks:** Always route traffic through an encrypted VPN tunnel on public or shared Wi-Fi.
5. **Baseline Sockets & Bandwidth:** Regularly audit `sudo ss -tulnp` and `iftop`/`nethogs` to spot unauthorized listeners or unusual outbound data exfiltration.

### Extra Lab & Learning Recommendations
1. **Inspect Practical 2 Scans in Wireshark:** Capture on `vboxnet0` while running `nmap -sS`, `nmap -sT`, and `nc -vz` against `Metasploitable2`—seeing `SYN -> SYN/ACK -> RST` makes port states (`open`/`closed`/`filtered`) effortless to explain in viva.
2. **Master `Follow TCP Stream`:** Whenever analyzing HTTP or FTP in Wireshark, use **Follow -> TCP Stream** to quickly reconstruct multi-packet sessions.
3. **Always Clean Up Capture State:** Turn off promiscuous mode (`sudo ip link set <iface> promisc off`) and stop background `tcpdump` captures so `.pcap` files don't fill your disk.

---

## 10. Practical Journal Report Template

```markdown
# Practical 4: Network Testing — Packet Analysis, Monitoring & Sniffing

- **Student Name:** <Your Name>
- **Date:** <YYYY-MM-DD>
- **Environment:** Kali Linux (`<INTERFACE>` / `<KALI_IP>`)
- **Aim:** To capture and analyze network packets (`ICMP`, `DNS`, `TCP`, `HTTP`), monitor active sockets and bandwidth, and understand passive/active packet sniffing concepts and defenses.

## 1. Tools Used
Wireshark, `tcpdump`, `tshark`, `ip` (`iproute2`), `ss`, `ping`, `iftop`.

## 2. Observations Summary Table

| Experiment | Command / Filter Used | Observation |
| :--- | :--- | :--- |
| **Interface Identification** | `ip -br addr` | Identified active interface (`<e.g., eth0 / wlan0>`) and IP/CIDR |
| **ICMP Packet Analysis** | `sudo tcpdump -i any -nn icmp` + `ping -c 4 127.0.0.1` | Observed ICMP Echo Request (Type 8) and Echo Reply (Type 0) |
| **DNS Packet Analysis** | `sudo tcpdump -i any -nn port 53` + `dig @8.8.8.8 example.com` / filter `dns` | Observed UDP port 53 DNS query and A-record response |
| **TCP Handshake Analysis** | Wireshark filter `tcp` / `tcp.flags.syn == 1` | Observed 3-way handshake (`SYN` -> `SYN, ACK` -> `ACK`) and `FIN` teardown |
| **PCAP Save & Replay** | `sudo tcpdump -i any -w capture.pcap`, `wireshark capture.pcap` | Saved raw packets and analyzed layered headers offline |
| **Socket & Interface Monitoring** | `ss -tuln`, `ss -ant`, `ip -s link`, `sudo iftop -i <iface>` | Listed listening/active ports, RX/TX byte/packet counts, and host bandwidth |
| **Promiscuous Mode Study** | `sudo ip link set <iface> promisc on/off`, `ip link show` | Verified `PROMISC` flag behavior and switched-network isolation |

## 3. Sample Captured Packet Details
- **Source IP -> Destination IP:** `<e.g., 192.168.56.10 -> 192.168.56.101>`
- **Protocol & Ports:** `<e.g., TCP 48210 -> 80>`
- **Packet Length & Flags:** `<e.g., 74 bytes, [SYN]>`
- **Payload Visibility:** `<Cleartext (HTTP/ICMP) vs. Encrypted (TLS/SSH)>`

## 4. Security Recommendations & Conclusion
- **Recommendations:** Enforce encrypted protocols (HTTPS, SSH, SFTP) instead of cleartext alternatives (HTTP, Telnet, FTP), configure switch protections (DAI/Port Security) against active sniffing, and monitor active sockets (`ss -tulnp`) routinely.
- **Conclusion:** Packet analysis and network monitoring provide packet-level visibility into protocol handshakes, name resolution, bandwidth usage, and connection states, helping engineers diagnose network issues and recognize why encryption is essential to prevent passive eavesdropping.
```

---

## 11. Viva / Exam Quick Review Questions

| Question | Concise Answer |
| :--- | :--- |
| **What is packet sniffing?** | Capturing and inspecting network packets traveling across a network interface. |
| **What is Wireshark?** | A graphical network protocol analyzer used to capture and inspect packet layers and payloads. |
| **What is `tcpdump` (and `-nn`)?** | A CLI packet capture tool; `-nn` disables both hostname and port-name resolution for faster, exact numeric output. |
| **What is `tshark`?** | The command-line counterpart to Wireshark that supports Wireshark display filters (`-Y`) and field extraction. |
| **What is a PCAP file?** | Packet Capture file format (`.pcap` / `.pcapng`) for saving and replaying raw network packets. |
| **What is promiscuous mode?** | A NIC mode that forwards all received link-layer frames to the OS/sniffer rather than filtering only for its own MAC. |
| **Difference between passive and active sniffing?** | Passive sniffing only listens without altering traffic; active sniffing manipulates/injects packets (e.g., ARP spoofing) to intercept traffic on switched networks. |
| **What is the TCP three-way handshake?** | Connection establishment sequence: **SYN** (client) -> **SYN-ACK** (server) -> **ACK** (client). |
| **Difference between TCP and UDP?** | TCP is connection-oriented, reliable, and ordered; UDP is connectionless, faster, and does not guarantee delivery. |
| **Difference between Wireshark capture filters and display filters?** | Capture filters (BPF syntax, e.g. `port 53`) limit what is *recorded*; display filters (e.g. `dns`, `ip.addr == ...`) filter what is *shown* after capture. |
| **What do `ss -tuln` and `ip -s link` show?** | `ss -tuln` lists numeric listening TCP/UDP sockets; `ip -s link` shows RX/TX packet/byte counters and errors per interface. |
| **Why can't Wireshark read HTTPS content by default?** | HTTPS encrypts application payloads using TLS; without session/private keys, only network/TLS handshake metadata is visible. |
