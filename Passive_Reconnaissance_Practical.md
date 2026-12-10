# Practical 1: Passive Reconnaissance (OSINT & Footprinting)

> **Objective:** Gather publicly available information about an authorized target domain without directly attacking, scanning, probing, or exploiting its systems.  
> **Default Practice Target:** `example.com` (IANA-reserved demonstration domain) — or a domain you own / have explicit written authorization to investigate.

---

## 1. Meaning & Core Concepts

### What is Reconnaissance?
**Reconnaissance** (also called *footprinting* or *information gathering*) is the first phase of a cybersecurity assessment, penetration test, or threat investigation. Its goal is to map a target's digital footprint, infrastructure, technologies, and public exposure before any security testing begins.

### Passive vs. Active Reconnaissance
Understanding this boundary is essential for ethical compliance, scope control, and practical/viva exams:

| Aspect | Passive Reconnaissance | Active Reconnaissance |
| :--- | :--- | :--- |
| **Interaction with Target** | Zero direct interaction with target servers/services; relies on third-party data, public registries, search engines, and cached/archived sources. | Directly sends packets or requests to the target's IP addresses, ports, or web applications. |
| **Detectability** | Virtually undetectable by the target's IDS/IPS, WAF, or server logs. | Logged by firewalls, IDS/IPS, WAFs, and access logs; may trigger alerts or rate limits. |
| **Examples / Tools** | `whois`, RDAP, public DNS queries (`dig` / `nslookup`), `crt.sh`, `subfinder` (passive mode), `amass -passive`, Google Dorking, Wayback Machine, GitHub Search, Shodan, Censys. | `nmap` port scanning, `nikto`, `gobuster` / `ffuf` directory brute-forcing, vulnerability scanners (Nessus/Nuclei), direct banner grabbing (`nc`/`curl` to target). |

> **Scope Rule for This Practical:** Do **not** run `nmap`, `nikto`, `gobuster`, `ffuf`, or vulnerability scanners during this passive-only exercise. Do **not** attempt to log into discovered portals, access restricted files, or test any exposed credentials/tokens.

---

## 2. Environment Setup & Cross-Platform Quick Reference

You can complete this practical using **Kali Linux**, **Ubuntu / WSL**, **Windows CMD / PowerShell**, or **Online OSINT Websites**.

### Tool Availability by Environment

