# Wireshark Home Lab — DNS Traffic Investigation

Capture of everyday browsing traffic on a Windows 10 machine, analyzed in
Wireshark to answer a basic SOC question: **which hosts did this machine try to
reach, and what can DNS alone tell us about it?**

## Objective

- Identify the domains the host looked up.
- Map each domain to the IP addresses returned.
- Understand which protocols carried the lookups and who answered them.

## Environment

| Item | Value |
|---|---|
| Host | Windows 10 |
| Tool | Wireshark |
| Capture size | 25,696 packets |
| Analyzed subset | 144 DNS packets (0.56% of the capture) |

## Method

1. Captured traffic while opening www.google.com, facebook.com and github.com in a browser.
2. Filtered the capture down to DNS.
3. Read each query/response pair (`A` for IPv4, `AAAA` for IPv6).
4. Used **Statistics → Endpoints** and **Statistics → Protocol Hierarchy** to see who talked and over which protocols.

## Findings

### www.google.com

![DNS lookups for www.google.com](screenshots/01-dns-google.png)

- `A` → `172.217.29.36`; `AAAA` → `2800:3f0:4001:81a::2004`.
- The same `A` query was sent twice (IDs `0x3f66` and `0xccc9`), which is normal
  client retry or parallel-lookup behavior.

### facebook.com

![DNS lookups for facebook.com](screenshots/02-dns-facebook.png)

- `facebook.com` → `157.240.226.35` / `2a03:2880:f148:181:face:b00c:0:25de`.
- `www.facebook.com` is a **CNAME** for `star-mini.c10r.facebook.com`, so the
  browser ends up at the same addresses through an alias. (Facebook even embeds
  `face:b00c` in its IPv6 addresses.)

### github.com

![DNS lookups for github.com](screenshots/03-dns-github.png)

- `github.com` `A` → `4.228.31.150`.
- The `AAAA` query returned an **SOA record instead of an address**: GitHub did
  not publish IPv6 for this name, so the connection had to use IPv4.
- Page assets came from other domains: `github.githubassets.com` (four `A`
  records, `185.199.108–111.154`) and `avatars.githubusercontent.com`.
  A single visit already touches several domains and IPs.

### Who answered

![IPv4 endpoints in the DNS subset](screenshots/04-endpoints-ipv4.png)

Only two IPv4 endpoints appear in the DNS traffic: the host `192.168.37.131` and
its resolver `192.168.37.2`, 72 packets each way. Every lookup went to the local
resolver; no external DNS server was contacted directly.

![Protocol hierarchy of the DNS subset](screenshots/05-protocol-hierarchy.png)

All 144 packets are Ethernet → IPv4 → UDP → DNS. No DNS over TCP and no
encrypted DNS (DoH/DoT) were seen in this subset.

## Takeaways for blue team work

- **DNS is a cheap source of visibility.** Without decrypting anything, the
  lookups show which services a host used.
- **One site ≠ one IP.** CNAMEs and CDNs (Facebook, GitHub assets) spread one
  visit across many addresses, which matters when blocking or allowlisting by IP.
- **A missing `AAAA` answer is information too**, telling you which protocol the
  connection will use.
- **Watch for DNS that bypasses the local resolver.** Here everything went to
  `192.168.37.2`; a host querying external resolvers or using DoH directly would
  stand out and be worth investigating.