| Task | Kali Linux / Ubuntu / WSL | Windows CMD / PowerShell | Online OSINT Alternative |
| :--- | :--- | :--- | :--- |
| **WHOIS / RDAP** | `whois example.com` / `curl -s https://rdap.iana.org/domain/example.com` | `Invoke-RestMethod https://rdap.iana.org/domain/example.com` (or Sysinternals `whois.exe`) | [ICANN Lookup](https://lookup.icann.org/) |
| **DNS Analysis** | `dig`, `nslookup`, `host` | `nslookup`, PowerShell `Resolve-DnsName` | [DNSChecker](https://dnschecker.org/) / [MXToolbox](https://mxtoolbox.com/) |
| **Cert Transparency** | `curl` + `jq` against `crt.sh` | `Invoke-RestMethod` against `crt.sh` | [crt.sh](https://crt.sh/) |
| **Subdomain Enum** | `subfinder`, `amass`, `assetfinder`, `theHarvester` | Go binaries (`subfinder.exe`) or WSL | [crt.sh](https://crt.sh/) / [SecurityTrails](https://securitytrails.com/) |
| **Archives / Dorks** | Browser, `curl`, `waybackurls`, `gau` | Browser, `Invoke-RestMethod` (CDX API) | [Wayback Machine](https://web.archive.org/) / [Google](https://www.google.com/) |
| **Code & Infra OSINT** | `gh` CLI, `shodan` CLI | `gh` CLI, browser | [GitHub Search](https://github.com/search) / [Shodan](https://www.shodan.io/) |

### Installing Core CLI Tools (Kali / Ubuntu / WSL)

```bash
# Update package index and install standard networking/OSINT utilities
sudo apt update
sudo apt install -y whois dnsutils curl jq golang git

# Install ProjectDiscovery Subfinder (passive subdomain discovery)
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest

# Optional extra passive OSINT tools
go install -v github.com/tomnomnom/assetfinder@latest
go install -v github.com/tomnomnom/waybackurls@latest
go install -v github.com/lc/gau/v2/cmd/gau@latest
sudo apt install -y amass theharvester exiftool

# Ensure Go binaries are in PATH (add to ~/.bashrc or ~/.zshrc for persistence)
export PATH=$PATH:$(go env GOPATH)/bin
```

---

## 3. Recommended Practical Process (Step-by-Step)

Follow this structured sequence so each phase builds context for the next:

1. **Define Target & Authorization** — Confirm target domain and passive-only rules of engagement.
2. **Domain Ownership & Registration (WHOIS / RDAP)** — Identify registrar, dates, nameservers, and domain status.
3. **DNS Infrastructure Mapping** — Enumerate `A`, `AAAA`, `MX`, `NS`, `TXT`, `SOA`, `CAA`, SPF, and DMARC records; compare public resolvers.
4. **Passive Subdomain & Certificate Discovery** — Query Certificate Transparency (`crt.sh`) and passive aggregators (`subfinder`, `amass`).
5. **Public Exposure & Historical OSINT** — Perform Google Dorking, Wayback Machine review, GitHub code search, and Shodan/ASN lookups.
6. **Document & Report** — Compile verified evidence, commands, and observations into a Reconnaissance Report.

---

## 4. Activity 1: Domain Information Gathering

### Tool 1: WHOIS & RDAP Lookup
**Meaning:** WHOIS and its modern JSON successor **RDAP** (Registration Data Access Protocol) query domain registration databases to reveal administrative, technical, and lifecycle metadata.

#### Commands
```bash
# Kali / Ubuntu / WSL
whois example.com

# Extra: RDAP lookup via curl (structured JSON output, works everywhere with curl + jq)
curl -s https://rdap.iana.org/domain/example.com | jq .
```

```powershell
# Windows PowerShell (native RDAP query without installing extra tools)
Invoke-RestMethod -Uri "https://rdap.iana.org/domain/example.com" | ConvertTo-Json -Depth 5
```

- **Online Tool:** [ICANN Lookup](https://lookup.icann.org/)

#### What to Look For & Record
- **Registrar:** Company managing the domain registration (and abuse contact).
- **Important Dates:** Creation Date, Updated Date, Registry Expiry Date (helps spot legacy or soon-to-expire domains).
- **Name Servers (NS):** Authoritative DNS providers (e.g., Cloudflare, AWS Route 53, IANA).
- **Domain Status (EPP Codes):** e.g., `clientTransferProhibited`, `serverDeleteProhibited` (shows domain locking/security posture).
- **DNSSEC:** `signedDelegation` vs. `unsigned`.
- **Registrant Information:** Often redacted for privacy (GDPR/WHOIS privacy), or shows organization/country.

---

### Tool 2: DNS Lookup (`nslookup`, `dig`, `host`, `Resolve-DnsName`)
**Meaning:** DNS maps human-readable domain names to IP addresses, mail servers, verification tokens, and security policies. Querying public DNS resolvers does not probe the target's web or application servers.

#### Basic Commands
```bash
# Simple lookup (Linux & Windows CMD)
nslookup example.com

# Detailed DNS query (Kali / Ubuntu / WSL)
dig example.com

# Clean output (only the answer value)
dig +short example.com

# Extra: Simple summary tool on Linux
host example.com
```

```powershell
# Windows CMD (specific record type)
nslookup -type=MX example.com
nslookup -type=NS example.com
nslookup -type=TXT example.com

# Windows PowerShell native DNS cmdlet
Resolve-DnsName example.com -Type A
Resolve-DnsName example.com -Type MX
Resolve-DnsName example.com -Type TXT
```

#### Querying Individual DNS Record Types
```bash
dig example.com A       # IPv4 address
dig example.com AAAA    # IPv6 address
dig example.com MX      # Mail exchange servers (and priority)
dig example.com NS      # Authoritative name servers
dig example.com TXT     # Text records (SPF, domain verification, DKIM hints)
dig example.com SOA     # Start of Authority (primary NS, admin email, serial/timers)
```

#### Extra High-Value DNS Commands
```bash
# Check CAA (Certificate Authority Authorization) — which CAs can issue certs for this domain
dig example.com CAA +short

# Check DMARC policy (email spoofing protection)
dig _dmarc.example.com TXT +short

# Check full delegation path from root servers (Note: queries authoritative servers in path)
dig +trace example.com

# Reverse DNS lookup (PTR record) for a discovered IP address
dig -x 93.184.215.14 +short

# Query ANY (often restricted/minimal per RFC 8482; always query specific types too)
dig example.com ANY
```

#### DNS Record Reference Table

| Record | Purpose | Security / Recon Insight |
| :--- | :--- | :--- |
| `A` | Maps domain to IPv4 address | Identifies hosting provider / CDN / IP range |
| `AAAA` | Maps domain to IPv6 address | Reveals dual-stack IPv6 exposure |
| `MX` | Mail Exchange servers | Reveals email provider (Google Workspace, M365, Proofpoint, etc.) |
| `NS` | Authoritative Name Servers | Reveals DNS hosting/CDN provider |
| `TXT` | Arbitrary text metadata | Reveals SPF (`v=spf1...`), SaaS verification (`google-site-verification`, `MS=`), third-party tools |
| `SOA` | Zone administration info | Shows primary NS, serial number (often `YYYYMMDDnn`), refresh/retry timers |
| `CNAME` | Canonical name alias | Can reveal third-party SaaS services (and potential dangling CNAMEs) |
| `CAA` | Allowed Certificate Authorities | Shows which CAs are permitted to issue TLS certs |
| `PTR` | Reverse IP-to-hostname mapping | Confirms hosting provider or dedicated server naming |

---

## 5. Activity 2: Passive Subdomain Discovery

**Meaning:** Subdomains (e.g., `www.example.com`, `mail.example.com`, `dev.example.com`, `api.example.com`) often expose separate applications, staging environments, or legacy services. Passive discovery collects them from third-party datasets without brute-forcing DNS.

### Tool 1: Certificate Transparency (`crt.sh`)
**Why it works:** Publicly trusted CAs must log issued TLS/SSL certificates to Certificate Transparency (CT) logs. Searching CT logs reveals hostnames and SANs (Subject Alternative Names) that have ever been issued a certificate.

- **Website:** [crt.sh](https://crt.sh/)
- **Web Search Query:** `%.example.com`
- **What to examine:** Common Name (`CN`), Matching Identities (`SAN`), `Logged At`, `Not Before`, `Not After` (expired certs can reveal retired/forgotten subdomains).

#### Extra: Query `crt.sh` from Terminal
```bash
# Kali / Ubuntu / WSL: Fetch JSON from crt.sh and extract unique sorted subdomains
curl -s "https://crt.sh/?q=%25.example.com&output=json" \
  | jq -r '.[].name_value' \
  | sed 's/\*\.//g' \
  | sort -u > crtsh_subdomains.txt

cat crtsh_subdomains.txt
```

```powershell
# Windows PowerShell: Query crt.sh JSON API
(Invoke-RestMethod "https://crt.sh/?q=%25.example.com&output=json").name_value |
  ForEach-Object { $_ -split "`n" } |
  ForEach-Object { $_.Trim().TrimStart("*.") } |
  Sort-Object -Unique
```

---

### Tool 2: Subfinder (Passive Aggregator)
Subfinder queries dozens of passive public sources (CT logs, passive DNS APIs, search archives) without sending packets to the target.

```bash
# Basic silent scan
subfinder -d example.com -silent

# Save output to a file
subfinder -d example.com -silent -o subdomains.txt

# Extra: Use all configured passive sources and show which source found each subdomain
subfinder -d example.com -all -cs -o subdomains_with_sources.txt

# Extra: Output as JSON for structured reporting
subfinder -d example.com -silent -oJ -o subdomains.json
```

---

### Extra Passive Subdomain & OSINT Commands

```bash
# 1. Amass in strictly passive mode (no DNS brute-forcing or active resolution)
amass enum -passive -d example.com -o amass_passive.txt

# 2. Assetfinder (quick passive subdomain discovery)
assetfinder --subs-only example.com | sort -u > assetfinder.txt

# 3. theHarvester (passive emails, subdomains, hosts from public sources)
theHarvester -d example.com -b crtsh,bing,duckduckgo,hackertarget,rapiddns

# 4. HackerTarget HostSearch API (passive)
curl -s "https://api.hackertarget.com/hostsearch/?q=example.com"

# 5. Merge and deduplicate subdomains from multiple passive tools
cat crtsh_subdomains.txt subdomains.txt assetfinder.txt | sort -u > all_passive_subdomains.txt
wc -l all_passive_subdomains.txt
```

---

## 6. Activity 3: Identify Publicly Available Information (OSINT)

### A. Google Dorking (Search Engine OSINT)
**Meaning:** Uses advanced search operators to uncover publicly indexed documents, portals, technology hints, and forgotten pages without touching restricted endpoints.

Open [Google](https://www.google.com/) and test the following queries:

| Search Query | Purpose |
| :--- | :--- |
| `site:example.com` | Discover all publicly indexed pages |
| `site:example.com filetype:pdf` | Find public PDF documents (manuals, org charts, policies) |
| `site:example.com filetype:docx` | Find indexed Word documents |
| `site:example.com inurl:login` | Identify publicly indexed login/authentication URLs |
| `site:example.com intitle:careers` | Find career pages (often reveal tech stack in job descriptions) |
| `site:example.com -www` *(extra)* | Exclude `www` to surface other indexed subdomains |
| `site:example.com ext:xml \| ext:json \| ext:txt` *(extra)* | Locate public sitemaps, `robots.txt`, `security.txt`, or feeds |
| `site:example.com inurl:api \| inurl:docs` *(extra)* | Locate public API documentation or developer portals |
| `"example.com" site:pastebin.com` *(extra)* | Check public paste sites for mentions of the domain |

> **Ethical Rule:** Record only document types, public URLs, and metadata. Never access restricted directories or use any sensitive data/credentials found.

---

### B. Wayback Machine (Historical OSINT)
**Meaning:** The Internet Archive stores historical snapshots of websites, letting analysts inspect retired pages, old technologies, previous contact details, and legacy URL paths passively.

- **Website:** [Internet Archive – Wayback Machine](https://web.archive.org/)
- **Steps:**
  1. Enter `example.com`.
  2. Review the capture calendar and compare older snapshots vs. the current site.
  3. Note changes in services, page structure, branding, or publicly listed contacts.

#### Extra: Wayback CDX API & CLI Tools
```bash
# Query Wayback Machine CDX API directly with curl (list unique archived URLs)
curl -s "https://web.archive.org/cdx/search/cdx?url=*.example.com/*&output=text&fl=original&collapse=urlkey" \
  | head -n 50

# Using waybackurls (if installed)
echo "example.com" | waybackurls | sort -u > wayback_urls.txt

# Using gau (GetAllUrls — aggregates Wayback, CommonCrawl, OTX, URLScan)
echo "example.com" | gau --subs | sort -u > gau_urls.txt
```

---

### C. GitHub Public Repositories (Code OSINT)
**Meaning:** Developers sometimes publish documentation, SDK examples, CI configs, or infrastructure references mentioning a target domain.

- **Website:** [GitHub Search](https://github.com/search)
- **Search Queries:**
  - `"example.com"`
  - `"example.com" configuration`
  - `"example.com" API`
  - `"@example.com"` *(extra: email format / developer references)*
  - `org:example` *(extra: if the target has an official GitHub org)*
- **What to look for:** Public project documentation, technology stack details, public API endpoints, and historical configuration examples.
- **Strict Boundary:** Never test, validate, or reuse any exposed API keys, passwords, or tokens.

#### Extra: GitHub CLI Search
```bash
# If authenticated with GitHub CLI (gh)
gh search repos "example.com" --limit 10
gh search code "example.com" --limit 10
```

---

### D. Shodan & Infrastructure Search Engines
**Meaning:** Shodan continuously crawls and indexes internet-facing hosts, open ports, service banners, TLS certificates, and server headers. Searching Shodan is passive because you query Shodan's database rather than scanning the target.

- **Website:** [Shodan](https://www.shodan.io/)
- **Basic Query:** `hostname:example.com`
- **Extra Shodan Filters:**
  - `ssl:"example.com"` (hosts presenting a certificate for the domain)
  - `org:"Example Organization"` (AS/organization ownership)
  - `net:93.184.215.0/24` (CIDR range inspection)
  - `http.title:"Example Domain"` (web title matching)
- **What to examine:** Service banners, reported open ports, ASN/hosting provider, server technologies (`nginx`, `Apache`, `Cloudflare`).
- **Important Caveat:** Shodan data may be historical/cached; it is **not** proof that a port or service is currently reachable.

#### Extra: Complementary Passive Infrastructure Tools
- **Censys:** [search.censys.io](https://search.censys.io/) (TLS certs, hosts, services)
- **URLScan.io:** [urlscan.io](https://urlscan.io/) (historical page loads, third-party scripts, DOM, IPs)
- **VirusTotal:** [virustotal.com](https://www.virustotal.com/) (passive DNS resolutions & subdomain history)
- **BGP / ASN Lookup:**
  ```bash
  # Check IP ownership, ASN, and CIDR block via WHOIS or ipinfo.io
  whois 93.184.215.14
  curl -s https://ipinfo.io/93.184.215.14/json | jq .
  ```
- **Public Document Metadata (on authorized downloaded public PDFs):**
  ```bash
  # Extract author, software version, and creation timestamps from a public PDF
  exiftool sample_public_doc.pdf
  ```

---

## 7. Activity 4: Additional Domain, Email Security & Resolver Analysis

Run these checks to evaluate DNS resilience, email anti-spoofing posture, and resolver consistency:

```bash
# 1. Check authoritative nameservers
dig example.com NS +short

# 2. Check mail servers
dig example.com MX +short

# 3. Check TXT records (look for SPF: v=spf1 ...)
dig example.com TXT +short

# 4. Check DMARC policy (look for p=none / p=quarantine / p=reject)
dig _dmarc.example.com TXT +short

# 5. Compare DNS resolution across different public resolvers
dig @8.8.8.8 example.com A +short      # Google Public DNS
dig @1.1.1.1 example.com A +short      # Cloudflare DNS
dig @9.9.9.9 example.com A +short      # Quad9 DNS (extra)

# 6. Extra: Check common DNS-based security/contact files passively via DNS or curl if authorized
dig example.com DNSKEY +dnssec +short  # Check if DNSSEC keys exist
```

### Why Multi-Resolver Comparison Matters
- Differences between `@8.8.8.8`, `@1.1.1.1`, and `@9.9.9.9` can indicate **GeoDNS / Anycast routing**, **CDN load balancing**, **DNS propagation delays**, or **DNS filtering** (e.g., Quad9 blocking malicious domains).
- **Important Distinction:** Public DNS queries contact public DNS resolvers/infrastructure, not the target's web application or ports, so they are standard passive reconnaissance.

---

## 8. Activity 5: Reconnaissance Report Template

Use this template for your practical submission / lab journal:

```markdown
# Reconnaissance Report — Practical 1 (Passive Information Gathering)

- **Target Domain:** example.com
- **Analyst / Student:** <Your Name>
- **Date:** <YYYY-MM-DD>
- **Environment Used:** <Kali Linux / Ubuntu WSL / Windows CMD / Online Tools>
- **Objective:** Perform passive information gathering and analyze publicly available domain, DNS, subdomain, historical, and infrastructure data without active scanning or exploitation.

## 1. Executive Summary Table

| Activity | Tool(s) Used | Key Information Collected |
| :--- | :--- | :--- |
| WHOIS / RDAP Lookup | `whois` / ICANN Lookup | Registrar, creation/expiry dates, NS, domain status |
| DNS Analysis | `dig` / `nslookup` | `A`, `AAAA`, `MX`, `NS`, `TXT` (SPF/DMARC), `SOA` |
| Subdomain Discovery | `crt.sh` / `subfinder` | Public subdomains and certificate issuance dates |
| Search Engine OSINT | Google Dorking | Indexed pages, public PDFs/docs, login/career URLs |
| Historical Analysis | Wayback Machine | Archived snapshots, UI/service changes over time |
| Public Repositories | GitHub Search | Public docs, tech stack clues, configuration examples |
| Internet Exposure | Shodan / IPinfo | Indexed IPs, ASN/hosting provider, banners, ports |

## 2. Detailed Findings

### 2.1 Domain Registration (WHOIS / RDAP)
- **Command Run:** `whois example.com`
- **Registrar:** <value>
- **Creation / Expiration Date:** <value>
- **Nameservers:** <value>
- **Domain Status & DNSSEC:** <value>

### 2.2 DNS & Email Security Analysis
- **Commands Run:** `dig example.com A`, `AAAA`, `MX`, `NS`, `TXT`, `dig _dmarc.example.com TXT`
- **IPv4 / IPv6 (`A` / `AAAA`):** <values>
- **Mail Servers (`MX`):** <values>
- **SPF & DMARC Posture:** <e.g., `v=spf1 -all`, `v=DMARC1; p=reject;...`>
- **Resolver Comparison (`8.8.8.8` vs `1.1.1.1`):** <consistent or GeoDNS differences>

### 2.3 Passive Subdomain Discovery
- **Tools / Queries:** `crt.sh` (`%.example.com`), `subfinder -d example.com -silent`
- **Total Unique Subdomains Found:** <count>
- **Notable Hostnames:** <list>

### 2.4 Public OSINT (Google, Wayback, GitHub, Shodan)
- **Google Dorks:** <summary of public pages/file types indexed>
- **Wayback Machine:** <oldest/newest capture dates, notable historical changes>
- **GitHub Search:** <public repo count, tech stack observations>
- **Shodan / ASN:** <hosting org, ASN, reported open ports/banners (cached)>

## 3. Observations & Conclusion
Passive reconnaissance identified publicly available registration metadata, DNS and email security configurations (`SPF`/`DMARC`), certificate-logged subdomains, historical site changes, and indexed infrastructure details for `example.com` without performing any active port scanning, directory brute-forcing, or vulnerability exploitation.
```

---

## 9. Quick Viva / Exam Review Questions

1. **Why is `crt.sh` effective for passive subdomain discovery?**  
   Publicly trusted Certificate Authorities log every issued TLS certificate to public Certificate Transparency logs, exposing hostnames (Common Name and SANs) without querying the target directly.
2. **Why is `dig example.com ANY` often insufficient?**  
   Per RFC 8482, many DNS servers return minimal or synthesized responses (like `HINFO`) to `ANY` queries to mitigate DNS amplification attacks, so you should query specific types (`A`, `AAAA`, `MX`, `NS`, `TXT`, `SOA`).
3. **Why is Shodan data not proof that a port is currently open?**  
   Shodan displays cached results from its periodic crawls; firewall rules or services may have changed since the last scan timestamp.
4. **What is the difference between `subfinder` and `gobuster dns`?**  
   `subfinder` (default passive mode) queries third-party OSINT/API sources, whereas `gobuster dns` actively brute-forces subdomains by sending thousands of DNS queries for wordlist entries.
5. **What do `TXT`, `SPF`, and `DMARC` records tell an analyst?**  
   They reveal authorized mail senders, third-party SaaS integrations (via verification TXT records), and how strictly the domain prevents email spoofing (`p=none` vs `p=quarantine` vs `p=reject`).
